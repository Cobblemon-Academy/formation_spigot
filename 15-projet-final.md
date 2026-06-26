# Chapitre 15 — Projet final : un plugin de Homes complet

[⬅️ Précédent](./14-permissions.md) | [Sommaire](./README.md) | [Suivant ➡️](./16-bonnes-pratiques.md)

---

## 🎯 Objectif

Construire un **plugin complet et fonctionnel** : un système de **homes** (points de
téléportation personnels), qui réunit **tout** ce que tu as appris.

Fonctionnalités :
- `/sethome <nom>` — définir un home à sa position.
- `/home <nom>` — se téléporter à un home (avec délai et effet).
- `/homes` — ouvrir un **menu GUI** listant ses homes.
- `/delhome <nom>` — supprimer un home.
- Limite de homes selon la **permission**.
- **Sauvegarde** en YAML par joueur.

> 💡 Essaie de le coder **toi-même** chapitre par chapitre avant de regarder la solution.

---

## 1. Structure du projet

```
com.exemple.homes
├── HomesPlugin.java          (classe principale)
├── managers/
│   └── HomeManager.java      (logique + sauvegarde)
├── commands/
│   ├── SetHomeCommand.java
│   ├── HomeCommand.java
│   ├── DelHomeCommand.java
│   └── HomesCommand.java
└── gui/
    └── HomesMenu.java
```

---

## 2. La classe principale

```java
package com.exemple.homes;

import org.bukkit.plugin.java.JavaPlugin;
import com.exemple.homes.managers.HomeManager;
import com.exemple.homes.commands.*;
import com.exemple.homes.gui.HomesMenu;

public final class HomesPlugin extends JavaPlugin {

    private static HomesPlugin instance;
    private HomeManager homeManager;

    @Override
    public void onEnable() {
        instance = this;
        this.homeManager = new HomeManager(this);

        // Commandes
        getCommand("sethome").setExecutor(new SetHomeCommand(this));
        getCommand("home").setExecutor(new HomeCommand(this));
        getCommand("delhome").setExecutor(new DelHomeCommand(this));
        getCommand("homes").setExecutor(new HomesCommand(this));

        // Listener du menu
        getServer().getPluginManager().registerEvents(new HomesMenu(this), this);

        getLogger().info("HomesPlugin activé !");
    }

    @Override
    public void onDisable() {
        homeManager.toutSauvegarder();
        getLogger().info("HomesPlugin désactivé, données sauvegardées.");
    }

    public static HomesPlugin getInstance() { return instance; }
    public HomeManager getHomeManager() { return homeManager; }
}
```

---

## 3. Le `plugin.yml`

```yaml
name: HomesPlugin
version: '${version}'
main: com.exemple.homes.HomesPlugin
api-version: '1.21'
author: TonPseudo
description: Système de homes personnels

commands:
  sethome:
    description: Définit un home
    usage: /sethome <nom>
  home:
    description: Téléportation vers un home
    usage: /home <nom>
  delhome:
    description: Supprime un home
    usage: /delhome <nom>
  homes:
    description: Liste tes homes (menu)

permissions:
  homes.limite.default:
    default: true
  homes.limite.vip:
    default: false
```

---

## 4. Le HomeManager (logique + sauvegarde)

C'est le cœur : il gère les homes en mémoire et les sauvegarde en YAML.

