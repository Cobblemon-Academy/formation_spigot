# Chapitre 09 — Inventaires & interfaces (GUI)

[⬅️ Précédent](./08-items.md) | [Sommaire](./README.md) | [Suivant ➡️](./10-configuration.md)

---

## 🎯 Objectifs

- Créer un **inventaire personnalisé** (menu).
- Le remplir d'items cliquables.
- Gérer les **clics** sans laisser le joueur prendre les items.
- Construire un menu réutilisable.

---

## 1. Qu'est-ce qu'un GUI ?

Un **GUI** (interface graphique) en Spigot, c'est simplement un **inventaire** qu'on
ouvre au joueur et dont on **intercepte les clics** pour déclencher des actions. C'est la
base des menus de boutique, de sélection de kits, de configuration…

```
┌─────────────────────────────┐
│  [⚔️] [🛡️] [🏹]   ← clic = action  │
│  [🍎] [💎] [🪓]                    │
└─────────────────────────────┘
```

---

## 2. Créer et ouvrir un inventaire

```java
import org.bukkit.Bukkit;
import org.bukkit.inventory.Inventory;

// Créer un inventaire de 27 slots (3 lignes) avec un titre
Inventory menu = Bukkit.createInventory(null, 27, "§8Menu Principal");
//                                       holder taille titre

// Ouvrir au joueur
player.openInventory(menu);
```

- La **taille** doit être un **multiple de 9** (9, 18, 27, 36, 45, 54).
- Les **slots** sont numérotés de **0** (en haut à gauche) à `taille - 1`.

```
Slots d'un inventaire 27 :
 0  1  2  3  4  5  6  7  8
 9 10 11 12 13 14 15 16 17
18 19 20 21 22 23 24 25 26
```

---

## 3. Remplir l'inventaire

```java
Inventory menu = Bukkit.createInventory(null, 27, "§8Menu");

// Placer un item à un slot précis
ItemStack epee = new ItemStack(Material.DIAMOND_SWORD);
ItemMeta meta = epee.getItemMeta();
meta.setDisplayName("§cKit PvP");
epee.setItemMeta(meta);

menu.setItem(11, epee);   // slot 11

ItemStack pioche = new ItemStack(Material.DIAMOND_PICKAXE);
ItemMeta m2 = pioche.getItemMeta();
m2.setDisplayName("§eKit Mineur");
pioche.setItemMeta(m2);

menu.setItem(15, pioche); // slot 15

player.openInventory(menu);
```

### Astuce : remplir les bords avec des vitres

```java
ItemStack vitre = new ItemStack(Material.GRAY_STAINED_GLASS_PANE);
ItemMeta vm = vitre.getItemMeta();
vm.setDisplayName(" ");   // nom vide pour un effet propre
vitre.setItemMeta(vm);

for (int i = 0; i < menu.getSize(); i++) {
    if (menu.getItem(i) == null) {
        menu.setItem(i, vitre);   // boucher les trous
    }
}
```

---

## 4. ⚠️ Gérer les clics (le cœur du GUI)

Sans gestion, le joueur **prendrait** les items du menu ! On écoute
**`InventoryClickEvent`**, on **annule** le clic, et on déclenche l'action.

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.inventory.InventoryClickEvent;
import org.bukkit.entity.Player;

public class MenuListener implements Listener {

