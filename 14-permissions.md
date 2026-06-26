# Chapitre 14 — Les permissions

[⬅️ Précédent](./13-donnees-persistance.md) | [Sommaire](./README.md) | [Suivant ➡️](./15-projet-final.md)

---

## 🎯 Objectifs

- Comprendre le système de permissions de Bukkit.
- Déclarer des permissions dans `plugin.yml`.
- Vérifier une permission dans le code.
- Comprendre les plugins de permissions (LuckPerms) et Vault.

---

## 1. C'est quoi une permission ?

Une **permission** est une **étiquette** (`monplugin.heal`) qu'on peut accorder ou refuser
à un joueur ou un groupe. Elle permet de contrôler **qui** peut faire **quoi**, sans
toucher au code.

Convention de nommage : `plugin.categorie.action`, par ex. :
- `monplugin.heal`
- `monplugin.kit.guerrier`
- `monplugin.admin.reload`

> 🧠 Les **OP** ont par défaut **toutes** les permissions. C'est pourquoi tes commandes
> marchent quand tu es OP, même sans config.

---

## 2. Déclarer les permissions dans `plugin.yml`

```yaml
permissions:
  monplugin.heal:
    description: Permet d'utiliser /heal
    default: op            # qui l'a par défaut : op / true / false / not op
  monplugin.kit.*:
    description: Accès à tous les kits
    children:
      monplugin.kit.guerrier: true
      monplugin.kit.mineur: true
```

Les valeurs de `default` :

| `default` | Qui a la permission par défaut |
|-----------|-------------------------------|
| `op` | seulement les opérateurs |
| `true` | **tout le monde** |
| `false` | **personne** (sauf attribution explicite) |
| `not op` | tout le monde **sauf** les op |

> 💡 Déclarer les permissions est **optionnel** pour qu'elles fonctionnent, mais
> **recommandé** : ça les documente et fixe leur comportement par défaut.

---

## 3. Vérifier une permission dans le code

La méthode `hasPermission(...)` est ton outil principal :

```java
if (player.hasPermission("monplugin.heal")) {
    player.setHealth(20.0);
} else {
    player.sendMessage("§cTu n'as pas la permission !");
}
```

Dans une commande, on filtre généralement en début :

```java
@Override
public boolean onCommand(CommandSender sender, Command command,
                         String label, String[] args) {
    if (!sender.hasPermission("monplugin.heal")) {
        sender.sendMessage("§cPermission refusée.");
        return true;
    }
    // ... logique de la commande ...
    return true;
}
```

> 🧠 Même si tu mets une `permission:` dans `plugin.yml` pour la commande (le serveur
> bloque alors automatiquement), il est **prudent** de revérifier dans le code,
> notamment pour des sous-fonctions (ex. `monplugin.heal.others`).

---

## 4. Permissions par fonctionnalité (sous-permissions)

Un usage courant : une permission de base et des sous-permissions pour des privilèges.

```java
// Tout le monde avec monplugin.heal peut se soigner
if (args.length == 0) {
    player.setHealth(20.0);
}

// Mais soigner les AUTRES demande une permission supplémentaire
if (args.length == 1) {
    if (!player.hasPermission("monplugin.heal.others")) {
        player.sendMessage("§cTu ne peux pas soigner les autres.");
        return true;
    }
    // soigner la cible...
}
```

---

## 5. Attribuer des permissions : les plugins dédiés

Bukkit gère la **vérification**, mais pas l'**attribution** fine à des groupes. Pour ça,
on installe un **plugin de permissions**. Le standard aujourd'hui est **LuckPerms**.

Avec LuckPerms, l'admin tape en jeu :
```
/lp user Steve permission set monplugin.heal true
/lp group vip permission set monplugin.kit.guerrier true
/lp user Steve parent add vip
```

> 🧠 Ton plugin n'a **rien à faire de spécial** : il appelle juste
> `hasPermission(...)`, et LuckPerms fournit la réponse selon les groupes du joueur.
> C'est la beauté du système : **découplage** total entre ton code et la gestion des droits.

---

## 6. Attribuer/retirer une permission par code (temporaire)

On peut aussi attacher des permissions dynamiquement via un `PermissionAttachment` :

```java
import org.bukkit.permissions.PermissionAttachment;

PermissionAttachment attach = player.addAttachment(plugin);
attach.setPermission("monplugin.vol", true);

// Retirer plus tard
player.removeAttachment(attach);
```

> 💡 Utile pour des permissions **temporaires** (le temps d'un mini-jeu, par ex.). Pour du
> permanent, laisse LuckPerms gérer.

---

## 7. Vault : un pont vers l'économie et les permissions

**Vault** est une API « pont » que beaucoup de plugins utilisent pour parler à
**n'importe quel** plugin d'économie ou de permissions sans dépendre d'un nom précis.

```groovy
// build.gradle
repositories {
    maven { url = 'https://jitpack.io' }
}
dependencies {
    compileOnly 'com.github.MilkBowl:VaultAPI:1.7'
}
```

```java
// Récupérer le service d'économie via Vault
RegisteredServiceProvider<Economy> rsp =
        getServer().getServicesManager().getRegistration(Economy.class);
Economy economie = rsp.getProvider();

economie.depositPlayer(player, 100);   // donner 100 (monnaie du serveur)
double solde = economie.getBalance(player);
```

> 🧠 Grâce à Vault, ton plugin fonctionne avec EssentialsX Economy, CMI, etc., **sans**
> coder pour chacun. C'est un excellent exemple de **programmation contre une interface**.

---

## 📝 Exercices

1. Ajoute la permission `monplugin.fly` à `/fly` (dans `plugin.yml` et vérifiée dans le code).
2. Crée `/heal [joueur]` avec `monplugin.heal` (soi) et `monplugin.heal.others` (autrui).
3. Crée une permission `monplugin.kit.*` avec deux enfants, et teste l'accès aux kits selon
   la permission.
4. (Avancé) Donne temporairement `monplugin.vol` pendant 30 secondes via un attachment + le
   scheduler.

---

## 🧠 Ce qu'il faut retenir

- Une **permission** = une étiquette (`plugin.action`) accordable à un joueur/groupe.
- Déclare-les dans `plugin.yml` (`default: op/true/false/not op`).
- Vérifie avec **`sender.hasPermission("...")`** ; les **OP** ont tout par défaut.
- L'**attribution** se fait via un plugin dédié (**LuckPerms**) ; ton code reste inchangé.
- **Vault** ponte vers l'économie/permissions sans dépendre d'un plugin précis.

---

[⬅️ Précédent](./13-donnees-persistance.md) | [Sommaire](./README.md) | [Suivant : Projet final ➡️](./15-projet-final.md)
