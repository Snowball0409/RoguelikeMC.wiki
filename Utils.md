# Commands

Upgrade command format:

```markdown
/roguelikemc <player> upgrade <grant|remove|clear> [<upgrade_id>]
```

-   `grant`: Grant an upgrade to the target player.
-   `remove`: Remove an upgrade from the target player.
-   `clear`: Clear all upgrades from the target player. No additional argument is required.
-   `upgrade_id`: An identifier such as `roguelikemc:swift_stride`. Suggestions are provided in game.

Point command format:

```markdown
/roguelikemc <player> point <add|get|remove|set> [<amount>]
```

-   `add`: Add `<amount>` Upgrade Points to the target player.
-   `get`: Show the current Upgrade Points of the target player.
-   `remove`: Remove `<amount>` Upgrade Points from the target player.
-   `set`: Set the target player's Upgrade Points to `<amount>`.
-   `amount`: Must be a positive integer.

Upgrade pool command format:

```markdown
/roguelikemc <player> upgrade_pool <add|get|remove> [<pool_id>]
```
-   `add`: Add an active upgrade pool to the target player.
-   `get`: Show the target player's current active upgrade pools.
-   `remove`: Remove an active upgrade pool from the target player.
-   `pool_id`: A pool identifier such as `roguelikemc:default_pool`.

# Configuration

The common config file is stored at `config/roguelikemc/roguelikemc-common.json`.

Default format:

```json
{
    "enableUpgradeSystem": true,
    "enableKillHostileEntityUpgrade": true,
    "enableAdvancementUpgrade": false,
    "enableLevelUpgrade": false,
    "enableClearInventoryAfterDeath": false,
    "enableClearEquipmentAfterDeath": false,
    "enableDecayInventoryAfterDeath": true,
    "enableDecayEquipmentAfterDeath": true,
    "enableLinearGameStage": true,
    "killHostileEntityRequirement": 10,
    "amountOfLevelUpgrade": 5,
    "amountOfAdvancementUpgrade": 1,
    "decayInventoryPercentage": 0.6,
    "decayItem": "minecraft:rotten_flesh",
    "decayItemAmountMinMax": [1, 3],
    "gameStageEntities": ["minecraft:wither", "minecraft:ender_dragon"],
    "bannedUpgrades": [],
    "gameStageDecayPercentage": 0.9
}
```

Config reference:

-   `enableUpgradeSystem`: Master switch for the upgrade system.
-   `enableKillHostileEntityUpgrade`: Allow Upgrade Points from hostile mob kills.
-   `enableAdvancementUpgrade`: Allow Upgrade Points from advancements.
-   `enableLevelUpgrade`: Allow Upgrade Points from level gain.
-   `enableClearInventoryAfterDeath`: Clear inventory on death. This takes priority over `enableDecayInventoryAfterDeath`.
-   `enableClearEquipmentAfterDeath`: Clear equipment on death. This takes priority over `enableDecayEquipmentAfterDeath`.
-   `enableDecayInventoryAfterDeath`: Decay inventory stacks on death.
-   `enableDecayEquipmentAfterDeath`: Decay equipment on death.
-   `enableLinearGameStage`: Enable boss-based stage progression.

-   `killHostileEntityRequirement`: Number of hostile mob kills required to gain 1 Upgrade Point.
-   `amountOfLevelUpgrade`: Number of levels required to gain 1 Upgrade Point.
-   `amountOfAdvancementUpgrade`: Number of advancements required to gain 1 Upgrade Point.
-   `decayInventoryPercentage`: Chance for each affected stack to decay on death. The same value is also used for equipment decay.
-   `decayItem`: The replacement item used when a stack decays.
-   `decayItemAmountMinMax`: Minimum and maximum replacement amount for a decayed stack.
-   `gameStageEntities`: Ordered list of boss entity IDs used for stage progression.
-   `bannedUpgrades`: Upgrade IDs that should never be rolled.
-   `gameStageDecayPercentage`: Damage reduction applied when attacking a boss that belongs to a later, still-locked stage. For example, `0.9` means 90% of the damage is removed.

# Attributes

RoguelikeMC adds the following custom attributes. You can use them in your datapack or modpack.

