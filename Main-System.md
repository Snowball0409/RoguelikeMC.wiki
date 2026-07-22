# Roguelike Upgrade System

Press `G` in-game to open the upgrade screen:

<img src="https://github.com/user-attachments/assets/171074df-da5f-4831-81b8-f5943b5d3625" width="750"/>

The screen has three main parts:

1. **Temporary Upgrades**: These provide powerful or one-time effects, but all abilities will be lost upon death.
2. **Permanent Upgrades**: These offer upgrades related to attributes and will be retained even after death.
3. **Upgrade Options**: You can spend Upgrade Points to roll upgrade choices from the current pool.

After obtaining an upgrade, it will appear in the corresponding slots on the left side.

The player's Upgrade Points are displayed in the bottom-left corner.
Each roll costs 1 Upgrade Point and shows 3 upgrade options.

Upgrade rolls use the following rarity weights:

- `common`: 50
- `rare`: 30
- `epic`: 15
- `legendary`: 5

Unique upgrades that you already own will not be offered again. When possible, the roll also keeps at least one stackable option in the offered set.

Some upgrades are **trigger-based**. Instead of only applying an effect when granted, they react to gameplay such as kills, attacks, taking damage, trading, mining, or leveling up. Datapack authors can define these with the `trigger` action type.

## Upgrade Points

You can earn Upgrade Points in several ways, depending on the config:

1. **Level Up**: Gain 1 point every `amountOfLevelUpgrade` levels.
2. **Advancement Gain**: Gain 1 point every `amountOfAdvancementUpgrade` advancements.
3. **Kill Hostile Mobs**: Gain 1 point every `killHostileEntityRequirement` hostile mob kills.
4. **Use Orb of Upgrade Point**: You can use the Orb of Upgrade Point to gain 1 upgrade point.

The Orb of Upgrade Point can be used with `Right Click`, or `Shift + Right Click` to consume the whole stack. It does not have a built-in recipe or loot table, so you can add your own through a datapack.

# Item Decay on Death

Depending on the config, when you die:

1. All your **temporary upgrades** will disappear.
2. Your inventory and equipment can either be **cleared** or **decayed**.
3. Your current game stage will be reset.

`enableClearInventoryAfterDeath` takes priority over `enableDecayInventoryAfterDeath`, and `enableClearEquipmentAfterDeath` takes priority over `enableDecayEquipmentAfterDeath`.

The decay settings are controlled by the following config values:

```json
    "decayInventoryPercentage": 0.6,
    "decayItem": "minecraft:rotten_flesh",
    "decayItemAmountMinMax": [1, 3],
```

With this example, each affected stack has a 60% chance to decay. A decayed stack is replaced with `minecraft:rotten_flesh`, and the replacement amount is randomly chosen between 1 and 3, capped by the original stack size.

# Boss Defeat Progression

You can configure the required bosses for each game stage with `gameStageEntities`:

```json
"gameStageEntities": [
    "minecraft:wither",
    "minecraft:ender_dragon"
  ]
```

With this example, players must defeat the Wither first and then the Ender Dragon to advance through the configured stages. You can also use custom entity IDs from other mods.

Before a required boss has been defeated, damage dealt to later-stage bosses is reduced by `gameStageDecayPercentage`. For example, if `gameStageDecayPercentage` is `0.9`, then 90% of the damage is removed and only 10% goes through.

The mod also sends an in-game hint so the player knows which boss must be defeated next.

<img src="https://github.com/user-attachments/assets/f0b55b09-85a7-4e4c-9b86-29969ff91868" width="750">
