# Chapitre 05 — Les événements (Listeners)

[⬅️ Précédent](./04-commandes.md) | [Sommaire](./README.md) | [Suivant ➡️](./06-api-joueur.md)

---

## 🎯 Objectifs

- Comprendre le système d'**événements** de Bukkit.
- Créer et enregistrer un **Listener**.
- **Annuler** un événement (`setCancelled`).
- Maîtriser les **priorités** d'exécution.

---

## 1. Le cœur d'un plugin : réagir aux événements

Un **événement** (event) représente quelque chose qui se passe sur le serveur : un joueur
se connecte, casse un bloc, reçoit des dégâts, envoie un message… Ton plugin **écoute**
ces événements et y **réagit**.

```
Le jeu : "Un joueur a cassé un bloc !"  ──▶  PlayerBreakBlockEvent
                                                     │
                                          Ton Listener réagit :
                                          - donner un objet ?
                                          - annuler l'action ?
                                          - envoyer un message ?
```

Il existe **des centaines** d'événements. Quelques-uns très courants :

| Événement | Déclenché quand… |
|-----------|------------------|
| `PlayerJoinEvent` | un joueur se connecte |
| `PlayerQuitEvent` | un joueur se déconnecte |
| `BlockBreakEvent` | un bloc est cassé |
| `BlockPlaceEvent` | un bloc est posé |
| `PlayerInteractEvent` | clic droit/gauche |
| `EntityDamageEvent` | une entité subit des dégâts |
| `PlayerDeathEvent` | un joueur meurt |
| `AsyncPlayerChatEvent` | un joueur écrit dans le chat |
| `InventoryClickEvent` | clic dans un inventaire |

---

## 2. Créer un Listener

Un Listener est une classe qui **implémente `Listener`** et dont les méthodes de réaction
portent l'annotation **`@EventHandler`**.

```java
package com.exemple.monplugin.listeners;

import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;

public class JoinListener implements Listener {

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        // On récupère le joueur concerné par l'événement
        var player = event.getPlayer();
        player.sendMessage("Bienvenue sur le serveur, " + player.getName() + " !");
    }
}
```

Règles :
- La classe **implémente `Listener`**.
- La méthode porte **`@EventHandler`**.
- Elle prend **un paramètre** : le type d'événement écouté.
- Le nom de la méthode est libre (`onJoin`, `quandJoueurArrive`…).

> 🧠 Chaque événement a des **méthodes** pour obtenir le contexte : `event.getPlayer()`,
> `event.getBlock()`, etc. Consulte la Javadoc de l'événement pour voir ce qui est dispo.

---

## 3. Enregistrer le Listener

⚠️ Un listener **ne fonctionne pas** tant qu'il n'est pas **enregistré** dans `onEnable` :

```java
@Override
public void onEnable() {
    getServer().getPluginManager().registerEvents(new JoinListener(), this);
}
```

> 💡 `registerEvents(listener, plugin)` : le 1er argument est ton listener, le 2e est le
> plugin (`this`). C'est l'**oubli n°2** du débutant après `plugin.yml`.

Tu peux enregistrer plusieurs listeners :

```java
PluginManager pm = getServer().getPluginManager();
pm.registerEvents(new JoinListener(), this);
pm.registerEvents(new BlockListener(), this);
```

---

## 4. Annuler un événement

Beaucoup d'événements sont **annulables** (`Cancellable`). Les annuler empêche l'action
de se produire. Exemple : empêcher de casser certains blocs.

```java
import org.bukkit.Material;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.block.BlockBreakEvent;

public class BlockListener implements Listener {

    @EventHandler
    public void onBreak(BlockBreakEvent event) {
        if (event.getBlock().getType() == Material.DIAMOND_ORE) {
            event.setCancelled(true);   // annule : le bloc ne sera pas cassé
            event.getPlayer().sendMessage("Interdit de miner le diamant ici !");
        }
    }
}
```