    @EventHandler
    public void onClick(InventoryClickEvent event) {
        // 1. Vérifier que c'est BIEN notre menu (par le titre)
        if (!event.getView().getTitle().equals("§8Menu")) {
            return;
        }

        // 2. Empêcher de prendre les items
        event.setCancelled(true);

        // 3. Ignorer les clics dans le vide
        ItemStack clique = event.getCurrentItem();
        if (clique == null || clique.getType() == Material.AIR) {
            return;
        }

        Player player = (Player) event.getWhoClicked();

        // 4. Réagir selon le slot cliqué
        switch (event.getSlot()) {
            case 11 -> {
                player.sendMessage("§aTu as choisi le Kit PvP !");
                player.closeInventory();
            }
            case 15 -> {
                player.sendMessage("§eTu as choisi le Kit Mineur !");
                player.closeInventory();
            }
        }
    }
}
```

> 🧠 **Les 3 réflexes du GUI :**
> 1. Vérifier que c'est **ton** menu (sinon tu bloques tous les inventaires !).
> 2. `event.setCancelled(true)` pour empêcher le vol d'items.
> 3. Identifier l'action par le **slot** ou par les **données de l'item** (PDC).

N'oublie pas d'**enregistrer le listener** dans `onEnable` !

---

## 5. Identifier les clics par le PDC (plus robuste)

Comparer par slot est fragile (si tu réorganises le menu). Plus propre : marquer chaque
item avec une donnée PDC (chapitre 08) et lire cette donnée au clic.

```java
// À la création de l'item du menu
NamespacedKey cle = new NamespacedKey(plugin, "action");
meta.getPersistentDataContainer().set(cle, PersistentDataType.STRING, "kit_pvp");

// Au clic
ItemMeta meta = clique.getItemMeta();
String action = meta.getPersistentDataContainer()
        .get(cle, PersistentDataType.STRING);
if ("kit_pvp".equals(action)) {
    // donner le kit PvP
}
```

---

## 6. Empêcher les interactions parasites

Pour un menu vraiment verrouillé, gère aussi le **glisser-déposer** et la fermeture :

```java
@EventHandler
public void onDrag(InventoryDragEvent event) {
    if (event.getView().getTitle().equals("§8Menu")) {
        event.setCancelled(true);
    }
}
```

---

## 7. Organiser : une classe Menu réutilisable

Plutôt que de tout mettre dans le listener, encapsule le menu :

```java
public class MenuKits {

    public static final String TITRE = "§8Choix du Kit";

    public static void ouvrir(Player player) {
        Inventory inv = Bukkit.createInventory(null, 27, TITRE);
        inv.setItem(11, bouton(Material.DIAMOND_SWORD, "§cKit PvP"));
        inv.setItem(15, bouton(Material.DIAMOND_PICKAXE, "§eKit Mineur"));
        player.openInventory(inv);
    }

    private static ItemStack bouton(Material mat, String nom) {
        ItemStack item = new ItemStack(mat);
        ItemMeta meta = item.getItemMeta();
        meta.setDisplayName(nom);
        item.setItemMeta(meta);
        return item;
    }
}
```

Une commande `/kits` appelle `MenuKits.ouvrir(player)`, et le listener compare avec
`MenuKits.TITRE`. Propre et réutilisable.

> 🟣 Pour des GUI complexes (pagination, animations), des bibliothèques comme **IF**
> (InventoryFramework) ou **triumph-gui** simplifient énormément. Mais comprendre la
> méthode manuelle est essentiel.

---

## 📝 Exercices

1. Crée `/menu` qui ouvre un inventaire 9 slots avec 3 boutons (Spawn, Boutique, Stats).
2. Au clic sur « Spawn », téléporte le joueur au spawn et ferme le menu.
3. Remplis les slots vides avec des vitres grises nommées « ».
4. Refais le menu en marquant chaque bouton avec un PDC et identifie l'action par le PDC
   (pas par le slot).

---

## 🧠 Ce qu'il faut retenir

- Un GUI = un **inventaire** (`Bukkit.createInventory`) dont on **intercepte les clics**.
- Taille = multiple de 9 ; slots numérotés de 0 à taille-1.
- Dans `InventoryClickEvent` : **vérifier le menu**, **`setCancelled(true)`**, puis agir.
- Identifie l'action par **slot** (simple) ou par **PDC** (robuste).
- Encapsule tes menus dans des **classes dédiées** pour la clarté.

---

[⬅️ Précédent](./08-items.md) | [Sommaire](./README.md) | [Suivant : La configuration ➡️](./10-configuration.md)
