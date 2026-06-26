# Chapitre 17 — Scoreboard, BossBar & Hologrammes

[⬅️ Précédent](./16-bonnes-pratiques.md) | [Sommaire](./README.md) | [Suivant ➡️](./18-minijeu-uhc.md)

---

## 🎯 Objectifs

- Créer un **scoreboard** (tableau latéral) dynamique et sans clignotement.
- Afficher une **BossBar** (barre en haut de l'écran).
- Créer des **hologrammes** flottants avec les **TextDisplay** (méthode moderne 1.21).

Ces trois éléments sont l'**affichage** d'un serveur : scores, timers, panneaux. On les
réutilisera dans le mini-jeu UHC du chapitre suivant.

---

# Partie A — Le Scoreboard

## 1. Le vocabulaire

Le **scoreboard** est le panneau affiché sur le **côté droit** de l'écran. En Bukkit :

- **`Scoreboard`** : le tableau lui-même.
- **`Objective`** : ce qu'on affiche (un titre + des lignes).
- **`DisplaySlot.SIDEBAR`** : l'emplacement (le côté droit).
- **Lignes** : chaque entrée a un **score** (un nombre) qui détermine son **ordre**.

```
┌──────────────────────┐
│   §6§lMON SERVEUR    │  ← titre de l'Objective
│  Joueur : Steve      │  score 4
│  Pièces : 1250       │  score 3
│  Rang   : VIP        │  score 2
│  play.serveur.fr     │  score 1
└──────────────────────┘
```

> 🧠 Le **nombre** (score) sert uniquement à **trier** : la plus grande valeur est en
> haut. On masque souvent ces nombres (section 4).

---

## 2. Un scoreboard simple

```java
import org.bukkit.Bukkit;
import org.bukkit.scoreboard.*;

public void afficherScoreboard(Player player) {
    ScoreboardManager manager = Bukkit.getScoreboardManager();
    Scoreboard board = manager.getNewScoreboard();

    // Créer l'objective (nom interne, critère, titre affiché)
    Objective obj = board.registerNewObjective(
            "infos", Criteria.DUMMY, "§6§lMON SERVEUR");
    obj.setDisplaySlot(DisplaySlot.SIDEBAR);

    // Ajouter des lignes : getScore(texte).setScore(ordre)
    obj.getScore("§fJoueur : §a" + player.getName()).setScore(4);
    obj.getScore("§fPièces : §e1250").setScore(3);
    obj.getScore("§7").setScore(2);                 // ligne vide (espace unique)
    obj.getScore("§eplay.serveur.fr").setScore(1);

    // Appliquer au joueur
    player.setScoreboard(board);
}
```

> ⚠️ `Criteria.DUMMY` signifie « je remplis les scores **moi-même** par code » (par
> opposition à des critères automatiques comme `health`).

> ⚠️ **Chaque ligne doit être un texte UNIQUE.** Deux lignes vides identiques `""`
> fusionneraient. Astuce : utilise des codes couleur invisibles différents (`§7`, `§8`,
> `§7§8`…) pour créer plusieurs lignes « vides ».

---

## 3. Le problème : le clignotement (flicker)

Pour un scoreboard **dynamique** (timer, scores qui changent), la méthode naïve consiste
à tout effacer et tout recréer chaque seconde. Résultat : ça **clignote** désagréablement.

La cause : changer le **texte** d'une ligne = supprimer l'ancienne entrée + en créer une
nouvelle. Pendant un instant, la ligne disparaît.

---

## 4. La solution : les Teams (lignes dynamiques sans clignotement)

La technique pro : chaque ligne a une **entrée fixe et invisible** (une combinaison de
codes couleur), et le **texte réel** est mis dans le **préfixe d'une Team**. Pour mettre à
jour, on change juste le préfixe — **aucun clignotement**.

```java
public class FastScoreboard {
    private final Scoreboard board;
    private final Objective obj;

    public FastScoreboard(String titre) {
        this.board = Bukkit.getScoreboardManager().getNewScoreboard();
        this.obj = board.registerNewObjective("sb", Criteria.DUMMY, titre);
        obj.setDisplaySlot(DisplaySlot.SIDEBAR);
    }

    // Définit la ligne numéro 'ligne' (score) avec un texte
    public void setLigne(int ligne, String texte) {
        // Entrée invisible et unique par ligne : §0, §1, §2... + §r
        String entree = "§" + Integer.toHexString(ligne) + "§r";

        Team team = board.getTeam("ligne" + ligne);
        if (team == null) {
            team = board.registerNewTeam("ligne" + ligne);
            team.addEntry(entree);
            obj.getScore(entree).setScore(ligne);   // position
        }
        team.setPrefix(texte);   // ← le texte change SANS recréer la ligne
    }

    public void appliquer(Player player) {
        player.setScoreboard(board);
    }
}
```

Usage — on met à jour à chaque tick sans clignotement :

```java
FastScoreboard sb = new FastScoreboard("§6§lUHC");

Bukkit.getScheduler().runTaskTimer(plugin, () -> {
    sb.setLigne(3, "§fJoueurs : §a" + joueursEnVie());
    sb.setLigne(2, "§fTemps : §e" + tempsFormate());
    sb.setLigne(1, "§fBordure : §b" + tailleBordure());
}, 0L, 20L);

sb.appliquer(player);
```

> 🧠 Le préfixe d'une Team est limité en longueur sur les anciennes versions (~16
> caractères), mais en **1.21 cette limite a disparu** : tu peux mettre de longues lignes.

