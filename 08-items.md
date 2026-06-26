# Chapitre 08 — Les items (ItemStack)

[⬅️ Précédent](./07-messages-couleurs.md) | [Sommaire](./README.md) | [Suivant ➡️](./09-inventaires-gui.md)

---

## 🎯 Objectifs

- Créer des items avec `ItemStack` et `Material`.
- Modifier nom, description (lore), enchantements via `ItemMeta`.
- Rendre un item ineffaçable (incassable, flags).
- Stocker des **données invisibles** avec le `PersistentDataContainer`.

---

## 1. Créer un item simple

Un item est un **`ItemStack`** : un type (`Material`) et une quantité.

```java
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

ItemStack diamants = new ItemStack(Material.DIAMOND, 16);   // 16 diamants
ItemStack epee = new ItemStack(Material.DIAMOND_SWORD);     // 1 par défaut

// Donner au joueur
player.getInventory().addItem(diamants);
```

> 💡 `Material` est une énorme énumération de **tous** les blocs et objets du jeu. Tape
> `Material.` dans IntelliJ et explore l'auto-complétion.

---

## 2. Modifier un item : l'`ItemMeta`

Pour personnaliser un item (nom, lore, enchants), on passe par son **`ItemMeta`**.

```java
import org.bukkit.inventory.meta.ItemMeta;

ItemStack item = new ItemStack(Material.DIAMOND_SWORD);
ItemMeta meta = item.getItemMeta();          // récupérer la "fiche" de l'item

meta.setDisplayName("§6§lÉpée Légendaire");   // nom personnalisé

item.setItemMeta(meta);                       // ⚠️ ré-appliquer la meta !
```

> ⚠️ **Le piège n°1 des items :** modifier la `meta` ne suffit pas, il faut la
> **réappliquer** avec `item.setItemMeta(meta)`. La meta est une **copie** : sans cette
> ligne, tes changements sont perdus.

---

## 3. Le lore (la description)

Le **lore** est le texte gris affiché sous le nom de l'item.

```java
import java.util.List;
import java.util.Arrays;

ItemMeta meta = item.getItemMeta();
meta.setDisplayName("§b§lBaguette magique");
meta.setLore(Arrays.asList(
        "§7Une baguette ancienne",
        "§7Clic droit pour lancer un sort",
        "",
        "§e★ Objet rare"
));
item.setItemMeta(meta);
```

Chaque élément de la liste = **une ligne** du lore.

---

## 4. Les enchantements

```java
import org.bukkit.enchantments.Enchantment;

ItemStack epee = new ItemStack(Material.DIAMOND_SWORD);

// Méthode directe (respecte les limites du jeu)
epee.addEnchantment(Enchantment.SHARPNESS, 3);

// Via la meta : autorise des niveaux au-delà des limites normales
ItemMeta meta = epee.getItemMeta();
meta.addEnchant(Enchantment.UNBREAKING, 10, true);  // true = ignorer les limites
epee.setItemMeta(meta);
```

> 🟣 En 1.21, les noms d'enchantements ont été modernisés (`Enchantment.SHARPNESS` au lieu
> de l'ancien `DAMAGE_ALL`). Suis l'auto-complétion.

### L'effet de brillance sans enchantement réel

Pour faire « briller » un item sans bonus, on ajoute un enchant puis on **cache** les
enchants :

```java
import org.bukkit.inventory.ItemFlag;

meta.addEnchant(Enchantment.UNBREAKING, 1, true);
meta.addItemFlags(ItemFlag.HIDE_ENCHANTS);   // masque la ligne d'enchant
item.setItemMeta(meta);
```

---

## 5. Incassable et ItemFlags

```java
ItemMeta meta = item.getItemMeta();

meta.setUnbreakable(true);                       // ne s'use jamais
meta.addItemFlags(
    ItemFlag.HIDE_ATTRIBUTES,                    // cacher dégâts/vitesse
    ItemFlag.HIDE_UNBREAKABLE                     // cacher "Incassable"
);

item.setItemMeta(meta);
```

---

## 6. Les têtes de joueur personnalisées

Cas particulier très utilisé (menus GUI) : une tête à l'effigie d'un joueur.

