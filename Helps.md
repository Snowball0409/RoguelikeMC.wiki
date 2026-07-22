# For Datapack Developers

The RoguelikeMC mod provides a system for creating custom upgrades and upgrade pools. This allows you to create your own upgrades and add them to the game.

Custom upgrade files are loaded from `data/<namespace>/upgrades/` in your datapack.

---

## Creating Custom Upgrades

Example upgrade file `data/example/upgrades/adamant_guard.json`:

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
            "payload": {
                "attribute": "minecraft:generic.armor",
                "amount": 1,
                "operation": "add_value"
            }
        }
    ]
}
```

Upgrade fields:

-   `id`: The path part of the upgrade ID. The final loaded ID becomes `<namespace>:<id>`. It is best to keep this the same as the file name.
-   `name`: The display name shown in game. Built-in upgrades often use translation keys here, but plain text also works.
-   `description`: The tooltip text shown in game.
-   `tier`: The rarity of the upgrade. Possible values are `common`, `rare`, `epic`, and `legendary`.
    -   `common`: 50%
    -   `rare`: 30%
    -   `epic`: 15%
    -   `legendary`: 5%
-   `isPermanent`: Whether the upgrade is permanent or not. If it is permanent, the upgrade will be retained even after death. If it is not permanent, the upgrade will be lost after death.
-   `isUnique`: Whether the upgrade is unique or not. If it is unique, you can only have one of this upgrade. If it is not unique, you can have multiple of this upgrade.
-   `icon`: The icon of the upgrade. It must be a valid resource location.
-   `actions`: A list of actions executed when the upgrade is applied.

New datapacks should use the semantic `type + payload` schema shown above. Legacy `value[]` actions are still accepted for compatibility, but they are no longer the preferred authored format.

The action types are:

-   `attribute`: Modify a player attribute.
    -   Payload fields:
        -   `attribute`: Attribute ID, for example `minecraft:generic.armor`
        -   `amount`: Value to add or multiply
        -   `operation`: `add_value`, `add_multiplied_base`, or `add_multiplied_total`

-   `effect`: Apply a status effect to the player.
    -   Payload fields:
        -   `effect`: Effect ID, for example `minecraft:regeneration`
        -   `duration`: Duration in ticks. Use `-1` to reapply the effect every second.
        -   `amplifier`: Amplifier level, where `0` means Level I

-   `command`: Execute a command as the player.
    -   Payload fields:
        -   `command`: The command to execute
        -   `needsOwner` (optional): If `true` and the command starts with `summon`, the player's UUID will be inserted as the owner where supported

-   `event`: Trigger a special gameplay event on grant / while owned.
    -   Common payload field:
        -   `eventType`: The event to trigger
    -   Supported values:
        -   `allow_creative_flying`
        -   `keep_equipment_after_death`
        -   `one_last_chance`
        -   `set_equipment`
        -   `effect_mobs`
        -   `provoked`
        -   `add_loot_table`

-   `trigger`: Fire nested actions after a gameplay event reaches a progress threshold.
    -   Payload fields:
        -   `eventType` (required): When progress is counted
        -   `count` (required): Progress needed before nested actions fire
        -   `cooldown` (optional, default `0`): Cooldown in ticks after a successful fire
        -   `preventPlaceBreak` (optional, default `false`): Only for `break`. Ignores blocks the player placed (placed matching blocks can also reduce progress)
        -   `conditions` (optional): All listed conditions must match
        -   `actions` (preferred): Nested non-trigger actions to run when the threshold is reached
        -   `action` (legacy): Singular nested action; still accepted and promoted to `actions`
    -   Nested `trigger` actions are not supported.
    -   Supported `eventType` values:
        -   `kill`: Entity kill
        -   `attack`: Player attack hit
        -   `damaged`: Player takes damage
        -   `trade`: Merchant trade
        -   `break`: Block broken
        -   `levelup`: Levels gained (progress accumulates by levels gained)
    -   Supported condition types:
        -   `target_hostile`: Target is a hostile mob (not a player)
        -   `trade_villager`: Trade partner is a villager or wandering trader
        -   `target_block`: Broken block matches exactly one of `block` or `tag` in the condition payload

### Event payload examples

`set_equipment`:

```json
{
    "type": "event",
    "payload": {
        "eventType": "set_equipment",
        "slot": 0,
        "itemNbt": "{components:{\"minecraft:enchantments\":{levels:{\"minecraft:frost_walker\":2,\"minecraft:binding_curse\":1,\"minecraft:protection\":5}},\"minecraft:unbreakable\":{}},count:1,id:\"minecraft:netherite_boots\"}"
    }
}
```

-   `slot` values:
    -   `3`: Helmet
    -   `2`: Chestplate
    -   `1`: Leggings
    -   `0`: Boots
-   `itemNbt`: Item NBT or component string. If it is empty, the slot is treated as blocked.

`effect_mobs`:

```json
{
    "type": "event",
    "payload": {
        "eventType": "effect_mobs",
        "effect": "minecraft:wither",
        "amplifier": 0,
        "radius": 8
    }
}
```

This reapplies the effect to nearby hostile mobs on a regular tick interval.

`add_loot_table`:

```json
{
    "type": "event",
    "payload": {
        "eventType": "add_loot_table",
        "entityType": "minecraft:villager",
        "lootTable": "roguelikemc:villager_slayer"
    }
}
```

`provoked`:

```json
{
    "type": "event",
    "payload": {
        "eventType": "provoked",
        "entityType": "minecraft:iron_golem"
    }
}
```

This causes matching mobs within 16 blocks to target the player.

## Trigger Actions

Examples:

`crimson_reckoning`-style kill trigger:

```json
{
    "type": "trigger",
    "payload": {
        "eventType": "kill",
        "count": 3,
        "cooldown": 160,
        "conditions": [
            {
                "type": "target_hostile",
                "payload": {}
            }
        ],
        "actions": [
            {
                "type": "effect",
                "payload": {
                    "effect": "minecraft:regeneration",
                    "duration": 120,
                    "amplifier": 1
                }
            }
        ]
    }
}
```

`ore_roulette`-style break trigger with a block tag and placed-block filtering:

```json
{
    "type": "trigger",
    "payload": {
        "eventType": "break",
        "count": 1,
        "cooldown": 0,
        "preventPlaceBreak": true,
        "conditions": [
            {
                "type": "target_block",
                "payload": {
                    "tag": "roguelikemc:overworld_ores"
                }
            }
        ],
        "actions": [
            {
                "type": "command",
                "payload": {
                    "command": "loot give @s loot roguelikemc:ore_roulette"
                }
            }
        ]
    }
}
```

Built-in helpers used by some trigger upgrades include:

-   Block tag: `roguelikemc:overworld_ores`
-   Loot tables such as `roguelikemc:ore_roulette`, `roguelikemc:random_gold_armor`, and `roguelikemc:trade_emeralds_1_to_3`

## Creating Custom Upgrade Pools

Custom upgrade pools are loaded from `data/<namespace>/upgrade_pool/`.

Example pool file `data/example/upgrade_pool/default_pool.json`:

```json
{
  "upgrades": [
    "roguelikemc:fortunes_favor",
    "roguelikemc:swift_stride",
    "roguelikemc:enduring_vitality",
    ...
    "roguelikemc:villager_slayer"
  ]
}
```

You can use commands to assign one or more upgrade pools to a player:

-   If the player has active pools, their roll candidates are taken from the combined contents of those pools.
-   If the resolved pool is empty, the game falls back to all loaded upgrades.

The built-in default pool is `roguelikemc:default_pool`.

When using commands, reference pool IDs by file stem. In the current implementation, pool IDs are resolved under the `roguelikemc:` namespace, so a pool file such as `my_pool.json` should be used as `roguelikemc:my_pool`.

If you only want to remove some upgrades from random rolls while keeping them available to commands, editing `default_pool.json` is the easiest approach.

# For Modpack Developers

If you are a modpack developer, you can use the RoguelikeMC mod in any non-commercial modpack. The mod provides a lot of features that can be used to create a unique experience for your players.

Be careful when upgrades reference attributes, effects, entities, or loot from other mods. If you remove a dependency that those upgrades rely on, it can cause errors or broken behavior. Make sure the referenced mods are always included in your modpack.
