# Plugin vs Addon
Nouveau Enchanting provides an API that allows you to access just about all of the plugin's features through your own plugin. However, in most cases, an Addon is likely the best method to add new content to the plugin.

Addons have just as much access to the plugin's API, but are a lot easier to make (not requiring you to learn about paper plugins and bootstrappers). If all you are trying to do is add new custom Enchants, this is the way to go. If your Addon would require you to register your own custom events, commands, mutate other registries, etc, then a side-plugin that uses the plugin's API is required.

And if your enchant only needs to change numbers the game already understands (extra damage, attribute bonuses, durability, etc.) you may not need any code at all! Custom enchants can also be written entirely in a `.yml` file in the addons folder. See the [[Advanced Configuration|Advanced-Configuration]] page for how to write enchantment effects, and the `example-enchants.yml` file the plugin generates in its addons folder for an example.

Here's a quick summary of the three options:

| | YAML enchant | Addon | Side-plugin |
|---|---|---|---|
| Needs code | No | Yes | Yes |
| Where it goes | `plugins/NouveauEnchanting/addons/*.yml` | `plugins/NouveauEnchanting/addons/*.jar` | `plugins/*.jar` |
| Can use effects | Yes | Yes | Yes |
| Can listen to events | No | Yes (automatically) | Yes (you register them) |
| Can register commands, use bootstrappers, etc. | No | Only from `onEnable` | Yes |

# Loading the API
This Wiki documents the API for the CURRENT VERSION ONLY! If you are running an old version of the plugin, some methods, events, or other functions listed here may not work!

## Maven
For maven, first add the plugin's Maven repository to your repositories if you haven't already:
```xml
<repository>
    <id>midens-repo</id>
    <url>https://midenthedev.github.io/maven/</url>
</repository>
```
And add the following in your dependencies:
```xml
<dependency>
      <groupId>us.to.midensthings</groupId>
      <artifactId>NouveauEnchanting</artifactId>
      <version>INSERT-LATEST-RELEASE-TAG</version>
      <scope>provided</scope>
</dependency>
```
The plugin requires Java 25, so make sure your project is set to compile with Java 25 or newer as well.

