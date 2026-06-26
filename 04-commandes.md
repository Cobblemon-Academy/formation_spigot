# Chapitre 04 — Les commandes

[⬅️ Précédent](./03-cycle-de-vie.md) | [Sommaire](./README.md) | [Suivant ➡️](./05-evenements.md)

---

## 🎯 Objectifs

- Déclarer une commande dans `plugin.yml`.
- L'implémenter avec `CommandExecutor`.
- Gérer les **arguments** et le **sender**.
- Ajouter de l'**auto-complétion** (`TabCompleter`).

---

## 1. Les deux étapes d'une commande

Créer une commande demande **deux choses** :
1. La **déclarer** dans `plugin.yml`.
2. L'**implémenter** dans le code et l'**enregistrer**.

---

## 2. Déclarer la commande dans `plugin.yml`

```yaml
name: MonPlugin
version: '${version}'
main: com.exemple.monplugin.MonPlugin
api-version: '1.21'

commands:
  heal:
    description: Soigne le joueur
    usage: /heal
    permission: monplugin.heal
    aliases: [soigner, hp]
```

| Clé | Rôle |
|-----|------|
| `heal` | le nom de la commande (`/heal`) |
| `description` | texte d'aide |
| `usage` | affiché en cas de mauvais usage |
| `permission` | permission requise (chapitre 14) |
| `aliases` | autres noms (`/soigner`, `/hp`) |

> ⚠️ Une commande **non déclarée** dans `plugin.yml` ne fonctionnera **pas**, même si le
> code est correct. C'est l'oubli le plus fréquent.

---

## 3. Implémenter la commande

Crée une classe qui implémente **`CommandExecutor`** :

```java
package com.exemple.monplugin.commands;

import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;

public class HealCommand implements CommandExecutor {

    @Override
    public boolean onCommand(CommandSender sender, Command command,
                             String label, String[] args) {

        // Vérifier que l'envoyeur est bien un joueur (pas la console)
        if (!(sender instanceof Player player)) {
            sender.sendMessage("Cette commande est réservée aux joueurs.");
            return true;
        }

        // Soigner le joueur
        player.setHealth(20.0);
        player.setFoodLevel(20);
        player.sendMessage("Vous avez été soigné !");

        return true;   // true = commande gérée correctement
    }
}
```

Décortiquons `onCommand` :

