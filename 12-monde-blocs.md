# Chapitre 12 — Mondes, blocs & locations

[⬅️ Précédent](./11-scheduler.md) | [Sommaire](./README.md) | [Suivant ➡️](./13-donnees-persistance.md)

---

## 🎯 Objectifs

- Manipuler une **`Location`** (position dans un monde).
- Lire et modifier des **blocs**.
- Utiliser les **vecteurs** pour la physique (vitesse, direction).
- Gérer plusieurs mondes.

---

## 1. La `Location` : une position dans le monde

Une `Location` combine un **monde** et des **coordonnées** (x, y, z) plus une orientation
(yaw, pitch).

```java
import org.bukkit.Location;
import org.bukkit.World;

World monde = player.getWorld();
Location loc = new Location(monde, 100.5, 64, -200.5);

// Lire les composantes
double x = loc.getX();
double y = loc.getY();
double z = loc.getZ();
float yaw = loc.getYaw();      // rotation gauche/droite
float pitch = loc.getPitch();  // rotation haut/bas
```

### Opérations utiles

```java
loc.add(0, 1, 0);                       // monter d'un bloc
loc.subtract(5, 0, 0);                  // reculer en X
double dist = loc1.distance(loc2);      // distance entre deux points
Location milieu = loc.clone().add(0, 2, 0);   // clone pour ne pas modifier l'original
```

> ⚠️ **Piège :** `add()` **modifie** la Location d'origine. Si tu veux une copie modifiée,
> utilise **`.clone().add(...)`**. Oublier le `clone()` corrompt souvent les positions
> stockées.

---

## 2. Les blocs

Un **`Block`** est un bloc placé dans le monde, à une position donnée.

```java
import org.bukkit.block.Block;
import org.bukkit.Material;

// Le bloc à une location
Block bloc = loc.getBlock();

// Lire / changer son type
Material type = bloc.getType();
bloc.setType(Material.GOLD_BLOCK);

// Le bloc sous les pieds du joueur
Block sous = player.getLocation().subtract(0, 1, 0).getBlock();

// Relatif (voisin)
Block dessus = bloc.getRelative(org.bukkit.block.BlockFace.UP);
```

### Exemple : poser une plateforme sous le joueur

```java
Location centre = player.getLocation().subtract(0, 1, 0);
for (int dx = -2; dx <= 2; dx++) {
    for (int dz = -2; dz <= 2; dz++) {
        centre.clone().add(dx, 0, dz).getBlock().setType(Material.GLASS);
    }
}
```

> 🧠 Modifier des blocs en masse est coûteux. Pour de **gros volumes**, fais-le par petits
> lots via le scheduler, ou utilise une API dédiée (FAWE) — sinon le serveur lague.

---

## 3. Les vecteurs (`Vector`)

Un **`Vector`** représente une **direction** ou une **vitesse** dans l'espace. Très utile
pour propulser, tirer, viser.

```java
import org.bukkit.util.Vector;

// Direction du regard du joueur
Vector direction = player.getLocation().getDirection();

// Propulser le joueur dans la direction de son regard
player.setVelocity(direction.multiply(2));

// Saut « boosté » vers le haut
player.setVelocity(player.getVelocity().setY(1.2));
```

### Exemple : un « lance-joueur »

```java
@EventHandler
public void onInteract(PlayerInteractEvent event) {
    if (event.getAction() == Action.RIGHT_CLICK_AIR) {
        Player p = event.getPlayer();
        Vector boost = p.getLocation().getDirection().multiply(3).setY(1);
        p.setVelocity(boost);
        p.playSound(p.getLocation(), Sound.ENTITY_FIREWORK_ROCKET_LAUNCH, 1f, 1f);
    }
}
```

---

## 4. Gérer plusieurs mondes

```java
import org.bukkit.Bukkit;
import org.bukkit.World;

// Tous les mondes
for (World w : Bukkit.getWorlds()) {
    System.out.println(w.getName());
}

// Un monde par son nom
World nether = Bukkit.getWorld("world_nether");

// Infos du monde
World monde = player.getWorld();
long heure = monde.getTime();           // 0 = aube, 6000 = midi, 18000 = minuit
monde.setTime(6000);                    // mettre midi
monde.setStorm(false);                  // arrêter la pluie
monde.setDifficulty(Difficulty.HARD);
Location spawn = monde.getSpawnLocation();
```

### Faire pousser, frapper la foudre, etc.

```java
monde.strikeLightning(loc);             // éclair (avec dégâts)
monde.strikeLightningEffect(loc);       // éclair visuel sans dégâts
monde.spawnEntity(loc, EntityType.ZOMBIE);   // faire apparaître une entité
```

---

## 5. Les entités (aperçu)

Au-delà des joueurs, tu peux créer et manipuler des **entités** (mobs, items au sol…) :

```java
import org.bukkit.entity.EntityType;
import org.bukkit.entity.Zombie;

Zombie zombie = (Zombie) monde.spawnEntity(loc, EntityType.ZOMBIE);
zombie.setCustomName("§cBoss");
zombie.setCustomNameVisible(true);
zombie.setHealth(40.0);

// Lâcher un item au sol
monde.dropItem(loc, new ItemStack(Material.DIAMOND));
```

> 🧠 Les entités partagent beaucoup avec les joueurs (`Player` est une entité spéciale) :
> `teleport`, `setVelocity`, effets de potion, PDC… Les concepts se réutilisent.

---

## 6. Le raycasting : viser un bloc/une entité

Savoir ce que le joueur regarde :

```java
// Le bloc visé jusqu'à 5 blocs de distance
Block cible = player.getTargetBlockExact(5);
if (cible != null) {
    player.sendMessage("Tu regardes : " + cible.getType());
}

// Raycast complet (bloc OU entité)
RayTraceResult res = player.rayTraceBlocks(10);
```

---

## 📝 Exercices

1. `/setwarp` et `/warp` : sauvegarde une location (cf. chapitre 10) et téléporte-toi dessus.
2. Crée un objet « bâton de foudre » : clic droit frappe la foudre sur le bloc visé.
3. Crée une commande `/platform` qui pose une plateforme de verre 5×5 sous le joueur.
4. Crée `/launch` qui propulse le joueur dans la direction de son regard.
5. `/time <jour|nuit>` qui change l'heure du monde du joueur.

---

## 🧠 Ce qu'il faut retenir

- Une **`Location`** = monde + (x, y, z) + (yaw, pitch) ; `add()` modifie → utilise `.clone()`.
- Un **`Block`** se lit/modifie via `loc.getBlock()`, `setType()`, `getRelative()`.
- Un **`Vector`** représente direction/vitesse → `setVelocity` pour propulser.
- `Bukkit.getWorld(nom)` / `getWorlds()` ; le monde gère heure, météo, spawn, entités.
- Les **entités** réutilisent les mêmes concepts que les joueurs.

---

[⬅️ Précédent](./11-scheduler.md) | [Sommaire](./README.md) | [Suivant : Sauvegarder les données ➡️](./13-donnees-persistance.md)
