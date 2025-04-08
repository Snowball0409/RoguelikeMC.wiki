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