## Gradle (Groovy)
For Gradle, you have to add the repository, dependency, and specify Java 25 in your toolchain in your build.gradle file:
```gradle
repositories {
// insert other repositories here
    maven { url = 'https://midenthedev.github.io/maven/' }
}
dependencies {
// insert other dependencies here
    compileOnly 'us.to.midensthings:NouveauEnchanting:VERSION'
}
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

## Gradle (Kotlin)
For Gradle, you have to add the repository, dependency, and specify Java 25 in your toolchain in your build.gradle.kts file:
```kotlin
repositories {
// insert other repositories here
    maven("https://midenthedev.github.io/maven/")
}
dependencies {
// insert other dependencies here
    compileOnly("us.to.midensthings:NouveauEnchanting:VERSION")
}
java {
    toolchain.languageVersion.set(JavaLanguageVersion.of(25))
}
```
In all of these, replace the version with the version of the plugin you're building against, for example `1.1.0`. Always use the `provided` (Maven) or `compileOnly` (Gradle) scope, since Nouveau Enchanting will already be installed on the server.

# Events
Nouveau Enchanting has three events. In most cases you'll want `ItemEnchantEvent` and `ItemDisenchantEvent`, since they cover every way a player can enchant or disenchant an item, so you don't have to listen to each one separately.

## ItemEnchantEvent
The ItemEnchantEvent fires when a player attempts to enchant an item through any handle-able means. This currently includes: NouveauEnchanting's enchanting GUI, the vanilla enchanting table, anvils, and the /ne enchant (or /enchant if using override) command.

This event is NOT covered by natural loot generation (chests, villagers, vanilla /enchant and /give command).

Upgrading an enchant that's already on the item counts too, for example going from Sharpness II to Sharpness III. In an anvil, the event only fires if the result actually gains an enchant or a higher level, so simply renaming or repairing an item doesn't fire it.

The event is cancelable, and doing so will prevent the player from either removing the finished item from the inventory (NE GUI, anvil) or prevent the item from being enchanted in the first place (command, enchanting table)

The event provides the following methods:

* `getEnchanter()` - Returns the player enchanting the item (as a `HumanEntity`)
* `getItem()` - Returns a copy of the item before it's enchanted.
* `getEnchantments()` - Returns a map of the enchantments the item is gaining, and their new levels. For books, these are the enchants stored in the book. (changing the result does NOT change this value)
* `getSource()` - Returns the source of the event: `NOUVEAU_ENCHANTING`, `ENCHANTING_TABLE`, `ANVIL`, or `COMMAND`
* `getResult()` - Returns the enchanted item the player will get. It can be edited directly, or replaced with setResult().
* `setResult(ItemStack)` - Sets the item resulting from the enchanting process to the item given. The result can't be empty or null, cancel the event instead.

Here's an example that stops players from putting Mending on anything using an anvil:
```java
@EventHandler
public void onEnchant(ItemEnchantEvent event) {
    if (event.getSource() == ItemEnchantEvent.Source.ANVIL
            && event.getEnchantments().containsKey(Enchantment.MENDING)) {
        event.setCancelled(true);
        event.getEnchanter().sendMessage(Component.text("Mending can't be added in an anvil!"));
    }
}
```

## ItemDisenchantEvent
The ItemDisenchantEvent is called when a player attempts to remove the enchants from an item from any source. Currently, this ONLY includes the Grindstone and the /ne disenchant command.

This method can be canceled (to prevent the disenchanting) and the result can be edited (to remove data on the item that may be provided by applying a custom enchantment).

The event provides the following methods:

* `getDisenchanter()` - Returns the player removing the enchants (as a `HumanEntity`).
* `getItem()` - Returns a copy of the item before its enchants are removed (the top item in a grindstone)
* `getRemovedEnchantments()` - Returns a map of the enchantments the item is losing, and the levels they had (changing the result does NOT change this value). Since grindstones keep curses, curses won't show up here when using a grindstone.
* `getSource()` - Returns the source of the event: `GRINDSTONE` or `COMMAND`
* `getResult()` -  Returns the item the player will get after the disenchantment. It can be edited directly, or replaced with setResult().
* `setResult(ItemStack)` - Sets the item resulting from the disenchanting process to the item given.


## PlayerEnchantEvent
The PlayerEnchantEvent fires when a player attempts to enchant using the NEW SYSTEM ONLY! This event does NOT fire when using the vanilla enchanting table OR when using an anvil.

It's called after the plugin has checked that the player can afford the enchant (and meets any ServerLevels requirements), but before anything is taken from them.

The event inherits from the ItemEnchantEvent (see above), and shares all of its methods, also providing the following new methods:

* `getPlayer()` - Returns the player who was trying to enchant
* `getEnchantment()` - Returns the Enchantment involved in the enchanting
* `getEnchantmentLevel()` - Returns the level of the Enchantment being applied to the item
* `getEnchantMaterial()` - Returns the EnchantMaterial involved in the enchanting process
* `getMaterialCost()` - Returns the amount of the material consumed by enchanting
* `setMaterialCost(int)` - Changes the amount of material consumed by enchanting
* `getExpCost()` - returns the amount of exp in levels consumed by enchanting
* `setExpCost(int)` - Changes the amount of exp in levels consumed by enchanting

If you change the costs, the player still needs to be able to afford the new costs, otherwise nothing happens and they're told they don't have enough. Since `PlayerEnchantEvent` is also an `ItemEnchantEvent`, listeners of `ItemEnchantEvent` will receive these events too, with a source of `NOUVEAU_ENCHANTING`.

Here's an example that makes enchanting half price for players with a permission:
```java
@EventHandler
public void onPlayerEnchant(PlayerEnchantEvent event) {
    if (event.getPlayer().hasPermission("myplugin.cheapenchanting")) {
        event.setExpCost(event.getExpCost() / 2);
        event.setMaterialCost(event.getMaterialCost() / 2);
    }
}
```

# Classes
## EnchantMaterial
The EnchantMaterial class represents a material used in an enchanting recipe from the plugin. It contains the vanilla Material, the list of enchantments the material is used for, the name of the material, and the information needed to reconstruct the item if it is a Custom Item provided by a compatible plugin such as ItemsAdder.

This class should NEVER be constructed directly, and should only be returned by other API methods or the Material registry.

* `getVanillaMaterial()` - Returns the vanilla `Material`, or null if this is a custom item.
* `isCustomMaterial()` - Returns true if the material is a custom item from ItemsAdder or CraftEngine.
* `getCustomMaterialSource()` - Returns the plugin the custom item comes from (`itemsadder` or `craftengine`), or null for vanilla materials.
* `getMaterialName()` - Returns the vanilla material's name (e.g. `QUARTZ`), or the custom item's namespaced ID (e.g. `myitems:ruby`).
* `getEnchantmentKeys()` - Returns the enchants this material can apply, exactly as they're written in materials.yml.

Every registered material can be found in the material registry, which you can get from the plugin's main class:
```java
NouveauEnchanting plugin = NouveauEnchanting.getPlugin(NouveauEnchanting.class);
EnchantMaterial quartz = plugin.materialRegistry.getMaterial("QUARTZ");
Map<String, EnchantMaterial> allMaterials = plugin.materialRegistry.getMaterialRegistry();
```
Vanilla materials are registered under their uppercase name, and custom items under their ID without the namespace, exactly as written in materials.yml.

## CustomEnchantment
`CustomEnchantment` is the interface every custom enchant implements. It describes the enchant's **default** settings: its name, max level, which items it can go on, and so on. Only a handful of methods are required, the rest have sensible defaults.

| Method | Required | Default | Description |
|--------|----------|---------|-------------|
| `getNamespace()` | Yes | | The first half of the enchant's key, usually your addon or plugin's name. Lowercase letters, numbers, `.`, `_` and `-` only. Can't be `minecraft`. |
| `getId()` | Yes | | The second half of the enchant's key. Lowercase letters, numbers, `.`, `_`, `-` and `/` only. |
| `getDescription()` | Yes | | The name shown on items, as a `Component`. The level (e.g. "II") is added after it automatically. |
| `getMaxLevel()` | Yes | | The highest level the enchant can reach, from 1 to 255. |
| `getAllowedItems()` | Yes | | The items the enchant can be put on, in the same format as `allowed-items` in enchants.yml, e.g. `"#swords"` or `"mace"`. |
| `getPrimaryItems()` | No | The allowed items | The items the enchant can show up on from enchanting tables and random loot. |
| `getConflicts()` | No | None | Enchants this one can't be on the same item with, e.g. `"fire_aspect"` or `"#exclusive_set/damage"`. |
| `getTags()` | No | None | Enchantment tags to add the enchant to. These decide where it can be found, see below. |
| `getEffects()` | No | None | The effects the game applies for the enchant, see [Effects](#effects). |
| `getAnvilCost()` | No | 1 | How expensive the enchant is to combine in an anvil. |
| `getWeight()` | No | 1 | How likely the enchant is to be picked in random enchanting, from 1 to 1024. |
| `getMinimumCost()` / `getMaximumCost()` | No | 1 + 10/level, 51 + 10/level | The range of enchanting levels each level of the enchant can be picked at in random enchanting. |
| `getActiveSlots()` | No | Any slot | The equipment slots the item has to be in for the enchant to have an effect. |

It also has a few helper methods that you'll use from inside your enchant:

| Method | Description |
|--------|-------------|
| `getKey()` | The enchant's full `NamespacedKey`, e.g. `myaddon:frost_blade`. |
| `getEnchantment()` | The registered Bukkit `Enchantment`, with the settings from enchants.yml applied. |
| `getLevel(ItemStack)` | The level of this enchant on the item, or 0 if the item doesn't have it. |

**Everything returned by these methods is only the enchant's default.** Server owners can change any of these settings in enchants.yml, the same way they can for vanilla enchants. The first time your enchant loads, its defaults are written to the end of enchants.yml so they're easy to find. Because of that, if your enchant's code needs to know something like its max level, read it from `getEnchantment().getMaxLevel()` instead of your own `getMaxLevel()`, so it respects the server owner's changes.

### Tags
By default, a custom enchant isn't in any enchantment tags, which means it can only be added through the Nouveau Enchanting GUI, anvils, and commands. If you want it to be found elsewhere, return the tags from `getTags()`:

| Tag | What it does |
|-----|--------------|
| `in_enchanting_table` | Can be offered by the vanilla enchanting table (only on `getPrimaryItems()`). |
| `on_random_loot` | Can be found on loot in chests, fishing, etc. |
| `tradeable` | Can be sold by librarian villagers. |
| `treasure` | Can't be found in enchanting tables, only in loot and trades (like Mending). |
| `non_treasure` | The opposite of `treasure`. |
| `on_mob_spawn_equipment` | Can show up on the gear mobs spawn with. |
| `on_traded_equipment` | Can show up on enchanted gear sold by villagers. |

A normal vanilla enchant like Sharpness is in `non_treasure`, `in_enchanting_table`, `on_random_loot`, `tradeable`, `on_mob_spawn_equipment` and `on_traded_equipment`. See the [Minecraft Wiki](https://minecraft.wiki/w/Enchantment_tag_(Java_Edition)) for every tag.

## NouveauEnchantingAddon
`NouveauEnchantingAddon` is the interface the main class of an addon implements. Every method has a default, so you only need to override the ones you use.

| Method | When it's called | What it's for |
|--------|------------------|---------------|
| `getEnchantments()` | While the server is bootstrapping, before any plugins are loaded. | Returns the custom enchants your addon adds. |
| `onEnable(NouveauEnchanting plugin)` | When Nouveau Enchanting enables, if every plugin in `depend` is installed. | Register listeners, commands, tasks, etc. |
| `onDisable()` | When Nouveau Enchanting disables. | Clean up anything you started in `onEnable`. |

The main class needs a public constructor with no arguments.

## NouveauEnchantingAPI
`NouveauEnchantingAPI` lets other plugins register custom enchants without making an addon. See [Registration (Plugin)](#registration-plugin) below.

* `registerEnchantment(CustomEnchantment, String source)` - Registers a custom enchant. `source` is your plugin's name, used in console messages and enchants.yml. Returns false if it's too late to register enchants.
* `isAcceptingEnchantments()` - Returns true if custom enchants can still be registered.

## Effects
The classes in the `us.to.midensthings.nouveauEnchanting.effects` package let you give custom enchants effects from code, the same effects that can be written in the configs. These are covered in depth (including examples) on the [[Advanced Configuration|Advanced-Configuration]] page, but here's a quick summary of the classes:

* `EnchantmentEffect` - One effect. Has shortcut methods for `damage`, `damageProtection`, `knockback`, `armorEffectiveness`, `itemDamage`, `equipmentDrops`, `attribute`, `preventEquipmentDrop` and `preventArmorChange`. Every other effect uses `EnchantmentEffect.value(EffectComponent.<NAME>, ...)`.
* `ValueEffect` - How a number is changed: `add`, `multiply`, `set`, `removeBinomial`, or `allOf` to combine several.
* `LevelValue` - A number that can depend on the enchant's level: `constant`, `linear`, `clamped`, `fraction`, `levelsSquared`, `lookup` and `exponent`.
* `EffectComponent` - Every kind of effect that can be set.

## Utilities
* `ItemEnchantments` - `get(item)`, `with(item, enchants)` and `without(item, enchants)` read and change the enchants on an item, treating the enchants stored in enchanted books the same as normal enchants. Books are turned into enchanted books (and back) automatically.
* `Schedulers` - Nouveau Enchanting supports Folia, where the normal Bukkit scheduler doesn't work. `Schedulers.runFor(player, task)` runs a task on the thread that owns the player (right away if you're already on it), and `Schedulers.runNextTick(player, task)` runs it on the player's thread next tick. Addons should use these (or Paper's region schedulers) instead of the Bukkit scheduler.

# Custom Enchantments
Nouveau Enchanting allows users to easily create their own custom enchantments that are injected into the vanilla game's enchantment registry (allowing them to function identically to real enchants). Each custom enchant requires just one singular small class that contains the details about the enchant and any events associated with said enchantment.

If you want to reference a pre-existing addon, a public example addon can be found [Here](https://github.com/MidenTheDev/NouveauEnchantingExampleAddon). This shows the process for creating a custom enchantment and registering it through the addon system. For more information on how to register an enchantment from your own plugin instead of in an addon, see "Registration" below.
## Creating
Creating a custom enchant is the same as in an Addon. First you're going to make a new class that extends the CustomEnchantment interface like so:
```java
public class IceAspectEnchant implements CustomEnchantment {

}
```

Then, you're going to fill out the class with the details the game needs in order to load the enchant properly. Not all of this information is required if you intend for the addon to exclusively use the new system, but if you want the enchant to integrate into the vanilla game (and not be exclusive to the new enchanting system) then you'll need to fill out some of the extra fields:
```java
public class IceAspectEnchant implements CustomEnchantment {

