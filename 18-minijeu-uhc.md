# Chapitre 18 — Créer un mini-jeu : un UHC

[⬅️ Précédent](./17-scoreboard-bossbar-hologrammes.md) | [🏠 Sommaire](./README.md)

---

## 🎯 Objectif

Construire un **mini-jeu UHC** (*Ultra Hardcore*) fonctionnel. C'est le projet le plus
complet de la formation : il réunit **machine à états**, **événements**, **scheduler**,
**world border**, **scoreboard** et **bossbar**.

### Les règles d'un UHC

- **Pas de régénération naturelle** : la vie ne remonte qu'avec des pommes d'or, potions…
- Les joueurs sont **dispersés** (scatter) aléatoirement sur la carte.
- Une **période de grâce** : le PvP est désactivé au début (le temps de s'équiper).
- Puis le **PvP s'active**.
- La **bordure du monde rétrécit** progressivement pour forcer les rencontres.
- **Dernier survivant gagne.**

> 💡 On va construire une version simplifiée mais **jouable**. À la fin, des pistes
> d'amélioration te permettront d'en faire un vrai mode de jeu.

---

## 1. L'architecture : une machine à états

Un mini-jeu est avant tout une **machine à états** (*state machine*) : le jeu passe par
des **phases** successives, et le comportement dépend de la phase courante.

```
   WAITING ──▶ STARTING ──▶ GRACE ──▶ PVP ──▶ SHRINK ──▶ ENDING
   (lobby)    (décompte)   (PvP off)  (PvP)  (bordure)  (victoire)
```

```java
package com.exemple.uhc;

public enum GameState {
    WAITING,    // en attente de joueurs (lobby)
    STARTING,   // décompte avant le lancement
    GRACE,      // partie lancée, PvP désactivé
    PVP,        // PvP activé
    SHRINK,     // la bordure rétrécit (phase finale)
    ENDING      // partie terminée
}
```

> 🧠 **Tout** mini-jeu repose sur ce principe : un `GameState`, et chaque event/tâche
> vérifie l'état courant avant d'agir. C'est la base à retenir.

---

## 2. La structure du projet

```
com.exemple.uhc
├── UHCPlugin.java          (classe principale)
├── GameState.java          (l'enum des phases)
├── GameManager.java        (le cœur : état, joueurs, timer, bordure)
├── ScatterManager.java     (dispersion des joueurs)
├── UHCScoreboard.java       (affichage latéral)
├── listeners/
│   ├── RegenListener.java   (bloque la régénération)
│   ├── CombatListener.java  (gère le PvP selon la phase)
│   └── DeathListener.java   (élimination + détection du gagnant)
└── commands/
    └── UHCCommand.java      (/uhc start, join...)
```

---

## 3. La classe principale

```java
package com.exemple.uhc;

import org.bukkit.plugin.java.JavaPlugin;
import com.exemple.uhc.listeners.*;
import com.exemple.uhc.commands.UHCCommand;

public final class UHCPlugin extends JavaPlugin {

    private static UHCPlugin instance;
    private GameManager game;

    @Override
    public void onEnable() {
        instance = this;
        this.game = new GameManager(this);

        // Listeners
        getServer().getPluginManager().registerEvents(new RegenListener(game), this);
        getServer().getPluginManager().registerEvents(new CombatListener(game), this);
        getServer().getPluginManager().registerEvents(new DeathListener(game), this);

        // Commande
        getCommand("uhc").setExecutor(new UHCCommand(game));

        getLogger().info("UHC prêt !");
    }

    @Override
    public void onDisable() {
        game.arreterTaches();
    }

    public static UHCPlugin getInstance() { return instance; }
    public GameManager getGame() { return game; }
}
```

`plugin.yml` :

```yaml
name: UHC
version: '${version}'
main: com.exemple.uhc.UHCPlugin
api-version: '1.21'
commands:
  uhc:
    description: Gérer la partie UHC
    usage: /uhc <start|join|stop>
```

---

## 4. Le GameManager (le cœur du jeu)

C'est la classe centrale. Elle détient l'**état**, la **liste des joueurs vivants**, le
**timer**, la **bossbar** et pilote les **transitions de phase**.

```java
package com.exemple.uhc;

import org.bukkit.*;
import org.bukkit.boss.*;
import org.bukkit.entity.Player;
import org.bukkit.scheduler.BukkitTask;
import java.util.*;

public class GameManager {

    private final UHCPlugin plugin;
    private GameState state = GameState.WAITING;

    // Joueurs encore en vie (par UUID)
    private final Set<UUID> vivants = new HashSet<>();

    private BossBar bossBar;
    private BukkitTask boucle;
    private int secondes = 0;   // temps écoulé depuis le lancement

    // Réglages (en secondes)
    private static final int DUREE_GRACE   = 120;   // 2 min sans PvP
    private static final int DEBUT_SHRINK  = 600;   // bordure rétrécit à 10 min
    private static final double BORDURE_INITIALE = 1000;
    private static final double BORDURE_FINALE   = 50;
    private static final int DUREE_SHRINK  = 300;   // rétrécit en 5 min

    public GameManager(UHCPlugin plugin) {
        this.plugin = plugin;
    }

    public GameState getState() { return state; }
    public Set<UUID> getVivants() { return vivants; }
    public int getSecondes() { return secondes; }

    // ----- Lancement de la partie -----
    public void demarrer() {
        if (state != GameState.WAITING) return;

        World monde = Bukkit.getWorlds().get(0);

        // 1. Régler la bordure du monde
        WorldBorder border = monde.getWorldBorder();
        border.setCenter(0, 0);
        border.setSize(BORDURE_INITIALE);

        // 2. Désactiver la régénération naturelle (règle UHC)
        monde.setGameRule(GameRule.NATURAL_REGENERATION, false);

        // 3. Préparer chaque joueur
        vivants.clear();
        for (Player p : Bukkit.getOnlinePlayers()) {
            preparerJoueur(p);
            vivants.add(p.getUniqueId());
        }

        // 4. Disperser les joueurs (chapitre suivant de cette classe)
        new ScatterManager().disperser(Bukkit.getOnlinePlayers(),
                monde, BORDURE_INITIALE / 2 - 10);

        // 5. BossBar
        bossBar = Bukkit.createBossBar("§aPériode de grâce", BarColor.GREEN, BarStyle.SOLID);
        for (Player p : Bukkit.getOnlinePlayers()) bossBar.addPlayer(p);

        // 6. Passer en phase GRACE et lancer la boucle
        state = GameState.GRACE;
        secondes = 0;
        Bukkit.broadcastMessage("§6§lUHC §7» §eLa partie commence ! PvP dans "
                + DUREE_GRACE + "s.");
        lancerBoucle();
    }

    private void preparerJoueur(Player p) {
        p.setGameMode(GameMode.SURVIVAL);
        p.getInventory().clear();
        p.setHealth(p.getAttribute(Attribute.MAX_HEALTH).getValue());
        p.setFoodLevel(20);
        p.setSaturation(20f);
        p.setExp(0);
        p.setLevel(0);
        p.setFireTicks(0);
        for (var effet : p.getActivePotionEffects()) {
            p.removePotionEffect(effet.getType());
        }
    }

    // ----- La boucle principale (1 fois par seconde) -----
    private void lancerBoucle() {
        boucle = Bukkit.getScheduler().runTaskTimer(plugin, () -> {
            secondes++;
            gererPhases();
            mettreAJourAffichage();
        }, 20L, 20L);
    }

    // ----- Transitions de phase selon le temps -----
    private void gererPhases() {
        World monde = Bukkit.getWorlds().get(0);

        // Fin de la grâce → PvP
        if (state == GameState.GRACE && secondes >= DUREE_GRACE) {
            state = GameState.PVP;
            bossBar.setColor(BarColor.RED);
            Bukkit.broadcastMessage("§c§lLe PvP est maintenant ACTIVÉ !");
            for (Player p : Bukkit.getOnlinePlayers()) {
                p.playSound(p.getLocation(), Sound.ENTITY_ENDER_DRAGON_GROWL, 1f, 1f);
            }
        }

        // Début du rétrécissement de la bordure
        if (state == GameState.PVP && secondes >= DEBUT_SHRINK) {
            state = GameState.SHRINK;
            monde.getWorldBorder().setSize(BORDURE_FINALE, DUREE_SHRINK);
            Bukkit.broadcastMessage("§b§lLa bordure commence à rétrécir !");
        }
    }

    // ----- Mise à jour bossbar (le scoreboard a sa propre tâche) -----
    private void mettreAJourAffichage() {
        if (state == GameState.GRACE) {
            int restant = DUREE_GRACE - secondes;
            bossBar.setTitle("§aGrâce — PvP dans §e" + restant + "s");
            bossBar.setProgress(Math.max(0, (double) restant / DUREE_GRACE));
        } else {
            bossBar.setTitle("§cPvP actif §7| §f" + vivants.size() + " survivants");
            bossBar.setProgress(1.0);
        }
    }

    // ----- Élimination d'un joueur -----
    public void eliminer(Player p) {
        if (!vivants.remove(p.getUniqueId())) return;

        p.setGameMode(GameMode.SPECTATOR);
        Bukkit.broadcastMessage("§7» §c" + p.getName()
                + " §7a été éliminé ! §8(" + vivants.size() + " restants)");

        verifierVictoire();
    }

    private void verifierVictoire() {
        if (state == GameState.ENDING) return;
        if (vivants.size() <= 1) {
            state = GameState.ENDING;
            String gagnant = vivants.isEmpty() ? "Personne"
                    : Bukkit.getPlayer(vivants.iterator().next()).getName();
            Bukkit.broadcastMessage("§6§l╔══════════════════╗");
            Bukkit.broadcastMessage("§6§l  VICTOIRE : §e" + gagnant);
            Bukkit.broadcastMessage("§6§l╚══════════════════╝");
            for (Player p : Bukkit.getOnlinePlayers()) {
                p.playSound(p.getLocation(), Sound.UI_TOAST_CHALLENGE_COMPLETE, 1f, 1f);
            }
            arreterTaches();
        }
    }

    public String tempsFormate() {
        return String.format("%02d:%02d", secondes / 60, secondes % 60);
    }

    public double tailleBordure() {
        return Bukkit.getWorlds().get(0).getWorldBorder().getSize();
    }

    public void arreterTaches() {
        if (boucle != null) boucle.cancel();
        if (bossBar != null) bossBar.removeAll();
    }
}
```

> 🧠 Observe la structure : **une boucle d'une seconde** qui (1) incrémente le temps,
> (2) gère les transitions de phase, (3) met à jour l'affichage. C'est le squelette de
> **presque tous** les mini-jeux.

---

## 5. Disperser les joueurs (ScatterManager)

Au lancement, on téléporte chaque joueur à une position **aléatoire** dans la bordure, sur
un bloc **sûr**.

```java
package com.exemple.uhc;

import org.bukkit.*;
import org.bukkit.entity.Player;
import java.util.*;
import java.util.concurrent.ThreadLocalRandom;

public class ScatterManager {

    public void disperser(Collection<? extends Player> joueurs, World monde, double rayon) {
        for (Player p : joueurs) {
            Location loc = positionAleatoireSure(monde, rayon);
            p.teleport(loc);
        }
    }

    private Location positionAleatoireSure(World monde, double rayon) {
        ThreadLocalRandom rng = ThreadLocalRandom.current();

        for (int essai = 0; essai < 50; essai++) {
            int x = rng.nextInt((int) -rayon, (int) rayon);
            int z = rng.nextInt((int) -rayon, (int) rayon);

            // Plus haut bloc à cette colonne
            int y = monde.getHighestBlockYAt(x, z);
            Block sol = monde.getBlockAt(x, y, z);

            // Éviter eau et lave
            Material type = sol.getType();
            if (type != Material.WATER && type != Material.LAVA) {
                return new Location(monde, x + 0.5, y + 1, z + 0.5);
            }
        }
        // Repli : le spawn du monde
        return monde.getSpawnLocation();
    }
}
```

> ⚠️ `getHighestBlockYAt` force le **chargement des chunks** : pour beaucoup de joueurs sur
> une grande carte, fais le scatter **progressivement** (un joueur par tick via le
> scheduler) afin de ne pas figer le serveur.

---

## 6. Bloquer la régénération (RegenListener)

La règle `NATURAL_REGENERATION = false` suffit généralement, mais on peut **verrouiller**
explicitement la régénération « par satiété » via l'événement, tout en laissant agir les
pommes d'or et potions.

```java
package com.exemple.uhc.listeners;

import com.exemple.uhc.*;
import org.bukkit.event.*;
import org.bukkit.event.entity.EntityRegainHealthEvent;
import org.bukkit.event.entity.EntityRegainHealthEvent.RegainReason;

public class RegenListener implements Listener {
    private final GameManager game;
    public RegenListener(GameManager game) { this.game = game; }

    @EventHandler
    public void onRegen(EntityRegainHealthEvent event) {
        // Pendant la partie uniquement
        if (game.getState() == GameState.WAITING
                || game.getState() == GameState.ENDING) return;

        // Bloquer la régénération naturelle (faim/satiété),
        // mais autoriser pommes d'or, potions, etc.
        if (event.getRegainReason() == RegainReason.SATIATED
                || event.getRegainReason() == RegainReason.REGEN) {
            event.setCancelled(true);
        }
    }
}
```

| `RegainReason` | Source |
|----------------|--------|
| `SATIATED` | régénération naturelle (barre de faim pleine) |
| `REGEN` | régénération de pic (faim à 20) |
| `MAGIC` | pomme d'or, potion de soin → **à laisser passer** |
| `MAGIC_REGEN` | effet Régénération → **à laisser passer** |

---

## 7. Gérer le PvP selon la phase (CombatListener)

Pendant la **grâce**, on annule les dégâts entre joueurs.

```java
package com.exemple.uhc.listeners;

import com.exemple.uhc.*;
import org.bukkit.entity.*;
import org.bukkit.event.*;
import org.bukkit.event.entity.EntityDamageByEntityEvent;

public class CombatListener implements Listener {
    private final GameManager game;
    public CombatListener(GameManager game) { this.game = game; }

    @EventHandler
    public void onDamage(EntityDamageByEntityEvent event) {
        // Seulement joueur contre joueur
        if (!(event.getEntity() instanceof Player)) return;

        Entity source = event.getDamager();
        // Gérer aussi les flèches : remonter au tireur
        if (source instanceof Projectile proj
                && proj.getShooter() instanceof Player tireur) {
            source = tireur;
        }
        if (!(source instanceof Player)) return;

        // Annuler le PvP tant qu'on n'est pas en phase de combat
        if (game.getState() == GameState.GRACE
                || game.getState() == GameState.STARTING
                || game.getState() == GameState.WAITING) {
            event.setCancelled(true);
        }
    }
}
```

> 🧠 Pense aux **flèches** : un `EntityDamageByEntityEvent` causé par un tir a pour
> `damager` la **flèche** (`Projectile`), pas le joueur. On remonte au `getShooter()`.

---

## 8. Gérer les morts et la victoire (DeathListener)

```java
package com.exemple.uhc.listeners;

import com.exemple.uhc.GameManager;
import org.bukkit.event.*;
import org.bukkit.event.entity.PlayerDeathEvent;
import org.bukkit.event.player.PlayerQuitEvent;

public class DeathListener implements Listener {
    private final GameManager game;
    public DeathListener(GameManager game) { this.game = game; }

    @EventHandler
    public void onDeath(PlayerDeathEvent event) {
        game.eliminer(event.getEntity());   // passe en spectateur + vérifie la victoire
    }

    @EventHandler
    public void onQuit(PlayerQuitEvent event) {
        // Un joueur qui se déconnecte est considéré éliminé
        if (game.getVivants().contains(event.getPlayer().getUniqueId())) {
            game.eliminer(event.getPlayer());
        }
    }
}
```

> 💡 On gère aussi le **départ** d'un joueur (`PlayerQuitEvent`) : sinon, un joueur qui se
> déconnecte resterait « en vie » et bloquerait la détection du gagnant.

---

## 9. Le scoreboard de la partie

On réutilise la classe `FastScoreboard` du chapitre 17 pour afficher les infos en direct.

```java
package com.exemple.uhc;

import org.bukkit.Bukkit;
import org.bukkit.entity.Player;

public class UHCScoreboard {
    private final GameManager game;
    private final UHCPlugin plugin;

    public UHCScoreboard(UHCPlugin plugin, GameManager game) {
        this.plugin = plugin;
        this.game = game;
    }

    public void demarrer() {
        Bukkit.getScheduler().runTaskTimer(plugin, () -> {
            for (Player p : Bukkit.getOnlinePlayers()) {
                FastScoreboard sb = new FastScoreboard("§6§lUHC");
                sb.setLigne(5, "§7━━━━━━━━━━");
                sb.setLigne(4, "§fSurvivants : §a" + game.getVivants().size());
                sb.setLigne(3, "§fTemps : §e" + game.tempsFormate());
                sb.setLigne(2, "§fBordure : §b" + (int) game.tailleBordure());
                sb.setLigne(1, "§ePhase : " + game.getState());
                sb.appliquer(p);
            }
        }, 0L, 20L);
    }
}
```

> 🟣 Pour la propreté, on créerait **un** `FastScoreboard` par joueur (gardé en cache) et
> on mettrait juste à jour ses lignes, plutôt que d'en recréer un chaque seconde. Ici on
> reste simple pour l'exemple. Démarre-le dans `GameManager.demarrer()`.

---

## 10. La commande `/uhc`

```java
package com.exemple.uhc.commands;

import com.exemple.uhc.*;
import org.bukkit.command.*;

public class UHCCommand implements CommandExecutor {
    private final GameManager game;
    public UHCCommand(GameManager game) { this.game = game; }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!sender.hasPermission("uhc.admin")) {
            sender.sendMessage("§cPermission refusée.");
            return true;
        }
        if (args.length == 0) {
            sender.sendMessage("§eUsage : /uhc <start|stop>");
            return true;
        }

        switch (args[0].toLowerCase()) {
            case "start" -> {
                game.demarrer();
                sender.sendMessage("§aPartie lancée !");
            }
            case "stop" -> {
                game.arreterTaches();
                sender.sendMessage("§cPartie arrêtée.");
            }
            default -> sender.sendMessage("§cSous-commande inconnue.");
        }
        return true;
    }
}
```

---

## 11. Tester

1. `gradle build`, copie le `.jar` dans `plugins/`, redémarre.
2. Connecte-toi avec **plusieurs comptes** (ou demande à des amis) — minimum 2 pour gagner.
3. `/uhc start` : observe le scatter, la bossbar de grâce, le scoreboard.
4. Attends la fin de la grâce → le PvP s'active.
5. Élimine les autres → message de victoire. ✅

> 💡 Pour tester seul, réduis `DUREE_GRACE` à 10 s, `DEBUT_SHRINK` à 30 s, et la bordure à
> de petites valeurs.

---

## 12. 🚀 Améliorations pour un vrai UHC

Tu as les fondations. Voici comment aller plus loin :

| Idée | Notion mobilisée |
|------|------------------|
| **Lobby + attente de joueurs** (état `WAITING`, démarrage auto à N joueurs) | machine à états |
| **Décompte de lancement** (`STARTING`, 10→0 avec titres) | scheduler + `sendTitle` |
| **Équipes** (UHC en duos/trios, friendly fire off) | `Scoreboard` Teams |
| **Pommes d'or nerfées** ou recettes custom | events de craft/consommation |
| **Épisodes de 20 min** (tradition UHC, message « Épisode 2 ») | timer modulo |
| **Mort = chute de la tête du joueur** (loot) | `PlayerDeathEvent` + items custom |
| **Meeting / deathmatch** : téléportation à une arène finale | `Location`, bordure |
| **Statistiques** (kills, victoires) sauvegardées | persistance (chapitre 13) |
| **Spectateurs** qui voient les survivants via un menu | GUI (chapitre 09) |
| **Scénarios** (Cutclean, Blooddiamonds…) | events de minage/loot |

---

## 13. Le pattern à retenir pour TOUT mini-jeu

```
1. Un enum GameState  → les phases du jeu.
2. Un GameManager     → détient l'état, les joueurs, le timer ; pilote les transitions.
3. Une boucle (timer) → fait avancer le temps et déclenche les changements de phase.
4. Des Listeners      → qui vérifient game.getState() avant d'agir.
5. Un affichage       → scoreboard + bossbar mis à jour chaque seconde.
6. Une condition de victoire → vérifiée à chaque élimination.
```

> 🧠 Que tu fasses un **UHC**, un **SkyWars**, un **BedWars** ou un **Spleef**, c'est
> **toujours ce squelette**. Maîtrise-le, et tu peux créer n'importe quel mini-jeu.

---

## 🧠 Ce qu'il faut retenir

- Un mini-jeu = une **machine à états** (`GameState`) pilotée par un **GameManager**.
- Une **boucle d'une seconde** gère le temps, les **transitions de phase** et l'affichage.
- UHC : `GameRule.NATURAL_REGENERATION = false` + filtrage de `EntityRegainHealthEvent`.
- **Scatter** sûr (éviter eau/lave) ; PvP annulé pendant la **grâce** (gère les **flèches**).
- **WorldBorder** : `setSize(taille, secondes)` pour un rétrécissement progressif.
- Élimination → **spectateur** + **vérification du gagnant** (gère aussi les déconnexions).
- Ce squelette se réutilise pour **tous** les mini-jeux.

---

[⬅️ Précédent](./17-scoreboard-bossbar-hologrammes.md) | [🏠 Retour au sommaire](./README.md)

🎉 Tu sais maintenant créer un mini-jeu complet ! Lance-toi sur ton propre mode de jeu. 🚀
