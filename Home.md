Welcome to the NouveauEnchanting wiki!

Nouveau Enchanting is a complete overhaul of Minecraft's enchanting system. Instead of gambling at the enchanting table, players enchant their gear one level at a time using materials and exp. For example, a sword and some nether quartz can be turned into a Sharpness I sword, then put back in with more quartz to upgrade it to Sharpness II, and so on.

On top of that, the plugin lets you change how every vanilla enchant works (what it can go on, its max level, how it's found, and even what it actually does), and create your own custom enchants, either with a simple `.yml` file or with code.

See the Table of Contents on the right side of this page for guides on how to configure each of the plugin's config files, or use the links below.

# Pages
- [[config.yml|config.yml]]: General settings and customizing the enchanting window.
- [[materials.yml|materials.yml]]: Setting which materials apply which enchants, and how much they cost.
- [[enchants.yml|enchants.yml]]: Changing the settings of vanilla and custom enchants.
- [[Advanced Configuration|Advanced-Configuration]]: Changing what enchants actually do with enchantment effects, and making custom enchants without code.
- [[API|API]]: Making addons, custom enchants with code, and using the plugin from your own plugin.
- [[tags.yml|tags.yml]]: The old item tags file, which is no longer used as of 1.1.0.

# Getting Started
Nouveau Enchanting requires a [Paper](https://papermc.io) (or Folia) server running Minecraft 26.1 or newer. To install it, drop the jar into your server's `plugins` folder and start the server.

On the first start, the plugin will create the following files inside the `plugins/NouveauEnchanting` folder:

| File | What it's for |
|------|---------------|
| `config.yml` | General plugin settings and the look of the enchanting window. |
| `materials.yml` | Which materials apply which enchants in the enchanting window, and how much each level costs. Comes with a recipe for every vanilla enchant. |
| `enchants.yml` | Settings for each enchant, like its max level and what items it can go on. Comes set to the vanilla values. |
| `addons/` | Where addon jars and custom enchant `.yml` files go. Comes with a commented-out `example-enchants.yml`. |
| `generated-datapack/` | A datapack the plugin creates on every start to hold custom enchants and changed enchantment effects. You don't need to edit it, it's rebuilt every time. |

**Changes to materials.yml, enchants.yml, and the addons folder require a full server restart to apply.** The `/ne reload` command only reloads config.yml.

## Upgrading from 1.0.x
Version 1.1.0 removed the tags.yml file in favor of Minecraft's own item tags. When you upgrade, the plugin automatically converts your enchants.yml for you, so you don't need to do anything. See the [[tags.yml|tags.yml]] page for details.

# Commands

| Command | Permission | Description |
|---------|------------|-------------|
| /ne **opengui** | nouveauenchanting.commands.gui | Opens the enchanting window for yourself. |
| /ne **opengui** [player] | nouveauenchanting.commands.gui.other | Opens the enchanting window for another player. |
| /ne **enchant** [enchantment] [level] | nouveauenchanting.commands.enchant | Enchants the item you're holding. Works with custom enchants. Level defaults to 1. |
| /ne **disenchant** [enchantment] | nouveauenchanting.commands.disenchant | Removes an enchant from the item you're holding, or every enchant if you don't name one. |
| /ne **reload** | nouveauenchanting.commands.reload | Reloads config.yml. Does **NOT** reload materials.yml or enchants.yml. |
| /**enchant** [targets] [enchantment] [level] | nouveauenchanting.commands.enchant | Replaces the vanilla /enchant command when `replace-enchant-command` is on. Uses the same syntax as vanilla, but also works with custom enchants. |
| /**nedebug matreg** | nouveauenchanting.commands.debug | Lists every registered enchanting material and the enchants it applies, in chat and the console. |

Every `/ne` command also requires the `nouveauenchanting.commands.core` permission. All permissions default to OP only. Regular players don't need any permissions to use the enchanting window through an enchanting table.

`/ne enchant` and `/enchant` follow the same rules as vanilla's `/enchant`: the enchant has to be allowed on the item, the level can't be higher than the enchant's max level, and it can't conflict with an enchant the item already has. Books can be given any enchant.