| Paramètre | Contenu |
|-----------|---------|
| `sender` | qui a tapé la commande (joueur, console, bloc de commande) |
| `command` | l'objet commande |
| `label` | le nom utilisé (ex. l'alias `hp`) |
| `args` | les **arguments** tapés après la commande |

Et la valeur de retour :
- `return true` → tout va bien.
- `return false` → affiche le **`usage`** défini dans `plugin.yml` (pratique pour signaler
  un mauvais usage).

> 🧠 Le `instanceof Player player` (pattern matching, Java 16+) vérifie le type **et**
> crée la variable `player` d'un coup. Indispensable car la **console** peut aussi taper
> des commandes — et la console n'a pas de vie à soigner !

---

## 4. Enregistrer la commande

Dans `onEnable()`, relie le nom à ta classe :

```java
@Override
public void onEnable() {
    getCommand("heal").setExecutor(new HealCommand());
}
```

> ⚠️ `getCommand("heal")` renvoie `null` si `heal` n'est **pas** déclarée dans
> `plugin.yml` → tu aurais un `NullPointerException`. Vérifie toujours la déclaration.

---

## 5. Gérer les arguments

Les `args` sont un **tableau de String**. Exemple : une commande `/give <objet> <nombre>`.

```java
@Override
public boolean onCommand(CommandSender sender, Command command,
                         String label, String[] args) {

    if (!(sender instanceof Player player)) {
        sender.sendMessage("Réservé aux joueurs.");
        return true;
    }

    // /heal           → args.length == 0  (se soigner soi-même)
    // /heal <joueur>  → args.length == 1  (soigner quelqu'un)

    if (args.length == 0) {
        player.setHealth(20.0);
        player.sendMessage("Vous êtes soigné !");
        return true;
    }

    if (args.length == 1) {
        Player cible = Bukkit.getPlayer(args[0]);
        if (cible == null) {
            player.sendMessage("Joueur introuvable : " + args[0]);
            return true;
        }
        cible.setHealth(20.0);
        cible.sendMessage("Vous avez été soigné par " + player.getName());
        player.sendMessage(cible.getName() + " a été soigné.");
        return true;
    }

    // Trop d'arguments → afficher l'usage
    return false;
}
```

### Convertir des arguments

Les arguments sont **toujours** des String. Convertis-les si besoin (avec gestion d'erreur) :

```java
int nombre;
try {
    nombre = Integer.parseInt(args[1]);
} catch (NumberFormatException e) {
    player.sendMessage("« " + args[1] + " » n'est pas un nombre valide.");
    return true;
}
```

---

## 6. Exemple complet : `/broadcast <message>`

Reconstituer un message à partir de plusieurs arguments :

```java
public class BroadcastCommand implements CommandExecutor {
    @Override
    public boolean onCommand(CommandSender sender, Command command,
                             String label, String[] args) {
        if (args.length == 0) {
            sender.sendMessage("Usage : /broadcast <message>");
            return true;
        }
        // Recoller tous les arguments en une phrase
        String message = String.join(" ", args);
        Bukkit.broadcastMessage("[Annonce] " + message);
        return true;
    }
}
```

---

## 7. L'auto-complétion (`TabCompleter`)

Quand un joueur appuie sur **Tab**, on peut proposer des suggestions. Implémente
`TabCompleter` (souvent sur la même classe que la commande) :

```java
import org.bukkit.command.TabCompleter;
import java.util.ArrayList;
import java.util.List;

public class HealCommand implements CommandExecutor, TabCompleter {

    @Override
    public boolean onCommand(...) { /* ... */ }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command,
                                      String alias, String[] args) {
        List<String> suggestions = new ArrayList<>();

        if (args.length == 1) {
            // Proposer les noms des joueurs en ligne
            for (Player p : Bukkit.getOnlinePlayers()) {
                if (p.getName().toLowerCase().startsWith(args[0].toLowerCase())) {
                    suggestions.add(p.getName());
                }
            }
        }
        return suggestions;
    }
}
```

Et l'enregistrer :

```java
HealCommand heal = new HealCommand();
getCommand("heal").setExecutor(heal);
getCommand("heal").setTabCompleter(heal);
```

> 💡 Le filtre `startsWith(args[0])` ne montre que les suggestions qui **commencent** par
> ce que le joueur a déjà tapé : c'est le comportement attendu de la touche Tab.

---

## 8. 🟣 Note Paper : Brigadier

Paper expose l'API de commandes moderne **Brigadier** (la même que les commandes vanilla
`/...`), avec des arguments typés, de la validation, des arbres de sous-commandes. C'est
plus puissant mais plus complexe. Pour Spigot pur (et pour débuter), la méthode de ce
chapitre est parfaite et universelle.

---

## 📝 Exercices

1. Crée une commande `/ping` qui répond `Pong !` au joueur.
2. Crée `/fly` qui active/désactive le vol du joueur (`player.setAllowFlight(...)`,
   `player.setFlying(...)`).
3. Crée `/gamemode <mode>` qui change le mode de jeu selon l'argument (creative, survival…).
4. Ajoute l'auto-complétion à `/gamemode` proposant les modes possibles.

<details>
<summary>Indice exercice 2</summary>

```java
boolean nouveauVol = !player.getAllowFlight();
player.setAllowFlight(nouveauVol);
player.setFlying(nouveauVol);
player.sendMessage("Vol : " + (nouveauVol ? "activé" : "désactivé"));
```
</details>

---

## 🧠 Ce qu'il faut retenir

- Une commande = **déclarée dans `plugin.yml`** + **implémentée** (`CommandExecutor`) + **enregistrée** (`setExecutor`).
- `onCommand(sender, command, label, args)` ; teste `sender instanceof Player`.
- `return false` affiche le `usage` ; les `args` sont des **String** à convertir si besoin.
- `Bukkit.getPlayer(nom)` peut renvoyer `null` → vérifie-le.
- `TabCompleter` + `setTabCompleter` ajoutent l'**auto-complétion**.

---

[⬅️ Précédent](./03-cycle-de-vie.md) | [Sommaire](./README.md) | [Suivant : Les événements ➡️](./05-evenements.md)
