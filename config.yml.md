The plugin's config.yml only has a handful of options which most users can comfortably ignore. Here is an extended description of the config that expands upon the comments in the default config and describes in further detail how to use it.

Most of these options can be reloaded with `/ne reload`. The ones that can't, and need a full server restart instead, are marked below.

# config-version:
The config-version is not something that should at all be edited by 99% of users. It is there so that if, in the future, I ever decide to make changes to the config structure or add more mandatory entries to the config I can have the plugin automatically detect what is missing and update your config file accordingly.

If your config-version doesn't match the one the plugin expects, a warning will be logged when the server starts. Any options that are missing from your config will simply use their default values.

# override-enchanting-table:
By default, this is set to true. While set to true, when a player on your server attempts to open any Enchanting Table it will instead open the custom Enchanting Window. Setting this to false removes this behavior in case you, the server owner, intend to use a different method for accessing the custom enchanting window and want the regular one to remain.

**Requires a restart to change.**

# play-sound-on-enchant
By default, this is set to true. While set to true, the enchanting table sound effect will play when a player successfully enchants an item in the enchanting table. The volume of this sound is tied to the UI slider.

# check-for-updates:
By default, this is set to true. While set to true, the plugin will check Modrinth for a newer release when the server starts, and log a message in the console if one is available.

# replace-enchant-command:
By default, this is set to true. While set to true, the plugin replaces the `/enchant` command (whether it's vanilla's or another plugin's) with its own version. It uses the exact same syntax as vanilla, `/enchant <targets> <enchantment> [level]`, so command blocks and datapacks that use `/enchant` keep working, but it can also add custom enchants and lets addons react to the enchanting (see the `ItemEnchantEvent` on the [[API|API]] page).

The replacement uses the `nouveauenchanting.commands.enchant` permission. If another plugin has already taken `/enchant`, a warning will be logged with the name Nouveau Enchanting's version can be used under instead.

**Requires a restart to change.**

# generate-datapack:
By default, this is set to true. Every time the server starts, the plugin generates a datapack in `plugins/NouveauEnchanting/generated-datapack` that holds the custom enchants from addons and any enchants whose effects you've changed in enchants.yml. This is how custom enchants and [[enchantment effects|Advanced-Configuration]] work.

You should leave this on. The only reason to turn it off is if the server ever fails to start with an error that mentions the pack `NouveauEnchanting/generated`. Setting this to false lets the server start without it, so you can find and fix the effect named in the error. While it's off, custom enchants still exist and can be applied, but none of the effects from enchants.yml or addons are used.

**Requires a restart to change.**

# gui-info:
This section of the config is meant for customizing the appearance of the custom enchanting window to suit your server's needs.

## fill-inventory:
By default, this is set to true. When this is set to true, the custom enchanting window will be automatically filled with the filler item (see below) EXCEPT for the slots in the window which are supposed to hold the item being enchanted, the material the player is enchanting with, the item that holds the level and material cost preview, and the slot that the result item appears in.

## fill-inventory-material:
The item used to fill the empty slots of the window when `fill-inventory` is true. By default this is a black stained glass pane, but it can be any vanilla material, or a custom item using the same format as the materials.yml custom item format:
```yaml
  fill-inventory-material:
    material: blank_item
    custom-material:
      source: "itemsadder"
      namespace: "mynamespace"
```
The filler item's tooltip is hidden, so nothing shows up when players hover over it. This is useful with a custom GUI texture, where you can use an invisible custom item as the filler.

## inventory-name:
This is the name of the inventory that shows in the top left of every inventory window. By default this is set to 'Enchanting Table.' This config option is primarily meant to be used by those who have a custom GUI fontimage they want to use in the enchanting window.

## tool-slot, material-slot, cost-preview-slot, result-slot:
These options all specify which slot in the inventory are to be used for the tool being enchanted, the material the player is enchanting with, the item that shows the level and material cost, and the resulting item after the enchant is applied.

The window has 3 rows of 9 slots, numbered from 0 in the top left to 26 in the bottom right. The defaults (10, 12, 14, and 16) put all four in the middle row.

## cost-preview-item:
This section is here to allow you to customize how the cost preview item shows up in the enchanting gui. By default, you can set the material field to any vanilla material (this defaults to ENCHANTED_BOOK). However, you can also specify a custom item here following the same format as the materials.yml custom item format. For example:
```yaml
  cost-preview-item:
    material: icon_right_blue
    custom-material:
      source: "itemsadder"
      namespace: "_iainternal"
```
This is the setup that I use on my own server, which runs ItemsAdder. This replaces the item with the arrow icon from ItemsAdder.

If you use CraftEngine instead, its arrow icon can be used like this:
```yaml
  cost-preview-item:
    material: next_page_0
    custom-material:
      source: "craftengine"
      namespace: "internal"
```
If the custom item can't be found (or its plugin isn't installed), a warning is logged and the default item is used instead.