    // ----- Required -----

    @Override
    public String getNamespace() {
        return "myaddon";
    }

    @Override
    public String getId() {
        // The enchant's full key will be myaddon:ice_aspect
        return "ice_aspect";
    }

    @Override
    public Component getDescription() {
        return MiniMessage.miniMessage().deserialize("<aqua>Ice Aspect");
    }

    @Override
    public int getMaxLevel() {
        return 2;
    }

    @Override
    public List<String> getAllowedItems() {
        return List.of("#swords", "#spears", "mace");
    }

    // ----- Optional, for integrating into the vanilla game -----

    @Override
    public List<String> getPrimaryItems() {
        // Only offered on swords and spears by the vanilla enchanting table
        return List.of("#swords", "#spears");
    }

    @Override
    public List<String> getConflicts() {
        return List.of("fire_aspect");
    }

    @Override
    public List<String> getTags() {
        // Found in the same places as normal vanilla enchants like Fire Aspect
        return List.of("non_treasure", "in_enchanting_table", "on_random_loot", "tradeable", "on_mob_spawn_equipment", "on_traded_equipment");
    }

    @Override
    public int getAnvilCost() {
        return 4;
    }

    @Override
    public int getWeight() {
        return 2;
    }

    @Override
    public List<EquipmentSlotGroup> getActiveSlots() {
        return List.of(EquipmentSlotGroup.MAINHAND);
    }
}
```

Then you're done! This enchant can now be applied to tools and items (though it currently does nothing).

To make it available in the Nouveau Enchanting GUI, add it to a material in materials.yml using its full key, for example:
```yaml
PACKED_ICE:
  myaddon:ice_aspect:
    1:
      level-cost: 6
      material-cost: 16
    2:
      level-cost: 10
      material-cost: 32
