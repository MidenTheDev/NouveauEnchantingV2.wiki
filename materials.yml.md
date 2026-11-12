Here is a full guide on how to use the materials.yml file to add your own Enchant "recipes." By default, the plugin comes with a filled-out version of the file that contains a recipe for every enchant in the game, but this page will assume that your file is empty.

# Formatting
Lets start by looking at an example of one such recipe, this one sets the material QUARTZ to correspond with the Sharpness enchant:

```yaml
QUARTZ:
  sharpness:
```

We start by making a configuration section with the name of the material we intend to use, in this case, QUARTZ. Then, below that, we specify a new configuration section with the enchant we want to use when trying to enchant with quartz, in this case sharpness.

QUARTZ can be either uppercase or lowercase, it does not matter, but the enchantment should _always_ be lowercase.

Inside the section we made for the enchantment, we are then going to make new sections for every level the enchant can be. Sharpness has a max level of 5, so we will make a section for each level 1-5 like so:

```yaml
QUARTZ:
  sharpness:
    1:
    2:
    3:
    4:
    5:
```

Once these sections for each level is created, we're then going to set a cost in levels and a cost in the amount of the specified material _for each level_.

```yaml
QUARTZ:
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
```

With that, your job is done! Now, when you go in-game and try to enchant something with quartz in the new enchanting gui, it will apply the sharpness enchant and consume the amount of exp and materials that you specified here.

Each time an item goes through the enchanting window, it gains **one** level of the enchant. So a sword with no enchants will be given Sharpness I (costing 4 levels and 8 quartz), and putting that same sword back in will upgrade it to Sharpness II (costing 6 levels and 8 quartz), and so on until it reaches the enchant's max level from enchants.yml.

Make sure you add a cost for **every** level of the enchant. If a level is missing from materials.yml, the enchant can still be applied at that level, but it will cost 0 levels and 0 materials!

**Changes to materials.yml require a full server restart to apply.**

## Multiple enchants for one material
In some cases, you may want to have one material correspond to multiple different enchants. For example, it just makes sense that the Power on bows and Sharpness on swords come from the same material since both do practically the same thing. To accomplish this, all we're going to do is add a second configuration section for the power enchant inside the section for QUARTZ, like so:

```yaml
QUARTZ:
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
  power:
```
And we're going to fill it in just like we did with sharpness:
```yaml
QUARTZ:
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
  power:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
```

Now, if you have quartz in your enchanting table, putting a sword in the tool slot will enchant it with sharpness, and putting a bow in the tool slot will enchant it with power!

It's important to be careful when putting two enchantments that apply to the same tools under the same material. When a material has more than one enchant, the plugin goes down the list in the order you wrote them and picks the **first** enchant that can be put on the tool, isn't already at its max level, and doesn't conflict with an enchant the tool already has.

For example, if you put Mending and Unbreaking both under the same material, players would always get Mending first, and could only get Unbreaking once Mending was already on the item. A harder to notice example would be Sharpness and Efficiency. Both can be applied to axes, so with Sharpness listed first, an axe would have to reach Sharpness V before that material would give it any Efficiency. In almost every case, enchants that can go on the same tools should be on separate materials.

# Custom Enchantments
Custom enchants (from addons, from `.yml` files in the addons folder, or from datapacks) can be given recipes exactly like vanilla enchants. The only difference is that you have to use the enchant's full key, including the part before the colon:
```yaml
PACKED_ICE:
  example-enchants:frost_blade:
    1:
      level-cost: 6
      material-cost: 16
    2:
      level-cost: 10
      material-cost: 32
    3:
      level-cost: 14
      material-cost: 48
```
If you're not sure what an enchant's full key is, you can find it in enchants.yml (custom enchants from addons are added there automatically), or by typing `/ne enchant ` in-game and looking at the suggestions.

If you misspell an enchant, a warning will be logged in the console the first time someone tries to use that material.

