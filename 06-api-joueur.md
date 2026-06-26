# Chapitre 06 — L'API Joueur

[⬅️ Précédent](./05-evenements.md) | [Sommaire](./README.md) | [Suivant ➡️](./07-messages-couleurs.md)

---

## 🎯 Objectifs

- Manipuler un objet `Player` : messages, vie, faim, XP.
- Téléporter et déplacer un joueur.
- Changer son mode de jeu, appliquer des effets, jouer des sons.
- Comprendre la différence `Player` / `OfflinePlayer`.

---

## 1. Obtenir un joueur

Plusieurs sources :

```java
// Depuis un événement
Player p = event.getPlayer();

// Depuis une commande (après vérification instanceof)
Player p = (Player) sender;

// Par son nom (peut être null si hors-ligne)
Player p = Bukkit.getPlayer("Pseudo");

// Par son UUID (identifiant unique, fiable)
Player p = Bukkit.getPlayer(uuid);

// Tous les joueurs connectés
for (Player joueur : Bukkit.getOnlinePlayers()) { ... }
```

> 🧠 **UUID vs nom :** un joueur peut **changer de pseudo**, mais son **UUID** ne change
> jamais. Pour identifier durablement un joueur (sauvegardes), utilise toujours
> **`player.getUniqueId()`**.

---

## 2. Envoyer des messages

```java
player.sendMessage("Bonjour !");
player.sendMessage("§aMessage en vert");   // couleurs au chapitre 07

// Message dans la barre d'action (au-dessus de la barre d'objets)
player.sendActionBar("§eVous entrez dans la zone PvP");

// Titre au centre de l'écran
player.sendTitle("§6Bienvenue", "§7sur le serveur", 10, 70, 20);
//                titre          sous-titre        fadeIn, stay, fadeOut (en ticks)
```

> 💡 1 seconde = **20 ticks**. `sendTitle(..., 10, 70, 20)` = apparition 0,5 s, affichage
> 3,5 s, disparition 1 s.

---

## 3. La vie, la faim, l'expérience

```java
// Vie (par défaut sur 20 = 10 cœurs)
player.setHealth(20.0);                  // soigner au max
player.setHealth(0.0);                   // tuer
double pv = player.getHealth();          // vie actuelle

// Faim (sur 20)
player.setFoodLevel(20);
player.setSaturation(20f);

// Expérience
player.setLevel(30);                     // niveau d'XP
player.giveExp(100);                     // ajouter de l'XP

// Vider/restaurer
player.setFireTicks(0);                  // éteindre le feu
```