```
It can also be given with `/ne enchant myaddon:ice_aspect 2`.

## Enchant effects
If your enchant only needs to change something the game already handles, like adding damage or changing an attribute, the easiest way is to give it effects by overriding `getEffects()`. The game applies these by itself wherever the enchant is, so no listeners are needed:
```java
@Override
public List<EnchantmentEffect> getEffects() {
    return List.of(
        // 1 extra damage at level I, and 0.5 more for every level after
        EnchantmentEffect.damage(ValueEffect.add(LevelValue.linear(1, 0.5))),
        // 10% faster attacks per level while held
        EnchantmentEffect.attribute("attack_speed", LevelValue.linear(0.1, 0.1),
                EnchantmentEffect.AttributeOperation.ADD_MULTIPLIED_BASE));
}
```
Effects need `generate-datapack: true` in the server's config.yml (the default). See the [[Advanced Configuration|Advanced-Configuration]] page for every effect that's available.

## Enchant events

The main way to get your custom enchant to do something is to register an event (or several events) that checks for your enchantment and applies new effects or changes the result of said event accordingly. This is supported natively within the plugin, as any Custom Enchants that you register which implement the Listener interface will have their events registered automatically.

To show how this works, I will use the example from above. Just add the Listener interface to the class's list of implements:
```java
public class IceAspectEnchant implements CustomEnchantment, Listener {
    // ... everything from above
}
```

Then add your event handlers just like a normal event class:
```java
@EventHandler(ignoreCancelled = true, priority = EventPriority.MONITOR)
public void onHit(EntityDamageByEntityEvent e) {
    // Works for any mob holding the weapon, not just players
    if (!(e.getDamager() instanceof LivingEntity attacker) || !(e.getEntity() instanceof LivingEntity target)) return;
    // Only melee hits, like Fire Aspect
    if (e.getCause() != EntityDamageEvent.DamageCause.ENTITY_ATTACK && e.getCause() != EntityDamageEvent.DamageCause.ENTITY_SWEEP_ATTACK) return;

    EntityEquipment equipment = attacker.getEquipment();
    if (equipment == null) return;

    // Check if the item has THIS enchantment
    int level = getLevel(equipment.getItemInMainHand());
    if (level <= 0) return;

    // Apply slowness, longer and stronger with higher levels
    target.addPotionEffect(new PotionEffect(PotionEffectType.SLOWNESS, 40 * level, level - 1));
}
```
The `getLevel(ItemStack)` method comes from `CustomEnchantment`, and returns the level of your enchant on the item, or 0 if it doesn't have it.

In the end, your finished class should look like this:
```java
package com.example.myaddon.enchants;

