# For Datapack Developers

The RoguelikeMC mod provides a system for creating custom upgrades and upgrade pools. This allows you to create your own upgrades and add them to the game.

The upgrades are stored in the `roguelikemc/upgrades` folder in your datapack directory. You can create your own upgrades by creating a new `JSON` file in this folder. The file name will be used as the upgrade ID.

---

## Creating Custom Upgrades

The format of upgrade data `adamant_guard.json` like below:

```json
{
    "id": "adamant_guard",
    "name": "Adamant Guard",
    "description": "Armor +1",
    "tier": "common",
    "isPermanent": true,
    "isUnique": false,
    "icon": "roguelikemc:textures/upgrades/adamant_guard.png",
    "actions": [
        {
            "type": "attribute",
            "value": ["minecraft:generic.armor", "1", "add_value"]
        }
    ]
}
```

Every upgrade has the following properties:

-   `id`: The ID of the upgrade. This is used to identify the upgrade in the game. It must be unique and cannot contain spaces or special characters. It suggest to same as your json file name.
-   `name`: The name of the upgrade. This is displayed in the game.
-   `description`: The description of the upgrade. This is displayed in the upgrade tooltip.
-   `tier`: The tier of the upgrade. This is used to determine the rarity of the upgrade. The possible values are `common`, `rare`, `epic`, and `legendary`. It will affect the rate you draw from upgrade pool.
    -   `common`: 50%
    -   `rare`: 30%
    -   `epic`: 15%
    -   `legendary`: 5%
-   `isPermanent`: Whether the upgrade is permanent or not. If it is permanent, the upgrade will be retained even after death. If it is not permanent, the upgrade will be lost after death.
-   `isUnique`: Whether the upgrade is unique or not. If it is unique, you can only have one of this upgrade. If it is not unique, you can have multiple of this upgrade.
-   `icon`: The icon of the upgrade. It must be a valid resource location.
-   `actions`: The actions of the upgrade. This is an array of actions that will be executed when the upgrade is applied. Each action has the following properties:
    -   `type`: The type of the action. The possible values are `attribute`, `effect`, `command`, and `event`. It will affect the action you want to do.
    -   `value`: The value of the action. This is an array of values that will be used by the action. The format of the value depends on the type of the action.

The action types are:

-   `attribute`: This action will modify the player's attributes. The value is an array of three values:
    -   `String attribute_id`: The attribute id, format like `<mod>:<attribute_path>`.
    -   `Double value`: The value to add or multiply.
    -   `String operation`: The operation to perform. The possible values are `add_value`, `add_multiplied_base`, and `add_multiplied_total`.
-   `effect`: This action will apply a potion effect to the player. The value is an array of three values:
    -   `String effect_id`: The ID of the effect. format like `<mod>:<effect_path>`.
    -   `Integer duration`: The duration of the effect in seconds. Use `-1` to set the effect apply every second.
    -   `Integer amplifier`: The amplifier of the effect, `0` for Level I, and so on.
-   `command`: This action will execute a command. The value is an array of one value:
    -   `String command`: The command to execute. The command will be executed as the player who trigger the upgrade.
    -   **You can compat with your datapack to run something special.**
-   `event`: This action will trigger an event. The value is an array of one value:
    -   `String event`: The event to trigger. The possible values are:
        -   `allow_creative_flying`: Allow the player to fly like creative mode.
        -   `keep_equipment_after_death`: Keep the player's equipment after death.
        -   `one_last_chance`: Give the player one-time _undying of totem_ effect.
        -   `set_equipment`: Set the player's equipment.
            -   `Integer slot`: The slot to set. The possible values are:
                -   `3`: Helmet
                -   `2`: Chestplate
                -   `1`: Leggings
                -   `0`: Boots
            -   `String nbtString`: The nbtString of the item. You can use `data` command to get the nbtString of the item. Format like `"{id: 'minecraft:diamond_helmet', Count: 1b, tag: {Enchantments: [{id: 'minecraft:protection', lvl: 1}]}}"`. If the String is empty, mean you want to ban the slot.
            -   Example:
            ```json
            {
                "type": "event",
                "value": [
                    "set_equipment",
                    "0",
                    "{components: {\"minecraft:enchantments\": {levels: {\"minecraft:frost_walker\": 2, \"minecraft:binding_curse\": 1, \"minecraft:protection\": 5}}, \"minecraft:unbreakable\": {}}, count: 1, id: \"minecraft:netherite_boots\"}"
                ]
            }
            ```
        -   `effect_mobs`: The effect will apply on hostile mobs when the player is near. The duration of the effect is fixed to `2` seconds.
            -   `String effect_id`: The ID of the effect. format like `<mod>:<effect_path>`.
            -   `Integer amplifier`: The amplifier of the effect, `0` for Level I, and so on.
            -   `Integer radius`: The radius of the effect. The effect will apply on all hostile mobs in the radius.
            -   Example:
            ```json
            {
                "type": "event",
                "value": ["effect_mobs", "minecraft:wither", "0", "8"]
            }
            ```
        -   `add_loot_table`: The custom loot table will add to specific entity.
            -   `String entity_id`: The ID of the entity. format like `<mod>:<entity_path>`.
            -   `String loot_table_id`: The ID of the loot table. format like `<mod>:<loot_table_path>`.
            -   Example:
            ```json
            {
                "type": "event",
                "value": [
                    "add_loot_table",
                    "minecraft:villager",
                    "roguelikemc:villager_slayer"
                ]
            }
            ```
        -   `provoked`: The player will be provoked by the hostile/passive mobs. The mobs will attack the player when they are near in `8` blocks.
            -   `String entity_id`: The ID of the entity. format like `<mod>:<entity_path>`.
            -   Example:
            ```json
            {
                "type": "event",
                "value": ["provoked", "minecraft:iron_golem"]
            }
            ```

## Creating Custom Upgrade Pools

After 1.2.0 Update, the upgrade pool system is added to the game. You can create your own upgrade pools by creating a new `JSON` file in the `roguelikemc/upgrade_pool` folder in your datapack directory. The file name will be used as the upgrade pool ID.

```json
{
  "upgrades": [
    "roguelikemc:fortunes_favor",
    "roguelikemc:swift_stride",
    "roguelikemc:enduring_vitality",
    ...
    "roguelikemc:villager_slayer"
  ],
}

```

You can use command to set the upgrade pool for the player. The player can only draw upgrades from the specified pool.
You can only modified the default_pool.json to make come upgrade cannot be draw but can grant by command.

# For Modpack Developers

If you are a modpack developer, you can use the RoguelikeMC mod in any non-commercial modpack. The mod provides a lot of features that can be used to create a unique experience for your players.

The only thing you need to be careful is the attribute or effect condition. If you remove the mod that provide the attribute or effect, it maybe cause unexpectedly error. So you need to make sure that the mod is always included in your modpack.
