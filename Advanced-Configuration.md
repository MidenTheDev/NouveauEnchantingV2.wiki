# Enchantment Effects (Added in 1.1.0):

Effects are what an enchantment actually *does*. Nouveau Enchanting uses Minecraft's own enchantment effects, so the
game applies them everywhere (enchanting tables, anvils, loot, commands, mob gear) with no plugin code.

You can set effects in three places:

- **`enchants.yml`**: change the effects of vanilla enchants or addon enchants.
- **`.yml` files in the `addons` folder**: give your own custom enchants effects.
- **Java addons**: return them from `CustomEnchantment#getEffects()`.

Effects need `generate-datapack: true` in `config.yml` (the default), and changes need a server restart.

---

## Writing effects

```yaml
sharpness:
  effects:
    mode: add
    knockback:
      - add: {linear: {base: 0.5, per-level: 0.5}}
```

### `mode` (only in `enchants.yml`)

| Mode | What happens to the enchant's existing effects of the kinds you list |
|---|---|
| `replace` (default) | They are replaced by yours. |
| `add` | Yours are added to them. |

- Kinds of effect you don't list are never touched.
- To remove a kind of effect, set it to `false`, e.g. `knockback: false`.
- **Careful with `replace`:** it also removes the existing effect's conditions. For example, replacing Bane of
  Arthropods' `damage` makes it apply to every mob instead of only arthropods. Use `mode: add` to keep them.

### Changing a number

Most effects change a number the game is working out (damage, knockback, durability loss…). Each change is one of:

| Change | What it does | Example |
|---|---|---|
| `add` | Adds to the number. Negative values subtract. | `add: 2` |
| `multiply` | Multiplies the number. | `multiply: 1.5` |
| `set` | Replaces the number. | `set: 0` |
| `remove-binomial` | For whole numbers: each point has this chance (0–1) of being removed. | `remove-binomial: 0.5` |
| `all-of` | Applies several changes, one after another. | see below |

#### Where `all-of` goes

`all-of` takes the place of a single change (`add`, `multiply`, `set`…), and contains a list of changes that are
applied in order, each one working on the result of the one before.

**In an effect that takes a single change** (`crossbow-charge-time`, `trident-spin-attack-strength`), `all-of` is
the only way to use more than one change:

```yaml
quick_charge:                      # the enchant
  effects:                         # its effects
    crossbow-charge-time:          # the kind of effect
      all-of:                      # the one change this effect takes...
        - add: -0.1                # ...which first takes 0.1 seconds off
        - multiply: 0.9            # ...then takes 10% off the result
```

A crossbow normally takes 1.25 seconds to charge, so this gives (1.25 − 0.1) × 0.9 = 1.035 seconds.

**In an effect that takes a list of changes** (`damage`, `knockback`, and most others), `all-of` is one entry in
that list:

```yaml
sharpness:                                          # the enchant
  effects:                                          # its effects
    damage:                                         # the kind of effect
      - all-of:                                     # first entry in the list: one combined change
          - add: {linear: {base: 1, per-level: 0.5}}   # add the level's bonus damage
          - multiply: 1.2                           # then increase the result by 20%
      - add: 1                                      # second entry: a separate change
```

For these effects you rarely need `all-of`, because the entries in the list are already applied one after
another. This does the same as the example above:

```yaml
sharpness:
  effects:
    damage:
      - add: {linear: {base: 1, per-level: 0.5}}
      - multiply: 1.2
      - add: 1
```


### Numbers that depend on the level

Anywhere a number is expected, you can write a plain number or one of these:

| Value | Meaning | Example |
|---|---|---|
| plain number | The same at every level. | `2` |
| `linear` | `base` at level I, plus `per-level` for every level after. | `linear: {base: 1, per-level: 0.5}` |
| `levels-squared` | The level squared, plus the number. | `levels-squared: 1` |
| `clamped` | Another value, kept between `min` and `max`. | `clamped: {value: {linear: {base: 1, per-level: 1}}, min: 0, max: 3}` |
| `fraction` | `numerator` divided by `denominator`. | `fraction: {numerator: 1, denominator: {linear: {base: 2, per-level: 1}}}` |
| `lookup` | One value per level, and `fallback` for higher levels. | `lookup: {values: [1, 3, 7], fallback: 10}` |
| `exponent` | `base` to the power of `power`. Newer Minecraft versions only. | `exponent: {base: 2, power: {linear: {base: 1, per-level: 1}}}` |

