# Chapitre 07 — Messages, couleurs & texte

[⬅️ Précédent](./06-api-joueur.md) | [Sommaire](./README.md) | [Suivant ➡️](./08-items.md)

---

## 🎯 Objectifs

- Colorer et formater le texte avec `ChatColor`.
- Utiliser les codes `&` et les couleurs **hex** (1.16+).
- Créer un utilitaire de messages.
- 🟣 Découvrir l'API **Adventure** / **MiniMessage** de Paper.

---

## 1. Les codes couleur classiques

Minecraft utilise le caractère **`§`** (section) suivi d'un code pour colorer le texte.

```java
player.sendMessage("§aCeci est vert §cet ceci est rouge");
```

| Code | Couleur | Code | Effet |
|------|---------|------|-------|
| `§0` | noir | `§l` | **gras** |
| `§1` | bleu foncé | `§o` | *italique* |
| `§4` | rouge foncé | `§n` | souligné |
| `§c` | rouge | `§m` | ~~barré~~ |
| `§6` | or | `§k` | obfusqué (aléatoire) |
| `§e` | jaune | `§r` | reset (annule le formatage) |
| `§a` | vert | | |
| `§b` | aqua | | |
| `§f` | blanc | | |

> ⚠️ Le caractère `§` est difficile à taper. C'est pourquoi on utilise plutôt **`&`**
> dans le code et les configs, puis on le convertit (voir plus bas).

---

## 2. L'énumération `ChatColor`

Plutôt que des codes bruts, utilise l'énum **`ChatColor`**, plus lisible :

```java
import org.bukkit.ChatColor;

player.sendMessage(ChatColor.GREEN + "Vert " + ChatColor.RED + "Rouge");
player.sendMessage(ChatColor.GOLD + "" + ChatColor.BOLD + "Titre en gras doré");
```

> 💡 `ChatColor.GREEN` vaut en réalité `"§a"`. Les deux approches sont équivalentes ;
> `ChatColor` est plus explicite et évite les fautes de frappe.

---

## 3. Convertir les codes `&` (la méthode standard)

La pratique la plus répandue : écrire avec `&` (dans le code ou la config) et convertir
avec `translateAlternateColorCodes` :

```java
String brut = "&aBienvenue &6&l" + player.getName();
String colore = ChatColor.translateAlternateColorCodes('&', brut);
player.sendMessage(colore);
```

`translateAlternateColorCodes('&', texte)` remplace chaque `&` suivi d'un code valide par
le `§` correspondant.

> 🧠 C'est **indispensable** pour les messages stockés en config : un fichier `.yml` ne
> peut pas contenir de `§` facilement, mais un `&` oui.

---

## 4. Les couleurs hexadécimales (1.16+)

Depuis la 1.16, on peut utiliser **n'importe quelle couleur RGB** via un code hex :

```java
// Avec ChatColor.of (couleur exacte)
player.sendMessage(ChatColor.of("#FF5733") + "Texte orange personnalisé");

// Format & étendu (selon les versions / parseurs)
String msg = ChatColor.translateAlternateColorCodes('&', "&#FF5733Texte hex");
```

> ⚠️ Le format `&#RRGGBB` n'est pas géré nativement par
> `translateAlternateColorCodes`. Pour le gérer proprement (et facilement), Adventure /
> MiniMessage (section 7) est bien plus pratique.

---

## 5. Créer un utilitaire de messages

Pour ne pas répéter la conversion partout, crée une classe utilitaire :

```java
package com.exemple.monplugin.utils;

import org.bukkit.ChatColor;
import org.bukkit.command.CommandSender;

public final class MessageUtils {

    private MessageUtils() { }   // classe utilitaire : pas d'instance

    public static String couleur(String message) {
        return ChatColor.translateAlternateColorCodes('&', message);
    }

    public static void envoyer(CommandSender cible, String message) {
        cible.sendMessage(couleur(message));
    }
}
```

Usage :
```java
MessageUtils.envoyer(player, "&aTu as reçu &6100 pièces&a !");
```

> 💡 Centraliser ainsi te permettra plus tard d'ajouter un **préfixe** automatique à tous
> tes messages, ou de changer de système (Adventure) à un seul endroit.

---

## 6. Préfixe de plugin

Un grand classique : préfixer tous les messages du plugin.

```java
public static final String PREFIX = couleur("&8[&bMonPlugin&8] &7");

public static void info(CommandSender c, String message) {
    c.sendMessage(PREFIX + couleur(message));
}
```

Résultat : `[MonPlugin] Ton message ici`.

---

## 7. 🟣 Adventure & MiniMessage (Paper)

Paper intègre **Adventure**, l'API de texte moderne, qui remplace `ChatColor` (déprécié à
terme). Elle manipule des **`Component`** au lieu de String, et gère nativement le hex,
les events de clic, le survol, etc.

```java
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;

// Composant simple
player.sendMessage(Component.text("Bonjour !", NamedTextColor.GREEN));
```

### MiniMessage : un format texte très lisible

```java
import net.kyori.adventure.text.minimessage.MiniMessage;

MiniMessage mm = MiniMessage.miniMessage();
Component c = mm.deserialize(
    "<green>Bienvenue <bold><gold>VIP</gold></bold> sur le serveur !");
player.sendMessage(c);

// Hex et dégradés natifs :
player.sendMessage(mm.deserialize("<gradient:#FF0000:#0000FF>Dégradé !</gradient>"));
```

| Aspect | Spigot (`ChatColor`) | 🟣 Paper (Adventure/MiniMessage) |
|--------|----------------------|----------------------------------|
| Type | `String` avec `§` | `Component` |
| Hex / dégradés | limité | natif et simple |
| Clic / survol | complexe | intégré |
| Avenir | déprécié | recommandé |

> 🧠 **Choix :** pour un plugin **Spigot pur**, reste sur `ChatColor` (universel). Si tu
> cibles **Paper**, adopte **MiniMessage** : c'est l'avenir et c'est bien plus agréable.

---

## 📝 Exercices

1. Écris `MessageUtils.couleur(...)` et envoie un message multicolore à un joueur.
2. Crée un préfixe `&8[&aServeur&8]` et une méthode `broadcast(...)` qui l'ajoute à un
   message diffusé à tous.
3. Crée `/annonce <message>` qui diffuse le message en jaune gras à tout le serveur, avec
   support des codes `&`.
4. 🟣 (Si tu es sur Paper) Affiche un message avec un **dégradé** via MiniMessage.

---

## 🧠 Ce qu'il faut retenir

- Les couleurs utilisent `§` ; on écrit avec **`&`** puis on convertit avec
  `translateAlternateColorCodes('&', msg)`.
- `ChatColor` est l'énum lisible (`ChatColor.GREEN`, `ChatColor.BOLD`…).
- Le **hex** (`#RRGGBB`) existe depuis 1.16 mais est limité côté Spigot.
- Centralise dans un **`MessageUtils`** (conversion, préfixe).
- 🟣 Sur Paper, **Adventure / MiniMessage** (`Component`) est l'approche moderne et puissante.

---

[⬅️ Précédent](./06-api-joueur.md) | [Sommaire](./README.md) | [Suivant : Les items ➡️](./08-items.md)
