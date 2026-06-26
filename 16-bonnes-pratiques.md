# Chapitre 16 — Bonnes pratiques, débogage & distribution

[⬅️ Précédent](./15-projet-final.md) | [🏠 Sommaire](./README.md)

---

## 🎯 Objectifs

- Déboguer efficacement un plugin.
- Optimiser les performances.
- Améliorer son workflow de développement (run-paper, dépendances).
- Distribuer son plugin.

---

## 1. Lire les erreurs (stack traces)

Quand ton plugin plante, la **console** affiche une *stack trace*. C'est ton meilleur ami :

```
[ERROR] Could not pass event PlayerJoinEvent to MonPlugin v1.0
java.lang.NullPointerException: Cannot invoke "...getName()" because "cible" is null
    at com.exemple.monplugin.listeners.JoinListener.onJoin(JoinListener.java:23)
    ...
```

Comment la lire :
- **Type d'erreur** : `NullPointerException` (un objet `null` utilisé).
- **Message** : `because "cible" is null` → la variable `cible` vaut `null`.
- **Localisation** : `JoinListener.java:23` → fichier et **ligne** exacte.

> 🧠 **Réflexe :** repère la **première ligne de TON code** dans la trace (ton package).
> C'est presque toujours là qu'est le problème.

---

## 2. Les erreurs les plus fréquentes

| Symptôme | Cause probable |
|----------|----------------|
| Commande « inconnue » | non déclarée dans `plugin.yml` |
| Commande ne fait rien | `setExecutor` oublié dans `onEnable` |
| Listener inactif | `registerEvents` oublié |
| `NullPointerException` au démarrage | `main:` incorrect dans `plugin.yml` |
| Item non modifié | `setItemMeta` oublié après modif de la meta |
| GUI : items volables | `setCancelled(true)` oublié sur le clic |
| Plugin « legacy » | `api-version: '1.21'` manquant |
| Serveur qui lague | opérations lourdes sur le thread principal |

---

## 3. Déboguer avec le logger et le debugger

### Logs temporaires
```java
getLogger().info("DEBUG : valeur de pieces = " + pieces);
```

### Le vrai débogueur (IntelliJ + Paper) 🟣
Tu peux lancer le serveur en **mode debug** et poser des **points d'arrêt** (breakpoints)
pour inspecter les variables à l'exécution. C'est bien plus puissant que les logs. Avec le
plugin Gradle `run-paper` (section 5), IntelliJ peut s'attacher directement.

---

## 4. Performances : les règles d'or

✅ **À faire :**
- Garde les opérations du thread principal **courtes** (< quelques ms).
- Mets l'**I/O** (base de données, fichiers, réseau) en **async** (chapitre 11).
- **Mets en cache** : ne relis pas la config / la base à chaque event.
- Limite les boucles lourdes sur les blocs ; étale-les sur plusieurs ticks.

