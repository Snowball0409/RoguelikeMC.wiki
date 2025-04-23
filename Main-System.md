# Roguelike Upgrade System

This is the most important feature of the mod. In-game, press `G` to open the following screen:

<img src="https://github.com/user-attachments/assets/171074df-da5f-4831-81b8-f5943b5d3625" width="750"/>

This is the most important feature of the mod. In-game, press G to open the following screen:

You will see three sections:

1. **Temporary Upgrades**: These provide powerful or one-time effects, but all abilities will be lost upon death.
2. **Permanent Upgrades**: These offer upgrades related to attributes and will be retained even after death.
3. **Upgrade Pool**: You can spend Upgrade Points to draw upgrades randomly from the pool.

After obtaining an upgrade from the pool, it will appear in the corresponding upgrade slots on the left side.

The player's Upgrade Points are displayed in the bottom-left corner.
Each draw costs 1 Upgrade Point.

## Upgrade Points

There are some ways to earn upgrade points in the game:

1. **Level Up**: Each _amounts_ you level up, you will receive 1 upgrade point.
2. **Advacement Gain**: Each time you gain an advancement, you will receive 1 upgrade point.
3. **Kill Hostile Mobs**: Each _amounts_ you kill a hostile mob, you will receive 1 upgrade point.
4. **Use Orb of Upgrade Point**: You can use the Orb of Upgrade Point to gain 1 upgrade point.

Orb of Upgrade Point can use by `Right Click` , or `Shift + Right Click` to use whole stack. It don't have recipe or loot now, you can add yourself in datapack.

# Item Decay on Death

According to the config settings, when you die:

1. All your **temporary upgrades** will disappear.
2. Your equipment will either **disappear** or **decay** based on the configured probability.
3. Your game stage will be reset.

In config, the decay settings are as follows:

```json
    "decayInventoryPercentage": 0.6,
    "decayItem": "minecraft:rotten_flesh",
    "decayItemAmountMinMax": [1, 3],
```

In this setting, your item or equipment will have a 60% chance of decaying.

If it does decay, it will be replaced with a rotten flesh item, and the amount will be randomly generated between 1 and 3, upper bound by your Item stack amounts.

# Boss Defeat Progression

You can configure the boss for the game stage through the config, as follows:

```json
"gameStageEntities": [
    "minecraft:wither",
    "minecraft:ender_dragon"
  ]
```

In this setting, you have to defeat the Wither and Ender Dragon in order to unlock the next game stage. You can also set the boss to be a custom entity, such as a custom mob or a boss mob from another mod.

If the boss in front is not defeated, the next entity in the list will decay the damage by decay ration in config. It will show the tips to mention you.

<img src="https://github.com/user-attachments/assets/f0b55b09-85a7-4e4c-9b86-29969ff91868" width="750">