import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.minimessage.MiniMessage;
import org.bukkit.entity.LivingEntity;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.event.entity.EntityDamageByEntityEvent;
import org.bukkit.event.entity.EntityDamageEvent;
import org.bukkit.inventory.EntityEquipment;
import org.bukkit.inventory.EquipmentSlotGroup;
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;
import us.to.midensthings.nouveauEnchanting.addons.CustomEnchantment;

import java.util.List;

/***
 * Slows down whatever the wielder hits, like Fire Aspect but with ice.
 */
public class IceAspectEnchant implements CustomEnchantment, Listener {

    @Override
    public String getNamespace() {
        return "myaddon";
    }

    @Override
    public String getId() {
        return "ice_aspect";
    }

    @Override
    public Component getDescription() {
        return MiniMessage.miniMessage().deserialize("<aqua>Ice Aspect");
    }

    @Override
    public int getMaxLevel() {
        return 2;
    }

    @Override
    public List<String> getAllowedItems() {
        return List.of("#swords", "#spears", "mace");
    }

    @Override
    public List<String> getPrimaryItems() {
        return List.of("#swords", "#spears");
    }

    @Override
    public List<String> getConflicts() {
        return List.of("fire_aspect");
    }

    @Override
    public List<String> getTags() {
        return List.of("non_treasure", "in_enchanting_table", "on_random_loot", "tradeable", "on_mob_spawn_equipment", "on_traded_equipment");
    }