| Attribute Name | Base Value | Range | Description |
|----------------|------------|-------|-------------|
|`roguelikemc:experience_gain`| 0.0 | 0.0-100.0 | Grants extra XP when picking up experience orbs. Extra XP = `floor(base_xp * experience_gain)`. |
|`roguelikemc:damage_ratio`| 0.0 | -1.0-100.0 | Modifies damage taken by the player. Final damage = `amount * (1 + damage_ratio)`. |
|`roguelikemc:critical_chance`| 0.0 | 0.0-1.0 | Extra critical hit chance. For example, `0.1` means a 10% extra chance to crit. |
|`roguelikemc:critical_damage`| 0.5 | 0.0-10.0 | Critical damage multiplier bonus. Final critical multiplier = `1 + critical_damage`. |
|`roguelikemc:thorns_damage`| 0.0 | 0.0-10.0 | Reflects incoming damage back to the attacker. Reflected damage = `amount * thorns_damage`. |

# Upgrades Lists

Upgrade rolls always show 3 options. The rarity weights and metadata behave as follows:

1. `tier`: The rarity of the upgrade. Possible values are `common`, `rare`, `epic`, and `legendary`. It affects the roll weight.
    - `common`: 50%
    - `rare`: 30%
    - `epic`: 15%
    - `legendary`: 5%
2. `isPermanent`: Permanent upgrades are kept after death. Non-permanent upgrades are removed on death.
3. `isUnique`: Unique upgrades can only be owned once and will not be rolled again while already owned.

