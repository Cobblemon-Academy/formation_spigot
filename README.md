# 🎮 Formation Spigot 1.21.1 — Créer des plugins Minecraft

Bienvenue dans cette formation complète pour développer des **plugins Minecraft** avec
**Spigot 1.21.1** (et des notes pour **Paper**), en **Java 21** et **Gradle**.

---

## 🎯 Prérequis

- **Connaître les bases de Java** (variables, classes, méthodes, POO, collections,
  exceptions). Si ce n'est pas le cas, fais d'abord la
  [formation Java](../formation-java/README.md) de ce dépôt.
- Avoir un ordinateur capable de faire tourner un serveur Minecraft.
- Une licence Minecraft Java Edition (pour tester en jeu — un client).

> ⚙️ **Versions ciblées :** Spigot **1.21.1**, qui tourne **obligatoirement sur Java 21**.
> Build avec **Gradle**. Les exemples utilisent l'API Spigot/Bukkit ; des encarts
> 🟣 **Paper** signalent les améliorations possibles si tu utilises ce fork.

---

## 📚 Sommaire

### 🟢 Partie 1 — Démarrer

| #  | Chapitre | Contenu |
|----|----------|---------|
| 00 | [Introduction au développement de plugins](./00-introduction.md) | Bukkit/Spigot/Paper, comment ça marche |
| 01 | [Installer l'environnement](./01-environnement.md) | JDK 21, IntelliJ, serveur de test |
| 02 | [Ton premier plugin (Gradle)](./02-premier-plugin.md) | Projet Gradle, `plugin.yml`, build |
| 03 | [Cycle de vie & structure](./03-cycle-de-vie.md) | `onEnable`/`onDisable`, logging, organisation |

### 🟡 Partie 2 — Les fondamentaux de l'API

| #  | Chapitre | Contenu |
|----|----------|---------|
| 04 | [Les commandes](./04-commandes.md) | `CommandExecutor`, arguments, auto-complétion |
| 05 | [Les événements (Listeners)](./05-evenements.md) | `@EventHandler`, priorités, annulation |
| 06 | [L'API Joueur](./06-api-joueur.md) | Messages, téléport, vie, gamemode, effets |
| 07 | [Messages, couleurs & texte](./07-messages-couleurs.md) | `ChatColor`, hex, 🟣 Adventure/MiniMessage |
| 08 | [Les items (ItemStack)](./08-items.md) | `ItemMeta`, lore, enchants, données custom |
| 09 | [Inventaires & interfaces (GUI)](./09-inventaires-gui.md) | Menus cliquables |
| 10 | [La configuration](./10-configuration.md) | `config.yml`, fichiers personnalisés |
| 11 | [Le scheduler (tâches)](./11-scheduler.md) | Tâches différées, répétées, asynchrones |
| 12 | [Mondes, blocs & locations](./12-monde-blocs.md) | `Location`, `Block`, `Vector` |

### 🔴 Partie 3 — Aller plus loin

| #  | Chapitre | Contenu |
|----|----------|---------|
| 13 | [Sauvegarder les données](./13-donnees-persistance.md) | YAML, PersistentDataContainer, SQLite |
| 14 | [Les permissions](./14-permissions.md) | Déclaration, vérification, Vault |
| 15 | [Projet final : plugin complet](./15-projet-final.md) | Système de homes/kits de A à Z |
| 16 | [Bonnes pratiques & distribution](./16-bonnes-pratiques.md) | Debug, perfs, publication |

### 🟣 Partie 4 — Affichage & mini-jeux

| #  | Chapitre | Contenu |
|----|----------|---------|
| 17 | [Scoreboard, BossBar & Hologrammes](./17-scoreboard-bossbar-hologrammes.md) | Tableau latéral sans clignotement, barres, `TextDisplay` |
| 18 | [Créer un mini-jeu : un UHC](./18-minijeu-uhc.md) | Machine à états, scatter, bordure, PvP, victoire |

---

## 🧭 Conseils

1. **Tape le code toi-même** et teste **en jeu** après chaque chapitre.
2. Garde un **serveur de test** ouvert : recharge le plugin et observe.
3. **Lis la console** : la plupart des erreurs y sont expliquées (stack traces).
4. Consulte la **Javadoc Spigot** : [hub.spigotmc.org/javadocs](https://hub.spigotmc.org/javadocs/spigot/).

Prêt ? Direction le **[Chapitre 00 — Introduction](./00-introduction.md)**.

Bon développement ! 🚀
