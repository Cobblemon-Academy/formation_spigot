# Chapitre 11 — Le scheduler (tâches)

[⬅️ Précédent](./10-configuration.md) | [Sommaire](./README.md) | [Suivant ➡️](./12-monde-blocs.md)

---

## 🎯 Objectifs

- Comprendre les **ticks** et le thread principal.
- Exécuter une tâche **différée** ou **répétée**.
- Utiliser les tâches **asynchrones** sans danger.
- Annuler une tâche.

---

## 1. Les ticks et le thread principal

Le serveur Minecraft tourne en **ticks** : il met à jour le monde **20 fois par seconde**.

```
1 seconde = 20 ticks
1 tick    = 50 millisecondes
```

Presque tout le jeu s'exécute sur **un seul thread**, le **thread principal** (*main
thread*). C'est important :

> ⚠️ **Règle d'or :** toute manipulation du monde, des entités, des joueurs et des
> inventaires **doit** se faire sur le **thread principal**. L'API Bukkit n'est **pas
> thread-safe**.

Le **scheduler** sert à planifier du code : « dans 5 secondes », « toutes les secondes »,
ou « en arrière-plan sans bloquer le serveur ».

---

## 2. Une tâche différée (`runTaskLater`)

Exécuter du code **plus tard**, une seule fois :

```java
import org.bukkit.Bukkit;

// Dans 100 ticks (= 5 secondes)
Bukkit.getScheduler().runTaskLater(plugin, () -> {
    player.sendMessage("§a5 secondes se sont écoulées !");
}, 100L);
```

Signature : `runTaskLater(plugin, tâche, délaiEnTicks)`.

> 💡 `plugin` est ton instance (`this` ou `MonPlugin.getInstance()`). Le délai est
> **toujours en ticks** : multiplie les secondes par 20.

---

## 3. Une tâche répétée (`runTaskTimer`)

Exécuter du code **régulièrement** :

```java
// Démarre après 0 tick, se répète toutes les 20 ticks (1 seconde)
Bukkit.getScheduler().runTaskTimer(plugin, () -> {
    Bukkit.broadcastMessage("§7Message automatique toutes les secondes");
}, 0L, 20L);
```

Signature : `runTaskTimer(plugin, tâche, délaiAvantDébut, période)`.

### Exemple : un compte à rebours

```java
new BukkitRunnable() {
    int secondes = 10;

    @Override
    public void run() {
        if (secondes <= 0) {
            Bukkit.broadcastMessage("§aC'est parti !");
            cancel();              // arrêter la tâche
            return;
        }
        Bukkit.broadcastMessage("§eDébut dans " + secondes + "s...");
        secondes--;
    }
}.runTaskTimer(plugin, 0L, 20L);
```

> 🧠 La classe **`BukkitRunnable`** est très pratique pour les tâches répétées : elle
> fournit `cancel()` pour s'arrêter elle-même, et permet de garder un **état** (ici
> `secondes`).

---

## 4. Annuler une tâche

Chaque tâche a un **identifiant** ou un objet `BukkitTask` pour l'annuler.

```java
import org.bukkit.scheduler.BukkitTask;

BukkitTask tache = Bukkit.getScheduler().runTaskTimer(plugin, () -> {
    // ...
}, 0L, 20L);

// Plus tard
tache.cancel();

// Ou via l'id
int id = tache.getTaskId();
Bukkit.getScheduler().cancelTask(id);
```

> ⚠️ **N'oublie pas d'annuler tes tâches répétées** dans `onDisable`, sinon elles
> peuvent continuer après un reload et provoquer des erreurs.

---

## 5. Les tâches asynchrones

Pour un travail **lourd** qui ne touche **pas** au monde (requête base de données, appel
web, lecture de gros fichier), utilise une tâche **asynchrone** pour ne pas geler le
serveur :

```java
Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
    // ✅ OK : opérations longues SANS toucher au jeu
    String donnees = lireDepuisBaseDeDonnees();

    // ❌ INTERDIT ici : modifier le monde, téléporter, donner des items...
});
```

> 🧠 **Async = en arrière-plan, sur un autre thread.** Parfait pour l'I/O lent, mais
> **interdiction absolue** d'y toucher à l'API du jeu.

---

## 6. Le pattern « async puis sync »

Le schéma le plus important de la concurrence Spigot : faire le travail lourd en async,
puis **revenir sur le thread principal** pour appliquer le résultat au jeu.

```java
Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {

    // 1. Travail lourd en arrière-plan (ex. charger les données du joueur)
    PlayerData data = chargerDepuisBase(player.getUniqueId());

    // 2. Revenir sur le thread principal pour agir sur le jeu
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.sendMessage("§aDonnées chargées : " + data.getCoins() + " pièces");
        // ici on PEUT manipuler le joueur en sécurité
    });
});
```

> 🧠 Mémorise ce **sandwich** : `runTaskAsynchronously` (travail) → `runTask` (résultat
> sur le jeu). C'est LE pattern pour les bases de données et les API externes.

---

## 7. Tableau récapitulatif

| Méthode | Quand l'utiliser |
|---------|------------------|
| `runTask` | exécuter sur le thread principal (depuis un contexte async) |
| `runTaskLater` | une fois, après un délai |
| `runTaskTimer` | en boucle, à intervalle régulier |
| `runTaskAsynchronously` | travail lourd hors du jeu (I/O) |
| `runTaskTimerAsynchronously` | boucle async (ex. ping périodique) |

---

## 📝 Exercices

1. À la connexion d'un joueur, envoie-lui un message de bienvenue **3 secondes** après son
   arrivée.
2. Crée une tâche répétée qui affiche l'heure du serveur dans le chat toutes les 30 secondes,
   et annule-la dans `onDisable`.
3. Fais un compte à rebours de 5 à 0 avec `BukkitRunnable`, puis téléporte le joueur au spawn.
4. Simule un chargement async (avec `Thread.sleep(1000)`) puis affiche le résultat au
   joueur via le pattern async→sync.

---

## 🧠 Ce qu'il faut retenir

- Le serveur tourne à **20 ticks/seconde** sur **un thread principal** non thread-safe.
- `runTaskLater` (différé), `runTaskTimer` (répété) ; délais **en ticks** (× 20 pour des secondes).
- **`BukkitRunnable`** gère état + `cancel()` ; annule tes tâches dans `onDisable`.
- Travail lourd → **async** (`runTaskAsynchronously`), **sans** toucher au jeu.
- Pattern essentiel : **async (travail) → sync (résultat sur le jeu)**.

---

[⬅️ Précédent](./10-configuration.md) | [Sommaire](./README.md) | [Suivant : Mondes, blocs & locations ➡️](./12-monde-blocs.md)