Below is the list of built-in upgrades in RoguelikeMC. Entries that mention kills, attacks, damage taken, trades, mining, or level-ups are typically implemented with the `trigger` action type.
| Name | tier | isPermanent | isUnique | Description |
| ----------------- | --------- | ----------- | -------- | ----------------------------------------------------------------------------- |
| skyborn | legendary | false | true | Allows creative flight, but maximum health is halved |
| undying_will | legendary | false | true | Retain equipment after death |
| one_last_chance | legendary | false | true | One-time Totem of Undying |
| fortune_infused | epic | false | false | Gain Luck 30 min and 10% more experience |
| withering_aura | epic | false | true | Hostile mobs around you are inflicted with Wither |
| hardened_instinct | epic | true | false | Take 1% less damage |
| feather_bound | epic | false | true | Immune to fall damage |
| last_stand | epic | false | true | Gain Regeneration I |
| heavy_appetite | epic | false | true | Gain Saturation, movement speed -50% |
| infernal_strider | epic | false | true | Wear unbreakable binding strong Netherite Boots |
| winged_warrior | epic | false | true | Your chestplate becomes an unbreakable and binding Elytra |
| berserkers_wrath | epic | false | false | Strength +50%, but takes 50% more damage |
| eternal_guardian | epic | false | true | Gain an unbreakable shield |
| desperate_strike | rare | false | true | Decrease Base Attack Damage by 10%, Increase Critical Damage by 60% |
| glass_blade | rare | false | false | Increase Critical Hit Chance by 15%, Take 50% More Damage |
| wind_swiftness | rare | false | true | Gain Speed I |
| precision_chain | rare | false | false | Increase Critical Hit Chance by 3% and Critical Damage by 8% |
| chilling_aura | rare | false | true | Hostile mobs around you are slowed |
| cursed_shield | rare | false | true | Take 10% less damage, but nearby hostile mobs gain speed |
| toxic_presence | rare | false | true | Hostile mobs around you are poisoned |
| pixie_form | rare | false | false | Size halved, movement speed +20%, attack -20% |
| fortunes_favor | rare | true | false | Luck +1 |
| mystic_steed | rare | false | false | Receive a SPECIAL horse |
| turtles_blessing | rare | false | true | Your helmet becomes an unbreakable binding Turtle Helmet |
| titans_bulk | rare | false | false | Size doubled, movement speed -20%, attack +20% |
| stonebound | rare | false | true | Gain Resistance I, but maximum health -1 heart |
| villager_slayer | rare | false | true | Killing villagers drops emeralds, but Iron Golems will permanently be hostile |
| tank_mode | rare | false | true | Gain Resistance II and +2 max health, but cannot wear pants |
| leap_of_faith | common | false | true | Gain Jump Boost |
| swift_stride | common | true | false | Movement Speed +4% |
| enduring_vitality | common | true | false | Maximum Health + 2 |
| blade_dancer | common | true | false | Attack Speed +5% |
| mighty_force | common | true | false | Power +5% |
| adamant_guard | common | true | false | Armor +1 |
| fatal_precision | common | true | false | Increase Critical Damage by 3% |
| sharpened_edge | common | true | false | Increase Critical Hit Chance by 1% |
| wisdoms_bounty | common | true | false | Experience Gain +6% |
| steel_hide | common | true | false | Armor toughness + 0.5 |
| deep_lungs | common | true | false | Breath underwater time + 50% |
| iron_stance | common | true | false | Knockback resistance + 1 |
| nocturnal_sight | common | false | true | Gain night vision |
| brutes_strength | common | false | true | Gain Strength |
| prospectors_luck | common | false | false | Receive some random ores |
| scholars_gift | common | false | false | Receive a Mending book |
| miners_frenzy | common | false | true | Gain Haste |
| gods_fruit | common | false | false | Receive 1 enchanted golden apple |
| golden_harvest | common | false | false | Receive a stack of golden carrots |
| golden_fortune | common | false | false | Receive 16 of golden apple |
| equestrian_gift | common | false | false | Receive a horse |
| feathers_grace | common | false | true | Gain Slow Falling |
| tide_glider | common | true | false | Water movement speed + 33% |
| eternal_companion | common | false | false | Receive a tamed cat |
| predators_momentum | common | false | true | Every 2 kills grant Speed II for 5s, max once per 5s |
| sparring_insight | common | false | true | Each attack on a hostile mob grants 1 experience point |
| adrenaline_dash | common | false | true | Taking damage grants Speed II for 5s, max once per 60s |
| village_haggle | common | false | true | Every 5 trades with villagers/traders grant 1-3 emeralds |
| levelers_echo | common | false | true | Each level gained grants 10 bonus experience points |
| revealing_light | common | false | true | Hostile mobs around you are glowing |
| pioneers_cache | common | false | false | Receive logs, planks, sticks, torches, apples, and bread |
| homestead_flock | common | false | false | Receive 2 each of chickens, pigs, cows, and sheep |
| crimson_reckoning | rare | false | true | Every 3 kills grant Regeneration II for 6s, max once per 8s |
| bloodrush_strike | rare | false | true | Every 3 hits on hostiles grant Strength II for 5s, max once per 20s |
| repercussion_burst | rare | false | true | Every 5 hits taken deal Instant Damage to nearby hostiles |
| ore_roulette | rare | false | true | Mining overworld ores may drop a random ore; placed ores don't count |
| gilded_spoils | rare | false | true | Mining 5 gold ores grants random golden armor; placed ores don't count |
| miasma_ward | rare | false | true | Every 4 hits taken release a Weakness cloud and weaken nearby hostiles, max once per 10s |
| goldfang_hoard | rare | false | true | Zombified Piglins may drop gold blocks, but become hostile |
| voidstone_grudge | rare | false | true | Endermen may drop obsidian, but become hostile |
| enfeebling_aura | rare | false | true | Hostile mobs around you are weakened |
| marksmans_codex | rare | false | false | Receive an enchanted book: Power V, Unbreaking III, Infinity, Punch II, Flame |
| reapers_bounty | epic | false | true | Every 5 kills grant 1 golden apple, max once per 20s |
| merchant_crown | epic | false | true | Every 20 trades grant a diamond and permanently +1 Luck |
| ascendant_tempering | epic | false | true | Every 5 levels grant permanent +0.5 health, attack, and armor |
| witherforged_scrap | epic | true | false | Wither Skeletons may drop Netherite Scrap |
| gravity_snare | epic | false | true | Hostile mobs around you are levitated |
| piglins_favor | epic | false | true | Your helmet becomes an unbreakable, bound Golden Helmet |
| frostsoul_treads | epic | false | true | Your boots become bound Leather Boots, Knockback Resistance +1, Movement Speed +10% |
| emberheart | epic | false | true | Gain Fire Resistance |
| excalibur | legendary | false | true | Receive Excalibur, a stone sword with Netherite-level damage |
| oceans_blessing | legendary | false | true | Gain Conduit Power |
