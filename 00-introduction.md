# Chapitre 00 — Introduction au développement de plugins

[🏠 Sommaire](./README.md) | [Chapitre suivant ➡️](./01-environnement.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est un **plugin** Minecraft et comment il s'exécute.
- Distinguer **Bukkit**, **Spigot** et **Paper**.
- Comprendre la différence entre un **plugin** et un **mod**.
- Avoir une vue d'ensemble de ce qu'on va construire.

---

## 1. Plugin vs Mod : quelle différence ?

Il existe deux grandes façons de modifier Minecraft Java :

| | **Mods** (Forge, Fabric) | **Plugins** (Spigot, Paper) |
|---|--------------------------|------------------------------|
| Tournent sur | côté **serveur ET client** | côté **serveur uniquement** |
| Le joueur doit installer | oui (mod côté client) | **non** (client vanilla normal) |
| Peuvent | ajouter blocs, entités, dimensions… | modifier le **comportement** du serveur |
| Idéal pour | nouveau contenu profond | serveurs multijoueurs (mini-jeux, survie…) |

> 🧠 **L'avantage clé d'un plugin :** les joueurs se connectent avec un **client
> Minecraft normal**, sans rien installer. C'est pour ça que la quasi-totalité des
> serveurs multijoueurs (Hypixel, etc.) utilisent des plugins.

Dans cette formation, on fait des **plugins**.

---

## 2. Bukkit, Spigot, Paper : qui est qui ?

L'écosystème repose sur une pile de logiciels :

```
        Paper        ← fork de Spigot : + de perfs, + d'API (Adventure…)
          │ étend
        Spigot       ← fork de Bukkit : ajoute des fonctionnalités, optimise
          │ implémente
        Bukkit (API) ← LA bibliothèque/API que ton plugin utilise
          │ s'appuie sur
   Serveur Minecraft (le jeu)
```

- **Bukkit** : c'est l'**API** (l'ensemble des classes Java) que ton plugin appelle —
  `Player`, `World`, `ItemStack`, les événements… Quand tu codes, tu codes « contre Bukkit ».
- **Spigot** : une **implémentation** de serveur basée sur Bukkit, plus optimisée, avec
  quelques ajouts. C'est notre cible.
- **Paper** : un fork de Spigot encore **plus performant** et avec une **API enrichie**
  (notamment **Adventure** pour les messages modernes). Compatible avec les plugins
  Spigot.

> 🟣 **Bonne nouvelle :** un plugin écrit pour **Spigot fonctionne sur Paper**. On code
> donc pour Spigot, et nos encarts 🟣 te montrent ce que Paper apporte en plus.

---

## 3. Comment un plugin s'exécute-t-il ?

```
1. Tu écris du code Java qui utilise l'API Bukkit/Spigot.
2. Tu le compiles en un fichier .jar (avec Gradle).
3. Tu places ce .jar dans le dossier  plugins/  du serveur.
4. Au démarrage, le serveur charge ton plugin et appelle onEnable().
5. Ton plugin "écoute" des événements et répond à des commandes.
```

Ton plugin **réagit** à ce qui se passe sur le serveur :
- un joueur se connecte → tu peux lui envoyer un message de bienvenue ;
- un joueur casse un bloc → tu peux l'annuler ou donner une récompense ;
- un joueur tape `/heal` → tu peux le soigner.

> 🧠 Un plugin est essentiellement **« quand X se produit, fais Y »**. C'est une
> programmation **événementielle**, qu'on détaillera au chapitre 05.

---

## 4. Ce que tu sauras faire à la fin

- Créer, compiler et charger un plugin sur un serveur 1.21.1.
- Ajouter des **commandes** personnalisées (`/spawn`, `/kit`…).
- Réagir aux **événements** du jeu (connexion, clics, dégâts…).
- Manipuler les **joueurs**, **items**, **inventaires**, **blocs**.
- Créer des **menus (GUI)** cliquables.
- **Sauvegarder** des données (config, base de données).
- Gérer les **permissions**.
- Réaliser un **plugin complet** de bout en bout.

---

## 5. Le vocabulaire à connaître

| Terme | Signification |
|-------|---------------|
| **API** | L'ensemble des classes Bukkit/Spigot que tu utilises. |
| **Plugin** | Ton `.jar` chargé par le serveur. |
| **Event (événement)** | Quelque chose qui se passe dans le jeu (clic, connexion…). |
| **Listener** | Une classe qui « écoute » et réagit aux événements. |
| **Command** | Une commande tapée par un joueur (`/...`). |
| **`plugin.yml`** | Le fichier qui décrit ton plugin au serveur. |
| **Main class** | La classe principale qui hérite de `JavaPlugin`. |
| **NMS** | *Net Minecraft Server* : le code interne du jeu (avancé, à éviter au début). |

---

## 🧠 Ce qu'il faut retenir

- Un **plugin** modifie le serveur ; le joueur garde un **client vanilla** (rien à installer).
- **Bukkit** = l'API ; **Spigot** = le serveur qu'on cible ; **Paper** = un fork amélioré compatible.
- Un plugin est compilé en **`.jar`**, placé dans `plugins/`, chargé via **`onEnable()`**.
- La logique est **événementielle** : « quand X arrive, fais Y ».
- Spigot 1.21.1 nécessite **Java 21**.

---

[🏠 Sommaire](./README.md) | [Chapitre suivant : Installer l'environnement ➡️](./01-environnement.md)