> 🧠 `setCancelled(true)` est la mécanique **centrale** des plugins de protection
> (zones, anti-grief, mini-jeux où l'on bloque certaines actions).

---

## 5. Les priorités d'exécution

Quand plusieurs plugins écoutent le **même** événement, l'ordre compte. La priorité se
règle via `@EventHandler(priority = ...)` :

```java
@EventHandler(priority = EventPriority.HIGH)
public void onBreak(BlockBreakEvent event) { ... }
```

Ordre d'exécution (du **premier** au **dernier**) :

```
LOWEST → LOW → NORMAL (défaut) → HIGH → HIGHEST → MONITOR
```

> 🧠 Règles d'or :
> - Plus la priorité est **HAUTE**, plus le plugin s'exécute **tard** → il a le **dernier
>   mot** sur le résultat.
> - **`MONITOR`** sert uniquement à **observer** le résultat final (statistiques, logs) :
>   on n'y modifie **jamais** l'événement.

---

## 6. `ignoreCancelled` : ignorer ce qui est déjà annulé

Si un autre plugin a déjà annulé l'événement, tu peux choisir de ne pas réagir :

```java
@EventHandler(ignoreCancelled = true)
public void onBreak(BlockBreakEvent event) {
    // Ne s'exécute QUE si l'événement n'a pas déjà été annulé
}
```

---

## 7. Exemple complet : messages de connexion personnalisés

```java
public class ConnexionListener implements Listener {

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        // Remplacer le message "X a rejoint la partie"
        event.setJoinMessage("§a+ §7" + event.getPlayer().getName());
        event.getPlayer().sendMessage("§6Bienvenue ! §7Tape /help pour commencer.");
    }

    @EventHandler
    public void onQuit(PlayerQuitEvent event) {
        event.setQuitMessage("§c- §7" + event.getPlayer().getName());
    }
}
```

(Les codes couleur `§a`, `§7`… sont expliqués au chapitre 07.)

---

## 8. ⚠️ Le piège des événements asynchrones

Certains événements, comme **`AsyncPlayerChatEvent`**, s'exécutent sur un **thread
séparé** (asynchrone). Tu **ne dois pas** y manipuler directement le monde, les entités
ou les inventaires : l'API Bukkit n'est **pas thread-safe**.

```java
@EventHandler
public void onChat(AsyncPlayerChatEvent event) {
    // ✅ OK : lire/modifier le message
    event.setMessage(event.getMessage().toUpperCase());

    // ❌ DANGER : ne pas faire d'action sur le monde ici directement.
    // Pour ça, repasse sur le thread principal avec le scheduler (chapitre 11).
}
```

> 🧠 Retiens : « Async » dans le nom = **prudence**. On verra au chapitre 11 comment
> revenir sur le thread principal proprement.

---

## 📝 Exercices

1. Affiche un message dans la console à chaque connexion ET déconnexion d'un joueur.
2. Empêche les joueurs de poser des blocs de TNT (`Material.TNT`) en annulant `BlockPlaceEvent`.
3. Quand un joueur meurt (`PlayerDeathEvent`), envoie-lui un message de réconfort à sa
   réapparition (`PlayerRespawnEvent`).
4. Donne 1 diamant à un joueur qui casse de la pierre (`event.getPlayer().getInventory().addItem(...)`).

<details>
<summary>Indice exercice 2</summary>

```java
@EventHandler
public void onPlace(BlockPlaceEvent event) {
    if (event.getBlock().getType() == Material.TNT) {
        event.setCancelled(true);
        event.getPlayer().sendMessage("§cTNT interdite !");
    }
}
```
</details>

---

## 🧠 Ce qu'il faut retenir

- Un plugin est **événementiel** : « quand X arrive, fais Y ».
- Un **Listener** implémente `Listener` ; chaque réaction porte **`@EventHandler`**.
- Il faut **enregistrer** le listener dans `onEnable` (`registerEvents`).
- `event.setCancelled(true)` **annule** une action annulable.
- Les **priorités** décident de l'ordre ; `MONITOR` = observation seule.
- Les événements **Async** ne doivent pas toucher au monde directement.

---

[⬅️ Précédent](./04-commandes.md) | [Sommaire](./README.md) | [Suivant : L'API Joueur ➡️](./06-api-joueur.md)