```java
import org.bukkit.inventory.meta.SkullMeta;

ItemStack tete = new ItemStack(Material.PLAYER_HEAD);
SkullMeta skull = (SkullMeta) tete.getItemMeta();   // meta spécialisée
skull.setOwningPlayer(Bukkit.getOfflinePlayer("Notch"));
tete.setItemMeta(skull);
```

> 🧠 Certains items ont une **meta spécialisée** : `SkullMeta` (têtes),
> `LeatherArmorMeta` (couleur d'armure de cuir), `PotionMeta` (potions)… On la récupère
> par un **cast**.

---

## 7. Les données persistantes (PersistentDataContainer)

Comment savoir, plus tard, qu'un item est **ton** item spécial (et pas un item vanilla
qui lui ressemble) ? On y attache une **donnée invisible** via le
**`PersistentDataContainer` (PDC)**.

```java
import org.bukkit.NamespacedKey;
import org.bukkit.persistence.PersistentDataContainer;
import org.bukkit.persistence.PersistentDataType;

// Une clé unique, liée à ton plugin
NamespacedKey cle = new NamespacedKey(MonPlugin.getInstance(), "objet_special");

// Écrire la donnée sur l'item
ItemMeta meta = item.getItemMeta();
meta.getPersistentDataContainer().set(cle, PersistentDataType.STRING, "baguette");
item.setItemMeta(meta);
```

Plus tard, pour **vérifier** :

```java
ItemMeta meta = item.getItemMeta();
PersistentDataContainer pdc = meta.getPersistentDataContainer();

if (pdc.has(cle, PersistentDataType.STRING)) {
    String type = pdc.get(cle, PersistentDataType.STRING);
    // c'est bien notre objet spécial !
}
```

> 🧠 Le **PDC** est la façon **moderne et propre** d'identifier des items custom (et aussi
> d'attacher des données aux entités, blocs, mondes…). Bien mieux que de se fier au nom ou
> au lore, qui peuvent être copiés.

---

## 8. Exemple complet : créer un objet custom

```java
public static ItemStack creerBaguette() {
    ItemStack item = new ItemStack(Material.BLAZE_ROD);
    ItemMeta meta = item.getItemMeta();

    meta.setDisplayName("§b§lBaguette de Téléportation");
    meta.setLore(List.of("§7Clic droit pour te téléporter", "§e★ Objet magique"));
    meta.addEnchant(Enchantment.UNBREAKING, 1, true);
    meta.addItemFlags(ItemFlag.HIDE_ENCHANTS);
    meta.setUnbreakable(true);

    NamespacedKey cle = new NamespacedKey(MonPlugin.getInstance(), "baguette_tp");
    meta.getPersistentDataContainer().set(cle, PersistentDataType.BYTE, (byte) 1);

    item.setItemMeta(meta);
    return item;
}
```

On pourra ensuite, dans un `PlayerInteractEvent`, vérifier le PDC pour déclencher la
téléportation. C'est exactement comme ça que fonctionnent les objets spéciaux !

---

## 📝 Exercices

1. Crée une commande `/kit` qui donne une épée en diamant nommée « §cExcalibur » avec
   Tranchant V.
2. Crée une pomme dorée nommée « §6Pomme magique » avec un lore de 2 lignes.
3. Crée un objet `BLAZE_ROD` marqué dans le PDC, puis dans un `PlayerInteractEvent`,
   détecte si le joueur clique avec cet objet et envoie-lui un message.
4. Donne à un joueur une tête à son **propre** nom.

---

## 🧠 Ce qu'il faut retenir

- Un item = **`ItemStack`** (`Material` + quantité).
- On personnalise via **`ItemMeta`** : `setDisplayName`, `setLore`, enchants, flags…
- **Toujours** réappliquer avec `item.setItemMeta(meta)` après modification.
- Metas spécialisées : `SkullMeta`, `PotionMeta`… (par cast).
- Le **PersistentDataContainer** attache des données invisibles → la bonne façon d'identifier un item custom.

---

[⬅️ Précédent](./07-messages-couleurs.md) | [Sommaire](./README.md) | [Suivant : Inventaires & GUI ➡️](./09-inventaires-gui.md)