> 💡 **Recommandation pratique :** pour de vrais projets, la bibliothèque **FastBoard**
> (de MrMicky) fait exactement ça, proprement et compatible Adventure. Mais comprendre le
> mécanisme des Teams est essentiel.

---

## 5. Bonnes pratiques scoreboard

- **Un scoreboard par joueur** (ne partage pas le même objet entre tous, sinon les Teams
  PvP/couleurs de nom entrent en conflit).
- Mets à jour à intervalle **raisonnable** (toutes les 20 ticks suffit souvent).
- Nettoie : `player.setScoreboard(manager.getMainScoreboard())` pour retirer le scoreboard.

---

# Partie B — La BossBar

## 6. Créer une BossBar

La **BossBar** est la barre affichée **en haut** de l'écran (comme la barre de l'Ender
Dragon). Idéale pour un timer, une progression, une annonce.

```java
import org.bukkit.boss.*;

BossBar bar = Bukkit.createBossBar(
        "§eDébut de la partie...",   // titre
        BarColor.YELLOW,             // couleur
        BarStyle.SEGMENTED_10);      // style

bar.addPlayer(player);               // afficher à un joueur
bar.setProgress(1.0);                // remplissage : 0.0 (vide) à 1.0 (plein)
```

| Réglage | Valeurs |
|---------|---------|
| `BarColor` | `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE` |
| `BarStyle` | `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20` |

---

## 7. Une BossBar dynamique (compte à rebours)

```java
BossBar bar = Bukkit.createBossBar("§eGrâce", BarColor.GREEN, BarStyle.SOLID);
for (Player p : Bukkit.getOnlinePlayers()) {
    bar.addPlayer(p);
}

final int duree = 60;   // 60 secondes

new BukkitRunnable() {
    int restant = duree;

    @Override
    public void run() {
        if (restant <= 0) {
            bar.removeAll();
            cancel();
            return;
        }
        bar.setTitle("§ePvP dans §c" + restant + "s");
        bar.setProgress((double) restant / duree);   // diminue progressivement

        // Changer la couleur quand ça devient urgent
        if (restant <= 10) {
            bar.setColor(BarColor.RED);
        }
        restant--;
    }
}.runTaskTimer(plugin, 0L, 20L);
```

Méthodes utiles : `bar.setTitle(...)`, `bar.setColor(...)`, `bar.setVisible(...)`,
`bar.removePlayer(p)`, `bar.removeAll()`.

> 🟣 **Paper / Adventure** propose des bossbars plus riches via `Audience.showBossBar(...)`
> avec des `Component`. L'API Bukkit ci-dessus reste parfaitement valable et universelle.

---

# Partie C — Les Hologrammes

## 8. Qu'est-ce qu'un hologramme ?

Un **hologramme** est un texte **flottant** dans le monde, sans entité visible. Minecraft
n'a pas d'API « hologramme » dédiée, mais depuis la 1.19.4, les **Display Entities**
(`TextDisplay`) rendent ça **simple et propre** — c'est la méthode recommandée en 1.21.

---

## 9. Méthode moderne : `TextDisplay` (recommandée)

