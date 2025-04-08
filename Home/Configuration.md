# Configuration

The config file named `roguelikemc-common.json`, format like below:

```json
{
    "enableUpgradeSystem": true,
    "enableKillHostileEntityUpgrade": false,
    "enableAdvancementUpgrade": false,
    "enableLevelUpgrade": false,
    "enableClearInventoryAfterDeath": true,
    "enableClearEquipmentAfterDeath": true,
    "enableDecayInventoryAfterDeath": true,
    "enableDecayEquipmentAfterDeath": true,
    "enableLinearGameStage": true,
    "killHostileEntityRequirementMinMax": [10, 30],
    "amountBetweenKillHostileEntityUpgrade": 5,
    "amountOfLevelUpgrade": 5,
    "decayInventoryPercentage": 0.6,
    "decayItem": "minecraft:rotten_flesh",
    "decayItemAmountMinMax": [1, 3],
    "gameStageEntities": ["minecraft:wither", "minecraft:ender_dragon"],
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

-   `killHostileEntityRequirementMinMax` and `amountBetweenKillHostileEntityUpgrade`: The kill hostile entity requirement. Every time you gain upgrade point by kill hostile entity, you need to kill more next time. In this setting, the amount you need to kill to gain points is:
    -   10 (first time)
    -   15 (second time)
    -   20 (third time)
    -   25 (fourth time)
    -   30 (fifth time & after)
-   `amountOfLevelUpgrade`: The amount of level you need to level up to gain upgrade point. In this setting, you need to level up 5 levels to gain upgrade point.
-   `decayInventoryPercentage`: The percentage of decaying after you dead. In this setting, each stack of Inventory has a 60% chance of decaying. Value is also use on equipment decay.
-   `decayItem`: The item you will get after decay.
-   `decayItemAmountMinMax`: The stack amount after decay.
-   `gameStageEntities`: The entities you need to defeat to unlock the next game stage.
-   `gameStageDecayPercentage`: The percentage of damage decaying before you unlock game stage.