`linear: {base: 1, per-level: 0.5}` gives 1 at level I, 1.5 at level II, 2 at level III, and so on.

---

## Combat effects

Each of these takes a **list** of changes.

| Effect | The number it changes | Vanilla example |
|---|---|---|
| `damage` | Bonus damage of attacks made with the item. | Sharpness: `add: {linear: {base: 1, per-level: 0.5}}` |
| `damage-protection` | Protection points of the wearer. Each point reduces damage taken by 4%, up to 20 points (80%). | Protection: `add: {linear: {base: 1, per-level: 1}}` |
| `knockback` | Bonus knockback of attacks. | Knockback, Punch |
| `armor-effectiveness` | How much of the target's armor counts, from 0 (ignored) to 1 (normal). | Breach lowers it |
| `smash-damage-per-fallen-block` | Bonus mace smash damage for every block fallen. | Density |

```yaml
effects:
  damage:
    - add: {linear: {base: 2, per-level: 1}}
  armor-effectiveness:
    - add: -0.1
```

## Durability and experience effects

Each of these takes a **list** of changes.

| Effect | The number it changes | Vanilla example |
|---|---|---|
| `item-damage` | Durability the item loses each time it's used. | Unbreaking: `remove-binomial` with a chance that grows with the level |
| `repair-with-xp` | Durability repaired by collected experience. | Mending: `multiply: 2` (2 durability per XP point) |
| `block-experience` | Experience dropped by blocks mined with the item. | Silk Touch: `set: 0` |
| `mob-experience` | Experience dropped by mobs killed with the item. | Not used by vanilla |

```yaml
effects:
  item-damage:
    - remove-binomial: 0.5     # each point of durability loss has a 50% chance of not happening
```

## Projectile, crossbow and trident effects

| Effect | The number it changes | Written as | Vanilla example |
|---|---|---|---|
| `ammo-use` | How much ammo a shot uses. | list | Infinity: `set: 0` |
| `projectile-count` | How many projectiles are fired. | list | Multishot |
| `projectile-spread` | The spread between projectiles, in degrees. | list | Multishot |
| `projectile-piercing` | How many entities a projectile goes through. | list | Piercing |
| `crossbow-charge-time` | How long a crossbow takes to charge, in seconds. | **single change** | Quick Charge: `add: {linear: {base: -0.25, per-level: -0.25}}` |
| `trident-return-acceleration` | How fast a thrown trident returns. | list | Loyalty |
| `trident-spin-attack-strength` | The strength of a trident's spin attack. | **single change** | Riptide: `add: {linear: {base: 1.5, per-level: 0.75}}` |

`crossbow-charge-time` and `trident-spin-attack-strength` take one change, not a list. Use `all-of` to combine several:

```yaml
effects:
  projectile-count:
    - add: 2
  crossbow-charge-time:
    add: -0.5
```

## Fishing effects

Each of these takes a **list** of changes.

| Effect | The number it changes | Vanilla example |
|---|---|---|
| `fishing-time-reduction` | Seconds taken off the wait for a bite. | Lure |
| `fishing-luck-bonus` | Luck added to fishing loot. | Luck of the Sea |

## Mob drops

| Effect | The number it changes | Vanilla example |
|---|---|---|
| `equipment-drops` | The chance of a mob dropping its equipment. | Looting: `add: {linear: {base: 0.01, per-level: 0.01}}` |

Each change also needs `enchanted`, saying whose item has the enchant: `attacker` or `victim`.

```yaml
effects:
  equipment-drops:
    - enchanted: attacker
      add: 0.05
```

> Looting's extra *item* drops (more rotten flesh, etc.) come from mob loot tables, not from this effect.
> The same is true of Fortune and Silk Touch's block drops, so those can't be changed with effects.

---

## Attributes

`attributes` changes the wearer's [attributes](https://minecraft.wiki/w/Attribute) while the item is in one of the
enchant's `active-slots`. The game adds the change when the item is equipped and removes it when it's taken off.

| Setting | Meaning |
|---|---|
| `attribute` | The attribute's ID, e.g. `movement_speed`, `attack_speed`, `max_health`. Unknown attributes are skipped with a warning. |
| `amount` | A number, or a level-based value. |
| `operation` | How the amount is applied, see below. Defaults to `add_value`. |
| `id` | Optional unique ID for the modifier. One is made from the enchant's name if left out. |