> ⚠️ **Piège classique :** `setHealth()` au-delà du **maximum** lève une exception.
> Le max moderne s'obtient ainsi :
> ```java
> double max = player.getAttribute(Attribute.MAX_HEALTH).getValue();
> player.setHealth(max);
> ```
> (Sur d'anciennes versions c'était `getMaxHealth()`, aujourd'hui déprécié.)

---

## 4. Téléporter un joueur

La téléportation utilise une **`Location`** (position dans le monde) :

```java
import org.bukkit.Location;

// Téléporter vers un autre joueur
player.teleport(autreJoueur);

// Téléporter à une position précise
Location spawn = new Location(player.getWorld(), 0.5, 100, 0.5);
player.teleport(spawn);

// Téléporter au spawn du monde
player.teleport(player.getWorld().getSpawnLocation());

// Position actuelle
Location pos = player.getLocation();
double x = pos.getX();
```

(On approfondit `Location` au chapitre 12.)

---

## 5. Le mode de jeu

```java
import org.bukkit.GameMode;

player.setGameMode(GameMode.CREATIVE);
player.setGameMode(GameMode.SURVIVAL);
player.setGameMode(GameMode.ADVENTURE);
player.setGameMode(GameMode.SPECTATOR);

if (player.getGameMode() == GameMode.CREATIVE) {
    // ...
}
```

---

## 6. Le vol, la vitesse, l'invisibilité

```java
// Vol
player.setAllowFlight(true);
player.setFlying(true);

// Vitesse de marche (-1 à 1, défaut ~0.2)
player.setWalkSpeed(0.3f);
player.setFlySpeed(0.2f);

// Position de réapparition (lit / spawn perso)
player.setBedSpawnLocation(player.getLocation(), true);
```

---

## 7. Les effets de potion

```java
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;

// Vitesse II pendant 10 secondes (10 * 20 = 200 ticks), amplificateur 1
player.addPotionEffect(new PotionEffect(
        PotionEffectType.SPEED, 200, 1));

// Effets permanents (durée très longue)
player.addPotionEffect(new PotionEffect(
        PotionEffectType.NIGHT_VISION, Integer.MAX_VALUE, 0, false, false));

// Retirer un effet
player.removePotionEffect(PotionEffectType.SPEED);
```

> 💡 L'**amplificateur** commence à 0 : amplificateur `0` = niveau I, `1` = niveau II.

---

## 8. Jouer des sons et des particules

```java
import org.bukkit.Sound;
import org.bukkit.Particle;

// Son (à la position du joueur)
player.playSound(player.getLocation(), Sound.ENTITY_PLAYER_LEVELUP, 1f, 1f);
//                                      son                          volume, pitch

// Particules
player.getWorld().spawnParticle(Particle.HAPPY_VILLAGER,
        player.getLocation().add(0, 1, 0), 20);
//      type                     position                 quantité
```

> 🟣 Les noms de `Sound`, `Particle` et `Material` évoluent entre versions. En 1.21,
> certains ont changé (ex. `Particle.VILLAGER_HAPPY` → `Particle.HAPPY_VILLAGER`).
> Laisse l'auto-complétion d'IntelliJ te guider.

---

## 9. L'inventaire du joueur (aperçu)

```java
// Donner un objet (chapitre 08 pour les détails)
player.getInventory().addItem(new ItemStack(Material.DIAMOND, 5));

// Vider l'inventaire
player.getInventory().clear();

// Objet en main
ItemStack enMain = player.getInventory().getItemInMainHand();
```

---

## 10. `Player` vs `OfflinePlayer`

- **`Player`** : un joueur **connecté**. On peut tout faire (messages, téléport…).
- **`OfflinePlayer`** : un joueur **éventuellement hors-ligne**. Accès limité (nom, UUID,
  bannissement…), utile pour les sauvegardes et les classements.

```java
OfflinePlayer off = Bukkit.getOfflinePlayer(uuid);
System.out.println(off.getName());
System.out.println(off.hasPlayedBefore());

// Le repasser en Player s'il est en ligne :
if (off.isOnline()) {
    Player enLigne = off.getPlayer();
}
```

---

## 📝 Exercices

1. `/heal` complet : restaure vie, faim, éteint le feu, et joue un son de niveau supérieur.
2. `/spawn` qui téléporte le joueur au spawn du monde avec un titre « Spawn ».
3. `/speed <valeur>` qui change la vitesse de marche (valider la valeur entre 1 et 10,
   puis diviser par 10).
4. Donne au joueur l'effet **Vision nocturne** permanent via une commande `/nightvision`.

---

## 🧠 Ce qu'il faut retenir

- Récupère un joueur via l'événement, la commande, `Bukkit.getPlayer(...)` ou son **UUID**.
- Identifie durablement avec **`getUniqueId()`**, pas le nom (qui peut changer).
- Vie/faim/XP : `setHealth`, `setFoodLevel`, `setLevel`… (attention au max de vie).
- `teleport(Location)`, `setGameMode`, `addPotionEffect`, `playSound`.
- **Player** = connecté ; **OfflinePlayer** = potentiellement hors-ligne (accès réduit).

---

[⬅️ Précédent](./05-evenements.md) | [Sommaire](./README.md) | [Suivant : Messages & couleurs ➡️](./07-messages-couleurs.md)
