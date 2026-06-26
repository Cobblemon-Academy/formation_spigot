# Chapitre 10 — La configuration

[⬅️ Précédent](./09-inventaires-gui.md) | [Sommaire](./README.md) | [Suivant ➡️](./11-scheduler.md)

---

## 🎯 Objectifs

- Utiliser le `config.yml` par défaut.
- Lire et écrire des valeurs de configuration.
- Créer des **fichiers de configuration personnalisés**.
- Stocker des structures (listes, sections, locations).

---

## 1. Le `config.yml` par défaut

Chaque plugin dispose d'un `config.yml`. Crée le fichier modèle dans
`src/main/resources/config.yml` :

```yaml
# Configuration de MonPlugin
message-bienvenue: "&aBienvenue sur le serveur !"
recompense-connexion: 100
pvp-active: true

spawn:
  x: 0.5
  y: 100
  z: 0.5

messages:
  - "&7Astuce : tape /help"
  - "&7Astuce : visite la boutique"
```

Dans `onEnable`, charge-le avec **`saveDefaultConfig()`** : il copie ton modèle dans
`plugins/MonPlugin/config.yml` **s'il n'existe pas encore**.

```java
@Override
public void onEnable() {
    saveDefaultConfig();   // crée le config.yml au premier lancement
}
```

> 🧠 `saveDefaultConfig()` ne **réécrit pas** un fichier existant : les réglages du joueur
> sont préservés à chaque mise à jour du plugin.

---

## 2. Lire des valeurs

```java
import org.bukkit.configuration.file.FileConfiguration;

FileConfiguration config = getConfig();

String message = config.getString("message-bienvenue");
int recompense = config.getInt("recompense-connexion");
boolean pvp = config.getBoolean("pvp-active");
double x = config.getDouble("spawn.x");        // section : point
List<String> astuces = config.getStringList("messages");
```

| Méthode | Type |
|---------|------|
| `getString(chemin)` | texte |
| `getInt(chemin)` | entier |
| `getDouble(chemin)` | décimal |
| `getBoolean(chemin)` | booléen |
| `getStringList(chemin)` | liste de textes |

> 💡 Les **sections** se naviguent avec des points : `spawn.x` accède à `x` sous `spawn`.

### Valeurs par défaut

```java
// Renvoie 100 si la clé est absente
int recompense = config.getInt("recompense-connexion", 100);
```

---

## 3. Écrire et sauvegarder

```java
FileConfiguration config = getConfig();

config.set("recompense-connexion", 200);
config.set("derniere-maj", System.currentTimeMillis());

saveConfig();   // ⚠️ indispensable pour écrire sur le disque
```

> ⚠️ `config.set(...)` modifie seulement la version **en mémoire**. Sans
> **`saveConfig()`**, rien n'est écrit dans le fichier.

### Recharger la config (commande `/reload` perso)

```java
reloadConfig();   // relit le fichier depuis le disque
```

---

## 4. Stocker une `Location`

Une `Location` ne se sauvegarde pas directement : on stocke ses composantes.

```java
// Sauvegarder
Location loc = player.getLocation();
config.set("spawn.monde", loc.getWorld().getName());
config.set("spawn.x", loc.getX());
config.set("spawn.y", loc.getY());
config.set("spawn.z", loc.getZ());
config.set("spawn.yaw", loc.getYaw());     // orientation horizontale
config.set("spawn.pitch", loc.getPitch()); // orientation verticale
saveConfig();

// Recharger
World monde = Bukkit.getWorld(config.getString("spawn.monde"));
Location spawn = new Location(
        monde,
        config.getDouble("spawn.x"),
        config.getDouble("spawn.y"),
        config.getDouble("spawn.z"),
        (float) config.getDouble("spawn.yaw"),
        (float) config.getDouble("spawn.pitch"));
```

> 🟣 Bukkit sait aussi (dé)sérialiser une `Location` entière : `config.set("spawn", loc)`
> puis `config.getLocation("spawn")`. Pratique, mais comprendre la méthode manuelle aide.

---

## 5. Les fichiers de configuration personnalisés

Pour séparer les données (ex. un fichier `kits.yml`, un `messages.yml`), on crée des
configs custom.

```java
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.configuration.file.YamlConfiguration;
import java.io.File;
import java.io.IOException;

public class FichierKits {
    private final File fichier;
    private final FileConfiguration config;

    public FichierKits(JavaPlugin plugin) {
        this.fichier = new File(plugin.getDataFolder(), "kits.yml");

        // Copier le modèle depuis resources/ si présent et absent sur le disque
        if (!fichier.exists()) {
            plugin.saveResource("kits.yml", false);
            // ... ou créer un fichier vide :
            // fichier.getParentFile().mkdirs(); fichier.createNewFile();
        }
        this.config = YamlConfiguration.loadConfiguration(fichier);
    }

    public FileConfiguration getConfig() {
        return config;
    }

    public void sauvegarder() {
        try {
            config.save(fichier);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Usage :
```java
FichierKits kits = new FichierKits(this);
kits.getConfig().set("kits.guerrier.items", List.of("DIAMOND_SWORD", "SHIELD"));
kits.sauvegarder();
```

> 🧠 `getDataFolder()` = `plugins/MonPlugin/`. Tous tes fichiers de données y vivent.

---

## 6. Bonnes pratiques de config

✅ **À faire :**
- Toujours fournir un `config.yml` modèle dans `resources/`.
- Documenter les clés avec des **commentaires** (`#`).
- Prévoir des **valeurs par défaut** dans le code (`getInt(cle, defaut)`).
- Une commande `/monplugin reload` qui appelle `reloadConfig()`.

❌ **À éviter :**
- Lire la config à chaque event (lis une fois, garde en variable).
- Oublier `saveConfig()` après `set(...)`.
- Stocker des données joueur volumineuses en YAML (préfère une base — chapitre 13).

---

## 📝 Exercices

1. Ajoute une clé `message-bienvenue` à `config.yml` et utilise-la dans `PlayerJoinEvent`
   (avec conversion des couleurs).
2. Crée `/setspawn` qui sauvegarde la position du joueur dans la config, et `/spawn` qui
   l'y téléporte.
3. Crée une commande `/mp reload` qui recharge la config et confirme au joueur.
4. Mets une liste d'astuces en config et affiche-en une au hasard à la connexion.

---

## 🧠 Ce qu'il faut retenir

- `saveDefaultConfig()` copie le modèle ; `getConfig()` y accède ; `reloadConfig()` recharge.
- Lecture : `getString/getInt/getBoolean/getStringList` ; sections via `a.b.c`.
- Écriture : `config.set(...)` **puis** `saveConfig()` (sinon rien n'est écrit).
- Une `Location` se stocke par composantes (monde, x, y, z, yaw, pitch).
- Pour des fichiers séparés : `YamlConfiguration.loadConfiguration(fichier)` + `config.save(fichier)`.

---

[⬅️ Précédent](./09-inventaires-gui.md) | [Sommaire](./README.md) | [Suivant : Le scheduler ➡️](./11-scheduler.md)