```java
package com.exemple.homes.managers;

import org.bukkit.*;
import org.bukkit.configuration.file.*;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import java.io.*;
import java.util.*;

public class HomeManager {
    private final JavaPlugin plugin;
    private final File dossier;
    // cache : UUID → (nom du home → location)
    private final Map<UUID, Map<String, Location>> cache = new HashMap<>();

    public HomeManager(JavaPlugin plugin) {
        this.plugin = plugin;
        this.dossier = new File(plugin.getDataFolder(), "homes");
        if (!dossier.exists()) dossier.mkdirs();
    }

    private File fichier(UUID uuid) {
        return new File(dossier, uuid + ".yml");
    }

    // Charger les homes d'un joueur (à la connexion ou au premier accès)
    public void charger(UUID uuid) {
        FileConfiguration conf = YamlConfiguration.loadConfiguration(fichier(uuid));
        Map<String, Location> homes = new HashMap<>();

        if (conf.contains("homes")) {
            for (String nom : conf.getConfigurationSection("homes").getKeys(false)) {
                String chemin = "homes." + nom + ".";
                World monde = Bukkit.getWorld(conf.getString(chemin + "monde"));
                if (monde == null) continue;
                Location loc = new Location(
                        monde,
                        conf.getDouble(chemin + "x"),
                        conf.getDouble(chemin + "y"),
                        conf.getDouble(chemin + "z"),
                        (float) conf.getDouble(chemin + "yaw"),
                        (float) conf.getDouble(chemin + "pitch"));
                homes.put(nom, loc);
            }
        }
        cache.put(uuid, homes);
    }

    public Map<String, Location> getHomes(UUID uuid) {
        if (!cache.containsKey(uuid)) charger(uuid);
        return cache.get(uuid);
    }

    public void definir(Player p, String nom, Location loc) {
        getHomes(p.getUniqueId()).put(nom.toLowerCase(), loc);
        sauvegarder(p.getUniqueId());
    }

    public boolean supprimer(UUID uuid, String nom) {
        Location retire = getHomes(uuid).remove(nom.toLowerCase());
        sauvegarder(uuid);
        return retire != null;
    }

    public Location getHome(UUID uuid, String nom) {
        return getHomes(uuid).get(nom.toLowerCase());
    }

    // Limite selon la permission
    public int getLimite(Player p) {
        if (p.hasPermission("homes.limite.vip")) return 10;
        return 3;   // par défaut
    }

    public void sauvegarder(UUID uuid) {
        FileConfiguration conf = new YamlConfiguration();
        Map<String, Location> homes = cache.getOrDefault(uuid, Map.of());
        for (var entry : homes.entrySet()) {
            String chemin = "homes." + entry.getKey() + ".";
            Location loc = entry.getValue();
            conf.set(chemin + "monde", loc.getWorld().getName());
            conf.set(chemin + "x", loc.getX());
            conf.set(chemin + "y", loc.getY());
            conf.set(chemin + "z", loc.getZ());
            conf.set(chemin + "yaw", loc.getYaw());
            conf.set(chemin + "pitch", loc.getPitch());
        }
        try {
            conf.save(fichier(uuid));
        } catch (IOException e) {
            plugin.getLogger().severe("Sauvegarde échouée : " + e.getMessage());
        }
    }

    public void toutSauvegarder() {
        for (UUID uuid : cache.keySet()) sauvegarder(uuid);
    }
}
```

---

## 5. La commande `/sethome`

```java
package com.exemple.homes.commands;

import com.exemple.homes.HomesPlugin;
import org.bukkit.command.*;
import org.bukkit.entity.Player;

public class SetHomeCommand implements CommandExecutor {
    private final HomesPlugin plugin;
    public SetHomeCommand(HomesPlugin plugin) { this.plugin = plugin; }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player player)) {
            sender.sendMessage("Réservé aux joueurs.");
            return true;
        }
        if (args.length != 1) {
            player.sendMessage("§cUsage : /sethome <nom>");
            return true;
        }

        var manager = plugin.getHomeManager();
        String nom = args[0].toLowerCase();
        var homes = manager.getHomes(player.getUniqueId());

        // Vérifier la limite (sauf si on écrase un home existant)
        if (!homes.containsKey(nom) && homes.size() >= manager.getLimite(player)) {
            player.sendMessage("§cLimite de homes atteinte (" + manager.getLimite(player) + ").");
            return true;
        }

        manager.definir(player, nom, player.getLocation());
        player.sendMessage("§aHome §e" + nom + " §adéfini !");
        return true;
    }
}
```

---

## 6. La commande `/home` (avec délai et effet)

```java
public class HomeCommand implements CommandExecutor {
    private final HomesPlugin plugin;
    public HomeCommand(HomesPlugin plugin) { this.plugin = plugin; }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player player)) return true;
        if (args.length != 1) {
            player.sendMessage("§cUsage : /home <nom>");
            return true;
        }

        Location dest = plugin.getHomeManager().getHome(player.getUniqueId(), args[0]);
        if (dest == null) {
            player.sendMessage("§cHome introuvable : " + args[0]);
            return true;
        }

        player.sendMessage("§7Téléportation dans 3 secondes, ne bouge pas...");
        Location depart = player.getLocation();

        Bukkit.getScheduler().runTaskLater(plugin, () -> {
            // Annuler si le joueur a bougé
            if (player.getLocation().distance(depart) > 0.5) {
                player.sendMessage("§cTéléportation annulée : tu as bougé.");
                return;
            }
            player.teleport(dest);
            player.playSound(dest, Sound.ENTITY_ENDERMAN_TELEPORT, 1f, 1f);
            player.sendMessage("§aTéléporté à §e" + args[0] + " §a!");
        }, 60L);   // 3 secondes

        return true;
    }
}
```

---

## 7. Le menu GUI `/homes`

