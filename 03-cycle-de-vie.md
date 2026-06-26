# Chapitre 03 — Cycle de vie & structure du plugin

[⬅️ Précédent](./02-premier-plugin.md) | [Sommaire](./README.md) | [Suivant ➡️](./04-commandes.md)

---

## 🎯 Objectifs

- Comprendre en détail `onEnable()` et `onDisable()`.
- Utiliser le **logger** correctement.
- Accéder à l'instance du plugin et au **serveur**.
- Organiser proprement les fichiers de son plugin.

---

## 1. Le cycle de vie d'un plugin

```
Démarrage serveur
      │
      ▼
  onLoad()      (rare, avant l'activation — pour de l'init très précoce)
      │
      ▼
  onEnable()    ← TON point de départ : tout s'enregistre ici
      │
   ... le plugin tourne, réagit aux events et commandes ...
      │
      ▼
  onDisable()   ← arrêt/reload : on sauvegarde et on nettoie
```

- **`onEnable()`** : appelé une fois au chargement. C'est ici qu'on **enregistre** les
  commandes, les listeners, qu'on charge la config, etc.
- **`onDisable()`** : appelé à l'arrêt. C'est ici qu'on **sauvegarde** les données et
  qu'on libère les ressources.

> 🧠 Pense à `onEnable` comme à la « mise en route » et `onDisable` comme au
> « rangement avant de partir ».

---

## 2. Le logger : parler à la console

N'utilise **pas** `System.out.println` dans un plugin. Utilise le **logger**, qui préfixe
automatiquement le nom du plugin et gère les niveaux :

```java
@Override
public void onEnable() {
    getLogger().info("Plugin démarré.");
    getLogger().warning("Ceci est un avertissement.");
    getLogger().severe("Ceci est une erreur grave.");
}
```

Console :
```
[MonPlugin] Plugin démarré.
[MonPlugin] Ceci est un avertissement.
[MonPlugin] Ceci est une erreur grave.
```

| Niveau | Quand l'utiliser |
|--------|------------------|
| `info` | information normale |
| `warning` | problème non bloquant |
| `severe` | erreur grave |

---

## 3. Accéder au plugin, au serveur et au scheduler

Depuis ta classe principale (qui est un `JavaPlugin`), tu as accès à tout :

```java
getServer();                 // l'objet Server (le serveur entier)
Bukkit.getServer();          // équivalent statique, accessible partout
getServer().getOnlinePlayers();   // les joueurs connectés
getServer().getPluginManager();   // pour enregistrer des listeners
getConfig();                 // la configuration (config.yml)
getDataFolder();             // le dossier du plugin : plugins/MonPlugin/
getLogger();                 // le logger
```

La classe utilitaire **`Bukkit`** donne un accès **statique** au serveur depuis
n'importe quelle classe :

```java
import org.bukkit.Bukkit;

Bukkit.broadcastMessage("Message à tous les joueurs");
Bukkit.getPlayer("Pseudo");          // un joueur par son nom
Bukkit.getOnlinePlayers();           // tous les connectés
```

---

## 4. Garder une référence à son plugin (singleton)

Beaucoup de classes (commandes, listeners…) auront besoin d'accéder au plugin. Le pattern
courant : exposer une **instance**.

```java
package com.exemple.monplugin;

import org.bukkit.plugin.java.JavaPlugin;

public final class MonPlugin extends JavaPlugin {

    private static MonPlugin instance;   // accès global

    @Override
    public void onEnable() {
        instance = this;
        getLogger().info("Activé !");
    }

    @Override
    public void onDisable() {
        getLogger().info("Désactivé !");
    }

    public static MonPlugin getInstance() {
        return instance;
    }
}
```

Ailleurs :
```java
MonPlugin plugin = MonPlugin.getInstance();
plugin.getLogger().info("Accès au plugin depuis une autre classe");
```

> 💡 Alternative encore plus propre : **passer le plugin en paramètre** des constructeurs
> de tes classes (injection). Les deux approches sont valables ; le singleton est plus
> simple pour démarrer.

---

## 5. Organiser son projet

Au début, tout tient dans une classe. Mais un vrai plugin se **découpe**. Une structure
classique :

```
com.exemple.monplugin
├── MonPlugin.java              (classe principale)
├── commands/
│   ├── HealCommand.java
│   └── SpawnCommand.java
├── listeners/
│   ├── JoinListener.java
│   └── BlockListener.java
├── managers/
│   └── HomeManager.java        (logique métier)
└── utils/
    └── MessageUtils.java       (outils réutilisables)
```

> 🧠 **Principe :** une classe = une responsabilité (rappel du SOLID). Une commande par
> classe, un listener par thème. Ça reste lisible quand le plugin grandit.

---

## 6. Un `onEnable` bien structuré

Voici à quoi ressemblera ton `onEnable` une fois la formation avancée — un plan de ce qui
vient :

```java
@Override
public void onEnable() {
    instance = this;

    // 1. Charger la configuration
    saveDefaultConfig();

    // 2. Enregistrer les commandes (chapitre 04)
    getCommand("heal").setExecutor(new HealCommand());

    // 3. Enregistrer les listeners (chapitre 05)
    getServer().getPluginManager().registerEvents(new JoinListener(), this);

    // 4. Lancer des tâches éventuelles (chapitre 11)
    // ...

    getLogger().info("MonPlugin activé avec succès.");
}
```

Pas de panique si tout n'est pas clair : chaque ligne sera expliquée dans son chapitre.

---

## 📝 Exercices

1. Affiche dans `onEnable` le nombre de joueurs en ligne et le nom du serveur
   (`getServer().getName()`).
2. Mets en place le pattern `getInstance()` et appelle le logger depuis une **autre**
   classe de test.
3. Dans `onDisable`, affiche « Sauvegarde des données… » (on remplira la vraie sauvegarde
   plus tard).

---

## 🧠 Ce qu'il faut retenir

- `onEnable()` = mise en route (enregistrer commandes/listeners, charger config).
- `onDisable()` = rangement (sauvegarder, nettoyer).
- Utilise **`getLogger()`** (`info`/`warning`/`severe`), pas `System.out`.
- **`Bukkit`** donne un accès statique au serveur depuis n'importe où.
- Expose une **instance** (`getInstance()`) et **découpe** ton plugin en packages.

---

[⬅️ Précédent](./02-premier-plugin.md) | [Sommaire](./README.md) | [Suivant : Les commandes ➡️](./04-commandes.md)
