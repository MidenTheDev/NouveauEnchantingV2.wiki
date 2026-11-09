# Plugin vs Addon
Nouveau Enchanting provides an API that allows you to access just about all of the plugin's features through your own plugin. However, in most cases, an Addon is likely the best method to add new content to the plugin.

Addons have just as much access to the plugin's API, but are a lot easier to make (not requiring you to learn about paper plugins and bootstrappers). If all you are trying to do is add new custom Enchants, this is the way to go. If your Addon would require you to register your own custom events, commands, mutate other registries, etc, then a side-plugin that uses the plugin's API is required.

# Loading the API
This Wiki documents the API for the CURRENT VERSION ONLY! If you are running an old version of the plugin, some methods, events, or other functions listed here may not work!

## Maven
For maven, first add the Jitpack repository to your repositories if you haven't already:
```xml
<repository>
    <id>midens-repo</id>
    <url>https://midenthedev.github.io/maven/</url>
</repository>
```
And add the following in your dependencies:
```xml
<dependency>
      <groupId>com.github.MidenTheDev</groupId>
      <artifactId>NouveauEnchantingV2</artifactId>
      <version>INSERT-LATEST-RELEASE-TAG</version>
      <scope>provided</scope>
</dependency>
```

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

# Events

## ItemEnchantEvent
The ItemEnchantEvent fires when a player attempts to enchant an item through any handle-able means. This currently includes: NouveauEnchanting's enchanting GUI, the vanilla enchanting table, anvils, and the /ne enchant (or /enchant if using override) command.

This event is NOT covered by natural loot generation (chests, villagers, vanilla /enchant and /give command).

The event is cancelable, and doing so will prevent the player from either removing the finished item from the inventory (NE GUI, anvil) or prevent the item from being enchanted in the first place (command, enchanting table)

The event provides the following methods:

* `getEnchanter()` - Returns the player enchanting the item
* `getItem()` - Returns a copy of the item before it's enchanted.
* `getEnchantments()` - Returns the enchantments the item is gaining (changing the result does NOT change this value)
* `getSource()` - Returns the source of the event (Anvil, Command, NE GUI, Vanilla Enchanting Table)
* `getResult()` - Returns the enchanted item the player will get. It can be edited directly, or replaced with setResult().
* `setResult(ItemStack)` - Sets the item resulting from the enchanting process to the item given.

## ItemDisenchantEvent
The ItemDisenchantEvent is called when a player attempts to remove the enchants from an item from any source. Currently, this ONLY includes the Grindstone and the /ne disenchant command.

This method can be canceled (to prevent the disenchanting) and the result can be edited (to remove data on the item that may be provided by applying a custom enchantment).

The event provides the following methods:

* `getDisenchanter()` - Returns the player removing the enchants.
* `getItem()` - Returns a copy of the item before its enchants are removed (the top item in a grindstone)
* `getRemovedEnchantments()` - Returns the enchantments the item is losing (changing the result does NOT change this value)
* `getSource()` - Returns the source of the event (Command, Grindstone)
* `getResult()` -  Returns the item the player will get after the disenchantment. It can be edited directly, or replaced with setResult().
* `setResult(ItemStack)` - Sets the item resulting from the disenchanting process to the item given.


## PlayerEnchantEvent
The PlayerEnchantEvent fires when a player attempts to enchant using the NEW SYSTEM ONLY! This event does NOT fire when using the vanilla enchanting table OR when using an anvil.

The event inherits from the ItemEnchantEvent (see above), and shares all of its methods, also providing the following new methods:

* `getPlayer()` - Returns the player who was trying to enchant
* `getEnchantment()` - Returns the Enchantment involved in the enchanting
* `getEnchantmentLevel()` - Returns the level of the Enchantment being applied to the item
* `getEnchantMaterial()` - Returns the EnchantMaterial involved in the enchanting process
* `getMaterialCost()` - Returns the amount of the material consumed by enchanting
* `getExpCost()` - returns the amount of exp in levels consumed by enchanting

# Classes
## EnchantMaterial
The EnchantMaterial class represents a material used in an enchanting recipe from the plugin. It contains the vanilla Material, the list of enchantments the material is used for, the name of the material, and the information needed to reconstruct the item if it is a Custom Item provided by a compatible plugin such as ItemsAdder.

This class should NEVER be constructed directly, and should only be returned by other API methods or the Material registry.

## CustomEnchantment

## NouveauEnchantingAddon


# Custom Enchantments
Nouveau Enchanting allows users to easily create their own custom enchantments that are injected into the vanilla game's enchantment registry (allowing them to function identically to real enchants). Each custom enchant requires just one singular small class that contains the details about the enchant and any events associated with said enchantment.

If you want to reference a pre-existing addon, a public example addon can be found [Here](https://github.com/MidenTheDev/NouveauEnchantingExampleAddon). This shows the process for creating a custom enchantment and registering it through the addon system. For more information on how to register an enchantment from your own plugin instead of in an addon, see "Registration" below.
## Creating
Creating a custom enchant is the same as in an Addon. First you're going to make a new class that extends the CustomEnchantment interface like so:
```java
// insert code here
```

Then, you're going to fill out the class with the details the game needs in order to load the enchant properly. Not all of this information is required if you intend for the addon to exclusively use the new system, but if you want the enchant to integrate into the vanilla game (and not be exclusive to the new enchanting system) then you'll need to fill out some of the extra fields:
```java
// insert more code here
```

Then you're done! This enchant can now be applied to tools and items (though it currently does nothing).

## Enchant events

The main way to get your custom enchant to do something is to register an event (or several events) that checks for your enchantment and applies new effects or changes the result of said event accordingly. This is supported natively within the plugin, as any Custom Enchants that you register which implement the Listener interface will have their events registered automatically.

To show how this works, I will use the example from above. Just add the Listener interface to the class's list of implements:
```java
// insert even more code here
```

Then add your event handlers just like a normal event class:
```java
// insert some other code here
```

In the end, your finished class should look like this:
```java
// insert the last bit of code here
```

## Enchant item data edits

**(Coming Soon)**

## Registration (Addon)


## Registration (Plugin)
