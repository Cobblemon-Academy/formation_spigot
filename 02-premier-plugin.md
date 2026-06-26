# Chapitre 02 — Ton premier plugin (avec Gradle)

[⬅️ Précédent](./01-environnement.md) | [Sommaire](./README.md) | [Suivant ➡️](./03-cycle-de-vie.md)

---

## 🎯 Objectifs

- Créer un projet **Gradle** configuré pour Spigot 1.21.1.
- Écrire la **classe principale** (`JavaPlugin`).
- Rédiger le **`plugin.yml`**.
- **Compiler** le plugin et le **charger** sur le serveur.

---

## 1. Créer le projet dans IntelliJ

1. **New Project**.
2. Choisis **Gradle** comme système de build, **Java**, et le **JDK 21**.
3. Langage : **Groovy** pour le `build.gradle` (le plus courant en tutoriels).
4. Nomme le projet, par ex. `MonPremierPlugin`.
5. Définis un **group** (package de base), par ex. `com.exemple`.

IntelliJ génère une structure :
```
MonPremierPlugin/
├── build.gradle
├── settings.gradle
└── src/
    └── main/
        ├── java/
        └── resources/
```

---

## 2. Configurer `build.gradle`

Remplace le contenu de `build.gradle` par ceci — c'est **la** configuration Spigot 1.21.1 :

```groovy
plugins {
    id 'java'
}

group = 'com.exemple'
version = '1.0'

repositories {
    mavenCentral()
    // Dépôt officiel de l'API Spigot
    maven {
        name = 'spigotmc-repo'
        url = 'https://hub.spigotmc.org/nexus/content/repositories/snapshots/'
    }
    // Nécessaire pour certaines dépendances transitives
    maven {
        name = 'sonatype'
        url = 'https://oss.sonatype.org/content/groups/public/'
    }
}

dependencies {
    // 'compileOnly' : l'API est fournie PAR le serveur à l'exécution,
    // on ne l'inclut donc PAS dans notre .jar.
    compileOnly 'org.spigotmc:spigot-api:1.21.1-R0.1-SNAPSHOT'
}

java {
    // Spigot 1.21.1 tourne sur Java 21
    toolchain.languageVersion = JavaLanguageVersion.of(21)
}

tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
}

// Remplace automatiquement la version dans plugin.yml
processResources {
    def props = [version: version]
    inputs.properties props
    filesMatching('plugin.yml') {
        expand props
    }
}
```

> 🧠 **`compileOnly`** est crucial : le serveur fournit déjà l'API Spigot. Si tu
> l'incluais (`implementation`), ton `.jar` serait énorme et provoquerait des conflits.

Après avoir modifié `build.gradle`, clique sur l'icône **« Reload Gradle »** (l'éléphant
🐘) pour qu'IntelliJ télécharge l'API.

---

## 3. Créer la classe principale

Dans `src/main/java`, crée le package `com.exemple.monplugin` puis la classe
`MonPlugin.java` :

```java
package com.exemple.monplugin;

import org.bukkit.plugin.java.JavaPlugin;

public final class MonPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // Appelé quand le serveur charge le plugin
        getLogger().info("MonPlugin est activé !");
    }

    @Override
    public void onDisable() {
        // Appelé quand le serveur s'arrête / recharge
        getLogger().info("MonPlugin est désactivé !");
    }
}
```

Points importants :
- La classe **hérite de `JavaPlugin`** : c'est ce qui fait d'elle un plugin.
- `onEnable()` et `onDisable()` sont les deux moments clés du cycle de vie.
- `getLogger()` affiche un message dans la **console du serveur**.

---

## 4. Créer le `plugin.yml`

C'est le fichier **obligatoire** qui décrit ton plugin au serveur. Crée-le dans
`src/main/resources/plugin.yml` :

```yaml
name: MonPlugin
version: '${version}'
main: com.exemple.monplugin.MonPlugin
api-version: '1.21'
description: Mon tout premier plugin Spigot
author: TonPseudo
```

| Clé | Rôle |
|-----|------|
| `name` | nom du plugin (visible dans `/plugins`) |
| `version` | version (remplie automatiquement depuis `build.gradle`) |
| `main` | **chemin complet** vers ta classe principale ⚠️ |
| `api-version` | version de l'API ciblée (**`'1.21'`** ici) |
| `description` / `author` | informations facultatives |

> ⚠️ **L'erreur n°1 du débutant :** un `main` qui ne correspond pas exactement au
> package + nom de la classe. Si tu déplaces/renommes ta classe, **mets à jour `main`**.

> 💡 `api-version: '1.21'` indique au serveur que ton plugin est conçu pour 1.21.
> Sans elle, le serveur émet un avertissement de « plugin legacy ».

---

## 5. Compiler le plugin

Dans IntelliJ, ouvre l'onglet **Gradle** (à droite) → `Tasks` → `build` → double-clic sur
**`build`**. Ou en ligne de commande :

```bash
./gradlew build        # Mac/Linux
gradlew.bat build      # Windows
```

Le `.jar` est généré dans **`build/libs/`**, par ex. `MonPremierPlugin-1.0.jar`.

---

## 6. Installer et tester

1. Copie le `.jar` de `build/libs/` vers le dossier **`plugins/`** de ton serveur de test.
2. Démarre (ou redémarre) le serveur.
3. Dans la console, tu dois voir :
   ```
   [MonPlugin] MonPlugin est activé !
   ```
4. En jeu ou en console, tape `/plugins` : ton plugin apparaît **en vert** (activé). ✅

🎉 **Bravo, ton premier plugin tourne !**

---

## 7. Le cycle « modifier → tester »

À chaque modification de code, tu dois :
1. **`build`** (régénérer le `.jar`),
2. **remplacer** le `.jar` dans `plugins/`,
3. **redémarrer** le serveur (ou utiliser `/reload confirm`, mais c'est déconseillé).

> 🟣 **Astuce Paper / Gradle :** le plugin Gradle **`run-paper`**
> (`xyz.jpenilla.run-paper`) télécharge un serveur Paper et le lance avec ton plugin via
> une tâche `runServer`. Plus besoin de copier le `.jar` à la main ! On en reparle au
> chapitre 16.

> ⚠️ **Évite `/reload`** : il recharge tous les plugins et cause souvent des bugs
> mémoire. Préfère un vrai **redémarrage** du serveur.

---

## 📝 Exercices

1. Change le message de `onEnable()` et affiche aussi la version via
   `getDescription().getVersion()`.
2. Ajoute un `author` et une `description` plus complète dans `plugin.yml`, vérifie-les
   avec `/plugins` et `/version MonPlugin`.
3. Provoque volontairement une erreur dans `main:` (mauvais chemin) et observe le message
   d'erreur au démarrage. Puis corrige.

---

## 🧠 Ce qu'il faut retenir

- Un projet **Gradle** avec `spigot-api` en **`compileOnly`**.
- La classe principale **hérite de `JavaPlugin`** et définit `onEnable`/`onDisable`.
- Le **`plugin.yml`** (dans `resources/`) décrit le plugin : `name`, `main`, `api-version: '1.21'`.
- `gradle build` → `.jar` dans **`build/libs/`** → à copier dans **`plugins/`**.
- Le `main:` doit pointer **exactement** vers ta classe principale.

---

[⬅️ Précédent](./01-environnement.md) | [Sommaire](./README.md) | [Suivant : Cycle de vie & structure ➡️](./03-cycle-de-vie.md)
