# Chapitre 01 — Installer l'environnement

[⬅️ Précédent](./00-introduction.md) | [Sommaire](./README.md) | [Suivant ➡️](./02-premier-plugin.md)

---

## 🎯 Objectifs

- Installer **Java 21** (obligatoire pour 1.21.1).
- Installer **IntelliJ IDEA** (l'IDE recommandé).
- Mettre en place un **serveur de test** 1.21.1.
- Accepter l'EULA et lancer le serveur.

---

## 1. Installer le JDK 21

Spigot 1.21.1 **exige Java 21**. Si tu as suivi la formation Java, c'est peut-être déjà
fait.

- Télécharge **Temurin 21 (LTS)** sur [adoptium.net](https://adoptium.net), ou via :
  - Windows : `winget install EclipseAdoptium.Temurin.21.JDK`
  - macOS : `brew install openjdk@21`
  - Linux : `sudo apt install openjdk-21-jdk`

Vérifie :

```bash
java -version
```

Tu dois voir `version "21..."`. ✅

> ⚠️ Avec une version inférieure à 21, le serveur 1.21.1 **refusera de démarrer**.

---

## 2. Installer IntelliJ IDEA

**IntelliJ IDEA Community** (gratuit) est l'IDE de référence pour Spigot : il gère Gradle,
l'auto-complétion de l'API, le débogage…

1. Télécharge-le sur [jetbrains.com/idea](https://www.jetbrains.com/idea/) (version
   **Community**, gratuite).
2. Installe-le et lance-le.

> 💡 VS Code fonctionne aussi, mais IntelliJ offre la meilleure expérience pour Java +
> Gradle. On l'utilise dans cette formation.

---

## 3. Mettre en place un serveur de test

Pour tester tes plugins, il te faut un **serveur** 1.21.1 local. Deux options :

### Option A — Paper (recommandé, le plus simple) 🟣

Paper fournit un `.jar` **directement téléchargeable** et est compatible avec les plugins
Spigot.

1. Va sur [papermc.io/downloads](https://papermc.io/downloads/paper).
2. Télécharge la dernière build de **Paper 1.21.1**.
3. Renomme le fichier en `server.jar` (plus simple).

### Option B — Spigot (via BuildTools)

Spigot **ne distribue pas** de `.jar` tout fait : tu dois le **compiler** toi-même avec
**BuildTools** (raisons légales).

1. Télécharge `BuildTools.jar` sur
   [hub.spigotmc.org/jenkins/job/BuildTools](https://hub.spigotmc.org/jenkins/job/BuildTools/).
2. Place-le dans un dossier vide et lance :
   ```bash
   java -jar BuildTools.jar --rev 1.21.1
   ```
3. Après quelques minutes, tu obtiens `spigot-1.21.1.jar`.

> 🧠 Pour **développer et tester**, Paper est plus pratique (téléchargement direct, plus
> rapide, plus d'outils). Comme un plugin Spigot tourne sur Paper, c'est un excellent
> choix de serveur de test.

---

## 4. Lancer le serveur la première fois

1. Crée un dossier `serveur-test/` et mets-y ton `server.jar`.
2. Crée un fichier `start.bat` (Windows) ou `start.sh` (Mac/Linux) à côté :

**Windows — `start.bat` :**
```bat
@echo off
java -Xms1G -Xmx2G -jar server.jar nogui
pause
```

**Mac/Linux — `start.sh` :**
```bash
#!/bin/bash
java -Xms1G -Xmx2G -jar server.jar nogui
```

3. Lance le script. Au premier démarrage, le serveur **s'arrête** en disant qu'il faut
   accepter l'EULA.

---

## 5. Accepter l'EULA

Un fichier `eula.txt` est apparu. Ouvre-le et change :

```properties
eula=false
```
en :
```properties
eula=true
```

> ⚖️ Cela signifie que tu acceptes le *Contrat de Licence Utilisateur Final* de Minecraft.

Relance le script : le serveur démarre et génère un monde. 🎉

---

## 6. Se connecter et configurer

Dans ton **client Minecraft (Java Edition) en version 1.21.1** :
- Multijoueur → Ajouter un serveur → adresse : `localhost` → Se connecter.

Quelques réglages utiles dans `server.properties` (à la racine du serveur) :

```properties
online-mode=true       # mettre false UNIQUEMENT pour tests sans authentification
gamemode=creative      # pratique pour tester
spawn-protection=0      # pour pouvoir construire près du spawn
```

Pour te donner les droits d'opérateur (admin), tape dans la **console du serveur** :

```
op TonPseudo
```

> 🧠 Être **OP** te donne accès à toutes les commandes — indispensable pour tester tes
> plugins.

---

## 7. Le dossier `plugins/`

Après le premier démarrage, un dossier **`plugins/`** est créé dans le serveur. C'est là
que tu déposeras le `.jar` de ton plugin (chapitre suivant).

Structure typique de ton serveur de test :
```
serveur-test/
├── server.jar
├── start.bat
├── eula.txt
├── server.properties
├── world/            (le monde généré)
└── plugins/          ← tes plugins ici
```

---

## ✅ Checklist avant de continuer

- [ ] `java -version` affiche 21.
- [ ] IntelliJ IDEA est installé.
- [ ] Le serveur démarre (EULA accepté).
- [ ] Tu peux te connecter en `localhost`.
- [ ] Tu es **OP** sur ton serveur.
- [ ] Le dossier `plugins/` existe.

---

## 🧠 Ce qu'il faut retenir

- 1.21.1 nécessite **Java 21** et **IntelliJ IDEA** est l'IDE conseillé.
- **Paper** = `.jar` direct (recommandé pour tester) ; **Spigot** = à compiler via **BuildTools**.
- Premier lancement → accepter **`eula.txt`** (`eula=true`).
- Deviens **OP** (`op TonPseudo`) et dépose tes plugins dans **`plugins/`**.

---

[⬅️ Précédent](./00-introduction.md) | [Sommaire](./README.md) | [Suivant : Ton premier plugin ➡️](./02-premier-plugin.md)