# Custom Materials
I mentioned before that you can use custom items from your other plugins as custom enchanting materials. As of right now, this functionality is limited to ItemsAdder and CraftEngine. However, in the future, I intend to support more than just these two plugins, but support for plugins other than ItemsAdder and CraftEngine are low on my priority list.

## ItemsAdder
To add a custom item from ItemsAdder as your enchanting material, you simply replace the vanilla material with your items ID (WITHOUT the namespace!) like so:
```yaml
ruby:
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
```
Here, it is important to make sure that the material's ID is **lowercase**. Next, you're going to create a new configuration section underneath the material ID called custom-material that looks like this:
```yaml
ruby:
  custom-material:
    source: "itemsadder"
    namespace: "tbmcia"
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
```
The "source" field is to specify _which_ plugin the item is coming from, in this case ItemsAdder, and the namespace is the namespace you used when creating the item in ItemsAdder itself. After this step, you're done! Restart your server to apply the changes and you will now be able to use your custom ItemsAdder material as a custom enchanting material.

## CraftEngine
Adding a custom item from CraftEngine as a material follows the exact same format as ItemsAdder above, but you will replace the `source` with CraftEngine like so:
```yaml
topaz:
  custom-material:
    source: "craftengine"
    namespace: "default"
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
    2:
      level-cost: 6
      material-cost: 8
    3:
      level-cost: 6
      material-cost: 12
    4:
      level-cost: 8
      material-cost: 12
    5:
      level-cost: 8
      material-cost: 20
```

# Custom Enchanting Requirements
Some server may want to impose _other_ requirements before the player is allowed to enchant an item, such as in an RPG server where a player has to increase their enchanting skill. Perhaps a player has to be a certain enchanting level before they are allowed to apply Sharpness 5 on their own weapons.

Nouveau Enchanting supports several plugins that allow you to add custom requirements to enchants:

## ServerLevels
**(Introduced version NouveauEnchanting v1.0.1+)**

Using ServerLevels, you can require the player to be a certain minimum level in a specific level system before they are allowed to apply the enchant. The level requirement will appear on the cost preview item, and if the player's level is too low a message will be sent to the player (You can also customize the message you want sent!) Here is an example using sharpness:
```yaml
QUARTZ:
  sharpness:
    1:
      level-cost: 4
      material-cost: 8
      sl-requirements:
        system-name: enchanting
        level: 1
        low-level-msg: "<red>Your enchanting level is too low! Current level: %level%, Required level: 1</red>"
    2:
      level-cost: 6
      material-cost: 8
      sl-requirements:
        system-name: enchanting
        level: 2
    3:
      level-cost: 6
      material-cost: 12
      sl-requirements:
        system-name: enchanting
        level: 3
    4:
      level-cost: 8
      material-cost: 12
      sl-requirements:
        system-name: enchanting
        level: 4
    5:
      level-cost: 8
      material-cost: 20
      sl-requirements:
        system-name: enchanting
        level: 5
```
First, we have to add the `sl-requirements` field, and inside it add the `system-name` option. system-name should be set to the name of the system you want to check the level for exactly as written in your ServerLevels levelsystems.yml. Then, add the `level` option and set it it to the _minimum_ required level to be able to apply the enchant.

At this point, your system is set up and will work just fine. The cost preview item will show a "Requires enchanting level 1" line underneath the material cost, so players know what they need before trying to enchant. However, if you want to customize the message sent to the player when their level is too low, we have to add the `low-level-msg` option. In this message, "%level%" will be replaced by the player's current level. Like all messages in the plugin, this message also uses the MiniMessage format for color and formatting.

If you don't set a `low-level-msg`, the player will be sent "Your enchanting level is too low! Current level: X Required level: Y" instead.

If the `system-name` doesn't match any of your ServerLevels systems, a warning will be logged and players won't be able to apply that enchant level until it's fixed.

In the above configuration, each level of sharpness requires 1 level in the enchanting system. So sharpness level 1 requires enchanting level 1, sharpness level 2 requires enchanting level 2, and so on.