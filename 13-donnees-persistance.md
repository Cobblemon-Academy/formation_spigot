# Chapitre 13 — Sauvegarder les données

[⬅️ Précédent](./12-monde-blocs.md) | [Sommaire](./README.md) | [Suivant ➡️](./14-permissions.md)

---

## 🎯 Objectifs

- Choisir la bonne méthode de stockage selon le besoin.
- Sauvegarder des données par joueur en **YAML**.
- Utiliser le **PersistentDataContainer** sur les joueurs.
- Découvrir le stockage en **base de données SQLite**.

---

## 1. Quelle méthode choisir ?

| Méthode | Pour quoi | Volume |
|---------|-----------|--------|
| **config.yml** | réglages globaux du plugin | petit |
| **YAML par joueur** | données joueur simples | petit/moyen |
| **PersistentDataContainer** | données attachées à un joueur/entité/item | petit |
| **Base de données (SQLite/MySQL)** | beaucoup de données, requêtes, multi-serveurs | grand |

> 🧠 Règle simple : peu de données → **YAML/PDC** ; beaucoup de joueurs et de requêtes →
> **base de données**.

---

## 2. YAML par joueur (un fichier par UUID)

On crée un fichier `playerdata/<uuid>.yml` pour chaque joueur. On identifie par
**UUID** (jamais par nom).

```java
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.configuration.file.YamlConfiguration;
import java.io.File;
import java.io.IOException;
import java.util.UUID;

public class PlayerDataManager {
    private final JavaPlugin plugin;
    private final File dossier;

    public PlayerDataManager(JavaPlugin plugin) {
        this.plugin = plugin;
        this.dossier = new File(plugin.getDataFolder(), "playerdata");
        if (!dossier.exists()) {
            dossier.mkdirs();
        }
    }

    private File fichier(UUID uuid) {
        return new File(dossier, uuid + ".yml");
    }

    public FileConfiguration charger(UUID uuid) {
        return YamlConfiguration.loadConfiguration(fichier(uuid));
    }

    public void sauvegarder(UUID uuid, FileConfiguration config) {
        try {
            config.save(fichier(uuid));
        } catch (IOException e) {
            plugin.getLogger().severe("Erreur sauvegarde " + uuid + " : " + e.getMessage());
        }
    }
}
```

Usage :
```java
PlayerDataManager data = new PlayerDataManager(plugin);

// À la connexion : lire les pièces
FileConfiguration conf = data.charger(player.getUniqueId());
int pieces = conf.getInt("pieces", 0);

// Donner 50 pièces et sauvegarder
conf.set("pieces", pieces + 50);
data.sauvegarder(player.getUniqueId(), conf);
```

> 💡 Modèle courant : **charger** à la connexion (`PlayerJoinEvent`), garder en mémoire,
> **sauvegarder** à la déconnexion (`PlayerQuitEvent`) et dans `onDisable`.

---

## 3. Le PersistentDataContainer sur un joueur

Le PDC (vu pour les items au chapitre 08) marche aussi sur les **joueurs** : pratique pour
de petites données qui suivent le joueur, stockées par le serveur lui-même.

```java
import org.bukkit.NamespacedKey;
import org.bukkit.persistence.PersistentDataType;

NamespacedKey cle = new NamespacedKey(plugin, "pieces");

// Écrire
player.getPersistentDataContainer().set(cle, PersistentDataType.INTEGER, 100);

// Lire (avec défaut)
int pieces = player.getPersistentDataContainer()
        .getOrDefault(cle, PersistentDataType.INTEGER, 0);
```

| Avantage | Inconvénient |
|----------|--------------|
| Sauvegardé automatiquement par le serveur | données liées à **ce** serveur (pas multi-serveurs) |
| Simple, pas de fichiers à gérer | moins adapté aux gros volumes / classements |

> 🧠 Le PDC du joueur est **persisté avec le joueur** : tu n'as pas à gérer
> charger/sauvegarder. Idéal pour quelques compteurs simples.

---

## 4. Base de données SQLite

Pour de **vraies** données (classements, historiques, beaucoup de joueurs), une base de
données s'impose. **SQLite** est parfait pour débuter : un simple fichier, aucun serveur
à installer.

### Ajouter le driver (Gradle)

```groovy
dependencies {
    compileOnly 'org.spigotmc:spigot-api:1.21.1-R0.1-SNAPSHOT'
    implementation 'org.xerial:sqlite-jdbc:3.46.0.0'   // inclus dans le .jar
}
```