| Operation | Meaning | Example with amount `0.1` |
|---|---|---|
| `add_value` | Adds the amount to the attribute. | +0.1 |
| `add_multiplied_base` | Adds the amount times the base value. Several of these add up. | +10% of the base |
| `add_multiplied_total` | Multiplies the final value by 1 + the amount. Several of these multiply each other. | ×1.1 |

```yaml
effects:
  attributes:
    - attribute: movement_speed
      amount: {linear: {base: 0.1, per-level: 0.1}}   # +10% per level
      operation: add_multiplied_base
    - attribute: max_health
      amount: 2                                        # +1 heart
```

Vanilla enchants that work this way: Efficiency (`mining_efficiency`), Swift Sneak (`sneaking_speed`),
Depth Strider (`water_movement_efficiency`), Respiration (`oxygen_bonus`), Aqua Affinity
(`submerged_mining_speed`), Sweeping Edge (`sweeping_damage_ratio`), Blast Protection
(`explosion_knockback_resistance`) and Fire Protection (`burning_time`).

---

## On/off effects

| Effect | What it does | Vanilla example |
|---|---|---|
| `prevent-equipment-drop` | The item isn't dropped on death. | Curse of Vanishing |
| `prevent-armor-change` | The item can't be taken off once worn. | Curse of Binding |

```yaml
effects:
  prevent-equipment-drop: true
```

Set one to `false` in `enchants.yml` to remove it from an enchant, e.g. to make Curse of Vanishing harmless.

---

## Full examples

**Rebalancing a vanilla enchant (`enchants.yml`):**

```yaml
sharpness:
  effects:
    # replaces Sharpness's normal damage bonus
    damage:
      - add: {linear: {base: 2, per-level: 1}}
```

**A custom enchant with no code (`addons/my_enchants.yml`):**

```yaml
swiftness:
  max-level: 2
  allowed-items: ["#foot_armor"]
  active-slots: [feet]
  effects:
    attributes:
      - attribute: movement_speed
        amount: {linear: {base: 0.1, per-level: 0.1}}
        operation: add_multiplied_base
```

**A Java addon:**

```java
@Override
public List<EnchantmentEffect> getEffects() {
    return List.of(
        EnchantmentEffect.damage(ValueEffect.add(LevelValue.linear(1, 0.5))),
        EnchantmentEffect.attribute("attack_speed", LevelValue.linear(0.1, 0.1),
                EnchantmentEffect.AttributeOperation.ADD_MULTIPLIED_BASE),
        EnchantmentEffect.value(EffectComponent.FISHING_LUCK_BONUS, ValueEffect.add(LevelValue.constant(1))));
}
```

`EnchantmentEffect` has shortcut methods for `damage`, `damageProtection`, `knockback`, `armorEffectiveness`,
`itemDamage`, `equipmentDrops`, `attribute`, `preventEquipmentDrop` and `preventArmorChange`. Every other
number-changing effect uses `EnchantmentEffect.value(EffectComponent.<NAME>, ...)`.

---

## Mistakes and safety

- Anything that isn't written correctly is **skipped with a warning** in the console that names the file, the
  enchant and the entry. The rest of the enchant still loads.
- If the server ever fails to start with an error mentioning the pack `NouveauEnchanting/generated`, set
  `generate-datapack: false` in `config.yml` to start without it, then fix the effect named in the error.

## Not supported yet

Minecraft has more kinds of effect that can't be set yet. Vanilla enchants keep theirs; they just can't be
changed or used by custom enchants for now.

| Effect | What it's for | Used by |
|---|---|---|
| `post-attack` | Does something after a hit (potion effects, fire, explosions, sounds…). | Fire Aspect, Thorns, Channeling, Wind Burst, Bane of Arthropods |
| `post-piercing-attack` | Does something after a piercing (spear) attack. | Lunge |
| `hit-block` | Does something when a projectile hits a block. | Channeling |
| `tick` | Runs every tick while the item is equipped. | Soul Speed (particles) |
| `location-changed` | Runs when the wearer moves to a new block. | Frost Walker, Soul Speed |
| `projectile-spawned` | Does something to a fired projectile. | Flame |
| `damage-immunity` | Makes the wearer immune to some kinds of damage. | Frost Walker |
| `crossbow-charging-sounds`, `trident-sound` | Changes the item's sounds. | Quick Charge, Riptide |
| conditions | "Only if…" rules on an effect, e.g. only against undead. | Smite, Bane of Arthropods, most Protection enchants |
