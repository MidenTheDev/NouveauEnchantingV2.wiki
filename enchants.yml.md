The plugin's enchants.yml file allows you to customize the enchants themselves. You can change an enchant's max level, what items players are allowed to put it on, which enchants it conflicts with, where it can be found naturally, its name, and even what it actually does. Here is an example of a properly configured enchant in the enchants.yml file:

```yaml
sharpness:
  max-level: 5
  allowed-items:
    - "#swords"
    - "#axes"
    - "#spears"
```

Here, you can see we specify the name of the enchant as a configuration section, and inside that section make a list of the items and/or item tags the enchant can be applied on as well as specify the max level, in this case 5.

The plugin already comes with a pre-configured enchants.yml file that copies vanilla behavior. **Every setting is optional.** Anything you leave out (or delete) keeps the enchant's vanilla value, so you only need to write the settings you actually want to change.

As of version 1.1.0, an enchant no longer has to be in enchants.yml to be used in materials.yml. Any enchant in the game, including custom enchants and enchants from datapacks, can be given a recipe in materials.yml.

**Changes to enchants.yml require a full server restart to apply.**

# Enchant names
Vanilla enchants are written using their Minecraft names, like `sharpness`, `fire_aspect`, or `binding_curse`. You can find the full list on the [Minecraft Wiki](https://minecraft.wiki/w/Enchanting#Summary_of_enchantments).

Enchants that don't come from Minecraft are written with their full key, which includes a namespace before the colon, for example `myaddon:frost_blade`. This works for custom enchants from addons, enchants made in the addons folder, and enchants added by other datapacks. If you write the name of an enchant that doesn't exist, a warning will be logged when the server starts and its settings will be ignored.

# Every setting
The default enchants.yml uses Bane of Arthropods as an example of every available setting. Here it is, set to the vanilla values:

```yaml
bane_of_arthropods:
  max-level: 5
  description: "<lang:enchantment.minecraft.bane_of_arthropods>"
  allowed-items:
    - "#swords"
    - "#axes"
    - "#spears"
    - "mace"
  primary-items:
    - "#swords"
  conflicts-with:
    - "sharpness"
    - "smite"
    - "impaling"
    - "breach"
    - "density"
  tags:
    - "in_enchanting_table"
    - "on_random_loot"
    - "tradeable"
  anvil-cost: 2
  weight: 5
  min-cost:
    base: 5
    per-level: 8
  max-cost:
    base: 25
    per-level: 8
  active-slots:
    - mainhand
```
Let's go through each of these one at a time.

## max-level
The highest level the enchant can reach, from 1 to 255. This affects every way of getting the enchant: the enchanting window, anvils, commands, enchanting tables, and loot.

If you raise the max level of an enchant, make sure to add recipes for the new levels in materials.yml so players can actually reach them in the enchanting window.

## description
The name of the enchant shown on items, using the MiniMessage format for colors and formatting. The level (e.g. "V") is added after it automatically, so don't include it yourself.
```yaml
sharpness:
  description: "<red>Sharpness"
```
If you leave this out, the enchant keeps its vanilla name, which is translated into each player's language. If you want to keep translations but change the color, you can use `<lang:key>` to show the vanilla translation:
```yaml
sharpness:
  description: "<red><lang:enchantment.minecraft.sharpness>"
```
If you have a resource pack that adds your own translation keys, you can use `<lang_or:key:'Fallback text'>` to show the fallback text to players who don't have the translation, for example `"<lang_or:myserver.enchant.sharp:'Sharpness'>"`.

## allowed-items
The items the enchant can be put on through the enchanting window, anvils, and commands. This is a list that can contain:
- **Items**, like `"mace"` or `"fishing_rod"`.
- **Item tags**, which start with a `#`, like `"#swords"` or `"#foot_armor"`. A tag is a group of items, and using one saves you from having to list every type of sword yourself. Any vanilla item tag works, and you can find every one on the [Minecraft Wiki](https://minecraft.wiki/w/Item_tag_(Java_Edition)). Tags added by other datapacks work too.

Items and tags without a namespace default to Minecraft's, so `"#swords"` is the same as `"#minecraft:swords"`. To use an item or tag from a datapack, write its full name, for example `"#mypack:magic_weapons"`.

Some useful vanilla tags are `#swords`, `#axes`, `#pickaxes`, `#shovels`, `#hoes`, `#spears`, `#head_armor`, `#chest_armor`, `#leg_armor`, `#foot_armor`, and `#skulls`.

If you misspell an item or tag, a warning will be logged and that entry will be skipped.

## primary-items
The items the enchant can show up on from the **vanilla** enchanting table and random enchanting (like enchanted loot and mob gear). This uses the same format as allowed-items.

This should only contain items that are also in allowed-items. In the example above, Bane of Arthropods can be put on axes with an anvil, but will only ever be offered on swords in a vanilla enchanting table. If an enchant has no primary-items, its allowed-items are used instead.

## conflicts-with
The enchants this one can't be on the same item with. Enchantment tags also work here, for example `"#exclusive_set/damage"`.

Conflicts work both ways, so an enchant listed here also can't be added to items that already have this one. In the example above, you can't put Sharpness on a sword with Bane of Arthropods, and you also can't put Bane of Arthropods on a sword with Sharpness, even though Sharpness's own conflicts list doesn't need to mention it.

## tags
The enchantment tags to add the enchant to. These decide where the enchant can be found naturally:

| Tag | What it does |
|-----|--------------|
| `in_enchanting_table` | Offered by the vanilla enchanting table. primary-items only matters if the enchant is in this tag. |
| `on_random_loot` | Found on loot in chests, fishing, etc. |
| `tradeable` | Sold by librarian villagers. |
| `treasure` | Can't be found in enchanting tables, only in loot and trades (like Mending). |
| `on_mob_spawn_equipment` | Can show up on the gear mobs spawn with. |
| `on_traded_equipment` | Can show up on enchanted gear sold by villagers. |

See the [Minecraft Wiki](https://minecraft.wiki/w/Enchantment_tag_(Java_Edition)) for every tag.

For vanilla enchants, this only **adds** the enchant to the tags you list. It doesn't remove it from tags it's already in. Custom enchants aren't in any tags unless you add them here (or their addon does), so by default they can only be added through the enchanting window, anvils, and commands.

## anvil-cost
How expensive the enchant is to combine in an anvil. The anvil multiplies this by the enchant's level, and halves it when combining enchanted books.

## weight
How likely the enchant is to be picked in random enchanting (the vanilla enchanting table, loot, etc.), from 1 to 1024. Higher is more common. Vanilla uses 10 for common, 5 for uncommon, 2 for rare, and 1 for very rare enchants.

## min-cost and max-cost
The range of enchanting levels each level of the enchant can be picked at in random enchanting. A level's cost is worked out as `base + per-level * (level - 1)`.

With the values in the example above, Bane of Arthropods I can be picked between enchanting levels 5 and 25, Bane of Arthropods II between 13 and 33, and so on. You can set just `base` or just `per-level`, and the other will keep its default.

## active-slots
The equipment slots the item has to be in for the enchant to have an effect. The options are `any`, `mainhand`, `offhand`, `hand` (either hand), `head`, `chest`, `legs`, `feet`, `armor` (any armor slot), `body` (for animal armor), and `saddle`.

For example, if you wanted Sharpness to also work while the sword is in the off hand:
```yaml
sharpness:
  active-slots:
    - hand
```

## effects
Effects change what an enchant actually *does*, like how much damage Sharpness adds or how much Protection protects you. This is a big topic, so it has its own dedicated page: see [[Advanced Configuration|Advanced-Configuration]].

# Custom enchants
Custom enchants from addons can be configured in enchants.yml too, using their full key. You don't need to write them yourself: the first time a custom enchant from an addon loads, its default settings are added to the end of enchants.yml automatically, so you can find them and change whatever you like:
```yaml
# Custom enchant added by MyAddon
myaddon:ice_aspect:
  max-level: 2
  description: "<aqua>Ice Aspect"
  allowed-items:
    - "#swords"
    - "#spears"
    - "mace"
  ...
```
If you remove the addon later, its section will stay in enchants.yml and a warning will be logged on startup letting you know it doesn't exist anymore. You can safely delete the section at that point.

Custom enchants written in `.yml` files in the addons folder aren't added here, since their settings are already in their own file. See the [[Advanced Configuration|Advanced-Configuration]] page for how to make those.