> ⚠️ Le driver doit être **inclus** dans ton `.jar` (`implementation`, pas
> `compileOnly`) car le serveur ne le fournit pas. Pour l'embarquer, utilise le plugin
> **Shadow** (`com.gradleup.shadow`) qui produit un *fat jar* — voir chapitre 16.

### Se connecter et créer la table

```java
import java.sql.*;

public class Database {
    private Connection connexion;

    public void connecter(JavaPlugin plugin) throws SQLException {
        File f = new File(plugin.getDataFolder(), "data.db");
        connexion = DriverManager.getConnection("jdbc:sqlite:" + f.getAbsolutePath());

        try (Statement st = connexion.createStatement()) {
            st.execute("""
                CREATE TABLE IF NOT EXISTS joueurs (
                    uuid TEXT PRIMARY KEY,
                    pseudo TEXT,
                    pieces INTEGER DEFAULT 0
                )
                """);
        }
    }

    public Connection get() { return connexion; }

    public void fermer() throws SQLException {
        if (connexion != null) connexion.close();
    }
}
```

### Lire et écrire (toujours `PreparedStatement` !)

```java
// Sauvegarder / mettre à jour (UPSERT)
public void setPieces(UUID uuid, String pseudo, int pieces) throws SQLException {
    String sql = """
        INSERT INTO joueurs(uuid, pseudo, pieces) VALUES(?, ?, ?)
        ON CONFLICT(uuid) DO UPDATE SET pieces = ?, pseudo = ?
        """;
    try (PreparedStatement ps = connexion.prepareStatement(sql)) {
        ps.setString(1, uuid.toString());
        ps.setString(2, pseudo);
        ps.setInt(3, pieces);
        ps.setInt(4, pieces);
        ps.setString(5, pseudo);
        ps.executeUpdate();
    }
}

// Lire
public int getPieces(UUID uuid) throws SQLException {
    String sql = "SELECT pieces FROM joueurs WHERE uuid = ?";
    try (PreparedStatement ps = connexion.prepareStatement(sql)) {
        ps.setString(1, uuid.toString());
        try (ResultSet rs = ps.executeQuery()) {
            return rs.next() ? rs.getInt("pieces") : 0;
        }
    }
}
```

> ⚠️ **Toujours en asynchrone !** Les requêtes base de données sont lentes : exécute-les
> via `runTaskAsynchronously` (chapitre 11) pour ne pas geler le serveur, puis reviens sur
> le thread principal pour agir sur le joueur.

> 🧠 Tu reconnais le **JDBC** de la formation Java (chapitre 26) : `PreparedStatement`,
> `ResultSet`, anti-injection SQL. Le même savoir s'applique ! Pour passer à **MySQL**
> (multi-serveurs), seuls l'URL et le driver changent.

---

## 5. Modèle recommandé : un cache en mémoire

Pour la performance, on garde les données en **mémoire** pendant que le joueur est
connecté, et on synchronise avec le stockage aux bons moments.

```java
// Map UUID → données, en mémoire
private final Map<UUID, PlayerData> cache = new HashMap<>();

// Connexion : charger (async) puis mettre en cache
// Déconnexion : sauvegarder puis retirer du cache
// onDisable : tout sauvegarder
```

> 🧠 Ce pattern (cache + chargement à la connexion + sauvegarde à la déconnexion) est le
> standard de la quasi-totalité des plugins de données.

---

## 📝 Exercices

1. Crée un `PlayerDataManager` YAML qui stocke le **nombre de connexions** d'un joueur,
   incrémenté à chaque `PlayerJoinEvent`.
2. Utilise le **PDC du joueur** pour un compteur de blocs cassés, affiché via `/stats`.
3. Mets en place SQLite avec une table `joueurs(uuid, pseudo, kills)` et une commande
   `/kills` qui affiche le score (en async !).
4. Implémente le pattern cache : charge à la connexion, sauvegarde à la déconnexion.

---

## 🧠 Ce qu'il faut retenir

- Choisis selon le volume : **config/YAML/PDC** (petit) vs **base de données** (grand).
- Identifie **toujours** par **UUID**, pas par pseudo.
- Le **PDC du joueur** est persisté automatiquement (idéal pour de petits compteurs).
- **SQLite** = fichier unique, réutilise le **JDBC** (PreparedStatement) ; exécute en **async**.
- Pattern standard : **cache mémoire** + charger à la connexion + sauvegarder à la déconnexion.

---

[⬅️ Précédent](./12-monde-blocs.md) | [Sommaire](./README.md) | [Suivant : Les permissions ➡️](./14-permissions.md)