```java
import org.bukkit.entity.TextDisplay;
import org.bukkit.entity.Display.Billboard;
import org.bukkit.Location;

public TextDisplay creerHologramme(Location loc, String texte) {
    return loc.getWorld().spawn(loc, TextDisplay.class, display -> {
        display.setText(texte);                       // supporte \n pour multi-lignes
        display.setBillboard(Billboard.CENTER);       // tourne toujours vers le joueur
        display.setShadowed(true);                    // ombre du texte
        display.setSeeThrough(false);                 // visible à travers les blocs ?
        display.setDefaultBackground(false);
        // Fond personnalisé (ARGB) — ici semi-transparent noir :
        display.setBackgroundColor(org.bukkit.Color.fromARGB(64, 0, 0, 0));
    });
}
```

Usage :

```java
Location loc = player.getLocation().add(0, 2.5, 0);
TextDisplay holo = creerHologramme(loc,
        "§6§lBOUTIQUE\n§7Clique pour ouvrir\n§e★★★★★");
```

Avantages des `TextDisplay` :
- **Multi-lignes natif** (`\n`) — une seule entité pour tout le panneau.
- **Billboard** : le texte se tourne automatiquement vers le joueur.
- Fond, ombre, échelle, transparence configurables.
- Bien plus **léger** que l'ancienne méthode.

### Modifier ou supprimer

```java
holo.setText("§aNouveau texte !");   // mise à jour instantanée
holo.remove();                        // supprimer l'hologramme
```

> ⚠️ Les `TextDisplay` sont des **entités** : elles **persistent** dans le monde après un
> redémarrage. Pense à les **supprimer** (`remove()`) quand elles ne servent plus, ou à
> les recréer au démarrage (et nettoyer les anciennes) pour éviter les doublons.

---

## 10. Ancienne méthode : l'ArmorStand invisible

Avant les Display Entities, on utilisait un **ArmorStand** invisible avec un nom
personnalisé. À connaître car beaucoup de tutoriels et plugins l'utilisent encore.

```java
import org.bukkit.entity.ArmorStand;
import org.bukkit.entity.EntityType;

ArmorStand stand = (ArmorStand) loc.getWorld()
        .spawnEntity(loc, EntityType.ARMOR_STAND);
stand.setCustomName("§6Mon hologramme");
stand.setCustomNameVisible(true);
stand.setVisible(false);       // armure invisible
stand.setGravity(false);       // ne tombe pas
stand.setMarker(true);         // pas de hitbox
stand.setInvulnerable(true);
```

> 🧠 Inconvénient majeur : **une ligne = un ArmorStand**. Pour un panneau de 4 lignes, il
> faut 4 entités empilées (espacées d'environ 0,25 bloc en Y). Les `TextDisplay` règlent
> ce problème. **Préfère TextDisplay en 1.21.**

---

## 11. 💡 Pour des hologrammes avancés

Pour des hologrammes interactifs, par joueur, animés, ou liés à des placeholders, des
bibliothèques dédiées sont la solution :
- **DecentHolograms** — populaire, riche, gère PlaceholderAPI.
- **FancyHolograms** — moderne, basé sur les Display Entities.

Tu déclares une dépendance « soft » et tu appelles leur API. Mais pour des besoins
simples, `TextDisplay` natif suffit largement.

---

## 📝 Exercices

1. Crée un scoreboard affichant le nom du joueur, sa vie, et les coordonnées, mis à jour
   chaque seconde (avec la méthode Teams pour éviter le clignotement).
2. Crée une commande `/timer <secondes>` qui lance une BossBar de compte à rebours qui se
   vide, et passe au rouge dans les 5 dernières secondes.
3. Crée `/holo <texte>` qui pose un `TextDisplay` multi-lignes (sépare par `|` → `\n`)
   2 blocs au-dessus du joueur.
4. Crée `/holoremove` qui supprime tous les `TextDisplay` proches du joueur (parcours
   `world.getNearbyEntities`).

---

## 🧠 Ce qu'il faut retenir

- **Scoreboard** : `Objective` en `SIDEBAR`, lignes triées par leur **score** ; chaque entrée doit être **unique**.
- Pour du dynamique **sans clignotement**, utilise les **Teams** (texte dans le préfixe) — ou la lib **FastBoard**.
- **BossBar** : `Bukkit.createBossBar(...)`, `setProgress(0..1)`, `addPlayer`, idéale pour timers.
- **Hologrammes** : préfère les **`TextDisplay`** (1.19.4+) — multi-lignes, billboard, légers.
- Les `TextDisplay`/ArmorStands sont des **entités persistantes** : pense à les `remove()`.

---

[⬅️ Précédent](./16-bonnes-pratiques.md) | [Sommaire](./README.md) | [Suivant : Créer un mini-jeu UHC ➡️](./18-minijeu-uhc.md)
