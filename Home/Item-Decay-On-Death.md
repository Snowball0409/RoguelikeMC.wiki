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
