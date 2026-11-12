# !!! The tags.yml file is no longer used as of version 1.1.0!
As of version 1.1.0, enchants.yml uses Minecraft's own item tags (like `#swords` and `#head_armor`) instead of the tags from tags.yml. Any vanilla item tag, or item tag from a datapack, can be used directly in enchants.yml without having to define it anywhere. See the [[enchants.yml|enchants.yml]] page for details.

# Upgrading from an older version
You don't need to do anything to upgrade! The first time the server starts with version 1.1.0 or newer, the plugin will find your tags.yml file and convert your enchants.yml for you:
- Tags from the old default tags.yml that you **didn't change** are replaced with the matching vanilla tag. For example, `#swords` stays as `#swords` (now Minecraft's sword tag), `#helmets` becomes `#head_armor`, and `#armor` becomes the four armor tags `#head_armor`, `#chest_armor`, `#leg_armor`, and `#foot_armor`.
- Any tag you **created or changed yourself** is replaced with the list of items it contained, so your enchants keep working on exactly the same items as before.

Before making any changes, a copy of your old enchants.yml is saved as `enchants.yml.pre-tags-conversion`, in case the conversion isn't what you wanted. Every change that was made is also listed in the console.

Once it's done, tags.yml is renamed to `tags.yml.old`. Neither of these old files is used anymore, so you can delete them whenever you like.

# The old format
For reference, this is how the tags.yml file used to work in versions before 1.1.0:

The tags.yml file allows you to specify custom item tags to be used in the enchants.yml file. This is done as follows:
```yaml
swords:
  - copper_sword
  - diamond_sword
  - golden_sword
  - iron_sword
  - netherite_sword
  - stone_sword
  - wooden_sword
```
Simply create a list in the file that contains all of the vanilla material names you want to be included in the tag. These material names can be uppercase or lowercase. These materials, however, MUST be in the vanilla game, and cannot be custom items.