    @Override
    public int getAnvilCost() {
        return 4;
    }

    @Override
    public int getWeight() {
        return 2;
    }

    @Override
    public List<EquipmentSlotGroup> getActiveSlots() {
        return List.of(EquipmentSlotGroup.MAINHAND);
    }

    @EventHandler(ignoreCancelled = true, priority = EventPriority.MONITOR)
    public void onHit(EntityDamageByEntityEvent e) {
        if (!(e.getDamager() instanceof LivingEntity attacker) || !(e.getEntity() instanceof LivingEntity target)) return;
        if (e.getCause() != EntityDamageEvent.DamageCause.ENTITY_ATTACK && e.getCause() != EntityDamageEvent.DamageCause.ENTITY_SWEEP_ATTACK) return;

        EntityEquipment equipment = attacker.getEquipment();
        if (equipment == null) return;

        int level = getLevel(equipment.getItemInMainHand());
        if (level <= 0) return;

        target.addPotionEffect(new PotionEffect(PotionEffectType.SLOWNESS, 40 * level, level - 1));
    }
}
```

## Enchant item data edits
Some enchants need to store extra data on the item they're applied to, for example a counter, or an attribute modifier that isn't covered by effects. To do this, listen to `ItemEnchantEvent` and edit the result, then listen to `ItemDisenchantEvent` and remove the data again when the enchant is taken off:
```java
private final NamespacedKey killsKey = new NamespacedKey("myaddon", "kills");

@EventHandler(ignoreCancelled = true)
public void onEnchant(ItemEnchantEvent event) {
    Enchantment enchantment = getEnchantment();
    if (enchantment == null || !event.getEnchantments().containsKey(enchantment)) return;

    // Start tracking kills when the enchant is first added
    event.getResult().editPersistentDataContainer(pdc -> {
        if (!pdc.has(killsKey)) {
            pdc.set(killsKey, PersistentDataType.INTEGER, 0);
        }
    });
}

@EventHandler(ignoreCancelled = true)
public void onDisenchant(ItemDisenchantEvent event) {
    Enchantment enchantment = getEnchantment();
    if (enchantment == null || !event.getRemovedEnchantments().containsKey(enchantment)) return;

    // Clean up the data when the enchant is removed
    event.getResult().editPersistentDataContainer(pdc -> pdc.remove(killsKey));
}
```
Since these events cover the Nouveau Enchanting GUI, the vanilla enchanting table, anvils, grindstones, and the plugin's commands, this keeps the data in sync no matter how the enchant was added or removed. Keep in mind that items created already enchanted (loot, villager trades, vanilla `/give`) don't fire `ItemEnchantEvent`, so your code shouldn't assume the data is always there.

## Registration (Addon)
To turn your enchant into an addon, you need two more things: a main class, and an `addon.yml` file.

The main class implements `NouveauEnchantingAddon` and returns your enchants from `getEnchantments()`:
```java
package com.example.myaddon;