```java
package com.exemple.homes.gui;

import com.exemple.homes.HomesPlugin;
import org.bukkit.*;
import org.bukkit.entity.Player;
import org.bukkit.event.*;
import org.bukkit.event.inventory.InventoryClickEvent;
import org.bukkit.inventory.*;
import org.bukkit.inventory.meta.ItemMeta;
import java.util.*;

public class HomesMenu implements Listener {
    public static final String TITRE = "§8Tes Homes";
    private final HomesPlugin plugin;
    public HomesMenu(HomesPlugin plugin) { this.plugin = plugin; }

    public void ouvrir(Player player) {
        Map<String, Location> homes = plugin.getHomeManager().getHomes(player.getUniqueId());
        Inventory inv = Bukkit.createInventory(null, 27, TITRE);

        for (String nom : homes.keySet()) {
            ItemStack item = new ItemStack(Material.RED_BED);
            ItemMeta meta = item.getItemMeta();
            meta.setDisplayName("§e" + nom);
            meta.setLore(List.of("§7Clique pour t'y téléporter"));
            item.setItemMeta(meta);
            inv.addItem(item);
        }
        player.openInventory(inv);
    }

    @EventHandler
    public void onClick(InventoryClickEvent event) {
        if (!event.getView().getTitle().equals(TITRE)) return;
        event.setCancelled(true);

        ItemStack clique = event.getCurrentItem();
        if (clique == null || clique.getType() != Material.RED_BED) return;

        Player player = (Player) event.getWhoClicked();
        String nom = ChatColor.stripColor(clique.getItemMeta().getDisplayName());

        Location dest = plugin.getHomeManager().getHome(player.getUniqueId(), nom);
        if (dest != null) {
            player.closeInventory();
            player.teleport(dest);
            player.sendMessage("§aTéléporté à §e" + nom);
        }
    }
}
```

Et la commande qui l'ouvre :

```java
public class HomesCommand implements CommandExecutor {
    private final HomesPlugin plugin;
    public HomesCommand(HomesPlugin plugin) { this.plugin = plugin; }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (sender instanceof Player player) {
            new com.exemple.homes.gui.HomesMenu(plugin).ouvrir(player);
        }
        return true;
    }
}
```

> 💡 Note : ici on crée une nouvelle instance de `HomesMenu` juste pour `ouvrir`. Le
> listener, lui, est celui **enregistré** dans `onEnable`. Une amélioration propre :
> garder **une seule** instance de `HomesMenu` partagée (l'injecter dans la commande).

---

## 8. La commande `/delhome`

```java
public class DelHomeCommand implements CommandExecutor {
    private final HomesPlugin plugin;
    public DelHomeCommand(HomesPlugin plugin) { this.plugin = plugin; }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player player)) return true;
        if (args.length != 1) {
            player.sendMessage("§cUsage : /delhome <nom>");
            return true;
        }
        boolean ok = plugin.getHomeManager().supprimer(player.getUniqueId(), args[0]);
        player.sendMessage(ok
                ? "§aHome §e" + args[0] + " §asupprimé."
                : "§cHome introuvable.");
        return true;
    }
}
```

---

## 9. Tester

1. `gradle build`, copie le `.jar` dans `plugins/`, redémarre.
2. En jeu : `/sethome maison`, déplace-toi, `/home maison`.
3. `/homes` pour le menu, clique sur un lit.
4. `/delhome maison`.
5. Redémarre le serveur et vérifie que les homes **persistent**. ✅

---

## 10. 🚀 Améliorations à tenter

1. **Auto-complétion** : proposer les noms de homes existants au Tab.
2. **`/home`** sans argument → ouvrir le menu si plusieurs homes.
3. **Cooldown** entre deux téléportations (avec une `Map<UUID, Long>`).
4. **Confirmation** avant de supprimer (clic droit dans le menu = suppression).
5. **Migration vers SQLite** (chapitre 13) pour de gros serveurs.
6. **Effets visuels** : particules pendant le décompte de téléportation.

---

## 🧠 Ce que ce projet t'a fait pratiquer

- ✅ Classe principale, cycle de vie, **organisation** en packages
- ✅ **Commandes** multiples avec arguments
- ✅ **Events** (listener de menu)
- ✅ **GUI** cliquable
- ✅ **Locations**, téléportation, sons
- ✅ **Scheduler** (délai de téléportation)
- ✅ **Permissions** (limite selon le rang)
- ✅ **Persistance** YAML avec cache mémoire

**Félicitations, tu as créé un plugin complet et publiable !** 🎉

---

[⬅️ Précédent](./14-permissions.md) | [Sommaire](./README.md) | [Suivant : Bonnes pratiques & distribution ➡️](./16-bonnes-pratiques.md)
