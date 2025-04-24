# Commands

Upgrade command format as follows:

```markdown
/roguelikemc <player> upgrade <grant|remove|clear> [<upgrade>]
```

-   `grant`: Grant \<upgrade\> to player.
-   `remove`: Remove \<upgrade\> from player.
-   `clear`: Clear all upgrades from player. Without any arguments.
-   `upgrade`: The upgrade you want to grant or remove. You can use the upgrade name in suggestion.

Point command format as follows:

```markdown
/roguelikemc <player> point <add|get|remove|set> [<amount>]
```

-   `add`: Add \<amount\> of upgrade points to player.
-   `get`: Get upgrade points from player. Without any arguments.
-   `remove`: Remove \<amount\> of upgrade points from player.
-   `set`: Set \<amount\> of upgrade points to player.

Upgrade pool command format as follows:

```markdown
/roguelikemc <player> upgrade_pool <add|get|remove> [<pool_id>]
```
-   `add`: Add \<pool_id\> to player.
-   `get`: Get upgrade pool from player. Without any arguments.
-   `remove`: Remove \<pool_id\> from player.

# Configuration

The config file named `roguelikemc-common.json`, format like below:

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

There are the explanation of the config:

-   `enableUpgradeSystem`: Enable the upgrade system. If it not enable, the upgrade system will not work.
-   `enableKillHostileEntityUpgrade`: Enable the upgrade system by **kill hostile entity** method.
-   `enableAdvancementUpgrade`: Enable the upgrade system by **gain advancement** method.
-   `enableLevelUpgrade`: Enable the upgrade system by **level up** method.
-   `enableClearInventoryAfterDeath`: Enable the clear inventory after death. Priority is higher than `enableDecayInventoryAfterDeath`.
-   `enableClearEquipmentAfterDeath`: Enable the clear equipment after death. Priority is higher than `enableDecayEquipmentAfterDeath`, include inventory equipment.
-   `enableDecayInventoryAfterDeath`: Enable the decay inventory after death.
-   `enableDecayEquipmentAfterDeath`: Enable the decay equipment after death, include inventory equipment.
-   `enableLinearGameStage`: Enable the linear game stage.

-   `killHostileEntityRequirement`: The kill hostile entity requirement. Every time you gain upgrade point by kill hostile entity. In this setting, you need to kill 10 hostile entities to gain upgrade point.
-   `amountOfLevelUpgrade`: The amount of level you need to level up to gain upgrade point. In this setting, you need to level up 5 levels to gain upgrade point.
-   `amountOfAdvancementUpgrade`: The amount of advancement you need to gain to gain upgrade point. In this setting, you need to gain 1 advancement to gain upgrade point.
-   `decayInventoryPercentage`: The percentage of decaying after you dead. In this setting, each stack of Inventory has a 60% chance of decaying. Value is also use on equipment decay.
-   `decayItem`: The item you will get after decay.
-   `decayItemAmountMinMax`: The stack amount after decay.
-   `gameStageEntities`: The entities you need to defeat to unlock the next game stage.
-   `bannedUpgrades`: The upgrades you want to ban. You can use the upgrade name in suggestion.
-   `gameStageDecayPercentage`: The percentage of damage decaying before you unlock game stage.

# Attributes

After RoguelikeMC 1.1.0, there are some new attributes added to the game. You can use them in your datapack or modpack.
| Attribute Name | Base Value | Range | Description |
|----------------|------------|-------|-------------|
|`rogueliekmc:experience_gain`| 0 | 0-100 | The experience extra gain percentage from Experience Orb collision. |
|`roguelikemc:damage_ratio`| 0 | 0-100 | The damage extra gain percentage. For example, if `damage_ratio==1`, you will get `amount * (1 + damage_ratio)` damage. |
|`roguelikemc:critical_chance`| 0| 0-1| The critical chance percentage. For example, if `critical_chance==0.1`, you will get 10% chance to deal critical damage. |
|`roguelikemc:critical_damage`| 0.5 | 0-10 | The critical damage extra gain percentage. For example, if `critical_damage==1`, you will get `amount \* (1 + critical_damage)` damage. It affect vanilla critical hit damage, too.|

# Upgrades Lists

The upgrades have the following attributes:

1. `tier`: The tier of the upgrade. The possible values are `common`, `rare`, `epic`, and `legendary`. It affect the rate you draw from upgrade pool.
    - `common`: 50%
    - `rare`: 30%
    - `epic`: 15%
    - `legendary`: 5%
2. `isPermanent`: Whether the upgrade is permanent or not. If it is permanent, the upgrade will be retained even after death. If it is not permanent, the upgrade will be lost after death.
3. `isUnique`: Whether the upgrade is unique or not. If it is unique, you can only have one of this upgrade. If it is not unique, you can have multiple of this upgrade.

Below is the list of upgrades in RoguelikeM default:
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
| tide_glider | common | true | false | Water movement speed + 30% |
| eternal_companion | common | false | false | Receive a tamed cat |