import com.example.myaddon.enchants.IceAspectEnchant;
import us.to.midensthings.nouveauEnchanting.NouveauEnchanting;
import us.to.midensthings.nouveauEnchanting.addons.CustomEnchantment;
import us.to.midensthings.nouveauEnchanting.addons.NouveauEnchantingAddon;

import java.util.List;

public class MyAddon implements NouveauEnchantingAddon {

    @Override
    public List<CustomEnchantment> getEnchantments() {
        return List.of(new IceAspectEnchant());
    }

    @Override
    public void onEnable(NouveauEnchanting plugin) {
        // Register any extra listeners, commands, etc. here
    }

    @Override
    public void onDisable() {
    }
}
```
Then create an `addon.yml` file in your project's resources folder (so it ends up at the root of the jar):
```yaml
name: MyAddon
main: com.example.myaddon.MyAddon
version: 1.0
depend: []                # plugins the addon needs. It isn't enabled if one is missing
softdepend: []            # plugins the addon can use if they happen to be installed
```
`name` and `main` are required. Build the jar and put it in the `plugins/NouveauEnchanting/addons` folder, then restart the server.

Addons are loaded in two steps, and it's important to understand the difference:
1. **While the server is bootstrapping**, your main class is created and `getEnchantments()` is called so your enchants can be added to the game. No other plugins exist yet at this point, so your main class and your enchant classes **can't use classes from the plugins in `depend` or `softdepend`**, not even as fields or method parameters, or the addon will fail to load.
2. **When Nouveau Enchanting enables**, `onEnable` is called and any of your enchants that implement `Listener` are registered. From here on you can use the plugins in `depend` and `softdepend`, so code that needs them should go in separate classes that you only use from `onEnable`.

If a plugin listed in `depend` isn't installed, the addon won't be enabled and a warning is logged. Its enchants are still registered (so items that have them don't break), they just won't do anything that relies on your code. Effects from `getEffects()` still work, since the game handles those itself.

## Registration (Plugin)
If you need more than an addon can do, you can register custom enchants from a regular Paper plugin instead. Because enchants have to be added to the game before the server finishes starting, this has to happen in a **bootstrapper** that runs before Nouveau Enchanting's.

First, set up your `paper-plugin.yml` so that Nouveau Enchanting is bootstrapped after your plugin, but enabled before it:
```yaml
name: MyPlugin
main: com.example.MyPlugin
bootstrapper: com.example.MyBootstrapper
dependencies:
  bootstrap:
    NouveauEnchanting:
      load: AFTER            # NouveauEnchanting is bootstrapped after this plugin
      join-classpath: true   # lets the bootstrapper use NouveauEnchanting's classes
  server:
    NouveauEnchanting:
      load: BEFORE           # NouveauEnchanting is enabled before this plugin
      required: true
      join-classpath: true
```
Then register your enchants from your bootstrapper with `NouveauEnchantingAPI.registerEnchantment`:
```java
public class MyBootstrapper implements PluginBootstrap {
    // Kept in a static field so the plugin's main class can use the same instance later
    public static final IceAspectEnchant ICE_ASPECT = new IceAspectEnchant();

    @Override
    public void bootstrap(BootstrapContext context) {
        NouveauEnchantingAPI.registerEnchantment(ICE_ASPECT, "MyPlugin");
    }
}
```
If you try to register an enchant after Nouveau Enchanting has already bootstrapped, it will be skipped and a warning will be logged explaining the setup above. You can check `NouveauEnchantingAPI.isAcceptingEnchantments()` first if needed.

Unlike addon enchants, enchants registered from a plugin **aren't registered as listeners automatically**. Register them yourself in your plugin's `onEnable`:
```java
@Override
public void onEnable() {
    getServer().getPluginManager().registerEvents(MyBootstrapper.ICE_ASPECT, this);
}
```