❌ **À éviter :**
- `Thread.sleep()` sur le thread principal → **gèle tout le serveur**.
- Lire un fichier dans un event fréquent (`PlayerMoveEvent` se déclenche en continu !).
- `/reload` pour tester (fuites mémoire) → redémarre.
- Stocker des `Player` à long terme (utilise l'**UUID**, le `Player` devient invalide à la déconnexion).

> ⚠️ **`PlayerMoveEvent`** est piégeux : il se déclenche des dizaines de fois par seconde
> par joueur. N'y mets **que** du code ultra-léger, et filtre tôt (ex. ignore si le joueur
> n'a pas changé de bloc).

---

## 5. Améliorer le workflow avec Gradle 🟣

### Tester automatiquement avec `run-paper`

Le plugin **run-paper** télécharge un serveur Paper et le lance avec ton plugin via une
simple tâche `runServer` — fini le copier-coller manuel.

```groovy
plugins {
    id 'java'
    id 'xyz.jpenilla.run-paper' version '2.3.1'
}

tasks {
    runServer {
        minecraftVersion('1.21.1')
    }
}
```

Puis : `gradle runServer` → un serveur de test démarre avec ton plugin déjà chargé. 🎉

### Embarquer des dépendances avec Shadow

Si ton plugin utilise une bibliothèque (SQLite, etc.), elle doit être **incluse** dans le
`.jar`. Le plugin **Shadow** produit un *fat jar* :

```groovy
plugins {
    id 'java'
    id 'com.gradleup.shadow' version '8.3.0'
}

dependencies {
    implementation 'org.xerial:sqlite-jdbc:3.46.0.0'   // sera embarqué
}
```

Build avec `gradle shadowJar`. Pense à **relocaliser** les libs pour éviter les conflits
avec d'autres plugins (option `relocate` de Shadow).

---

## 6. Structurer un plugin propre

- **Une classe = une responsabilité** (commande, listener, manager, GUI séparés).
- Injecte le plugin via les **constructeurs** plutôt qu'un singleton global partout.
- Centralise les **messages** (chapitre 07) et les **constantes**.
- Sépare la **logique métier** (managers) de l'**API Bukkit** (commandes/listeners).
- Commente le **pourquoi**, pas le **quoi**.

> 🧠 Rappel des principes **SOLID** (formation Java, chapitre 29) : ils s'appliquent
> pleinement aux plugins. Un plugin bien découpé est facile à faire évoluer.

---

## 7. Versionnement et compatibilité

- Indique toujours `api-version: '1.21'` pour 1.21.x.
- Teste sur la version **exacte** ciblée (1.21.1).
- Évite le **NMS** (code interne du serveur) : il **casse à chaque version**. Reste sur
  l'API Bukkit/Spigot/Paper, stable entre versions.
- Versionne ton code avec **Git** (commits réguliers, branches).

---

## 8. Distribuer son plugin

Une fois ton plugin prêt :

1. **Build final** : `gradle build` (ou `shadowJar`) → le `.jar` dans `build/libs/`.
2. **Documentation** : un README (commandes, permissions, config).
3. **Publication** :
   - [SpigotMC](https://www.spigotmc.org/resources/) — la plateforme historique.
   - [Modrinth](https://modrinth.com) — moderne, open-source.
   - [Hangar](https://hangar.papermc.io) — la plateforme de PaperMC.
   - [GitHub Releases](https://github.com) — pour l'open-source.

> ⚖️ Respecte les **licences** des bibliothèques que tu embarques et précise la tienne.

---

## 9. 🗺️ Pour aller plus loin

Sujets à explorer ensuite :
- **Brigadier** (commandes modernes typées, Paper).
- **Adventure / MiniMessage** à fond (texte, livres, bossbars, scoreboards).
- **PacketEvents / ProtocolLib** : manipuler les paquets réseau (cosmétiques, hologrammes).
- **Bases de données async avec un pool** (HikariCP) pour les gros serveurs.
- **API d'autres plugins** : PlaceholderAPI, WorldGuard, Citizens…
- **Tests** : tester sa logique métier avec JUnit (formation Java, chapitre 27).
- **Mini-jeux** : machines à états, gestion d'arènes, file d'attente.

---

## 10. ✅ Récapitulatif de la formation

Tu sais maintenant :
- ✅ Installer un environnement Spigot 1.21.1 (Java 21, Gradle).
- ✅ Créer, compiler et charger un plugin.
- ✅ Ajouter **commandes**, **événements**, **permissions**.
- ✅ Manipuler **joueurs**, **items**, **inventaires (GUI)**, **mondes/blocs**.
- ✅ Gérer **messages/couleurs**, le **scheduler**, la **configuration**.
- ✅ **Sauvegarder** des données (YAML, PDC, SQLite).
- ✅ Réaliser un **plugin complet** (système de homes).
- ✅ Déboguer, optimiser et **distribuer** ton travail.

---

## 🧠 Ce qu'il faut retenir

- La **stack trace** indique type, message et **ligne** : apprends à la lire.
- Garde le **thread principal léger** ; I/O en **async** ; **cache** les données.
- **run-paper** et **Shadow** améliorent énormément le workflow Gradle.
- Découpe ton plugin (SOLID) ; évite le **NMS** ; versionne avec **Git**.
- Distribue sur **SpigotMC / Modrinth / Hangar** avec une bonne doc.

---

[⬅️ Précédent](./15-projet-final.md) | [🏠 Retour au sommaire](./README.md)

🎉 **Bravo, tu as terminé la formation Spigot 1.21.1 !** Lance-toi maintenant sur tes
propres plugins — c'est en créant qu'on progresse. Bon code ! 🚀
