## What is this??

[CaffeineMC's Mixin-Config](https://github.com/CaffeineMC/mixin-config) is a mod that allows you, or other mods,
to disable certain features in this mod.

## How and when do I use it?

If you are a mod user, you likely will not need this. This should only be used if you have an incompatibility
issue between this and another mod, or a feature is breaking vanilla. If this is the case, and you manually need
to disable a category, please remember to also open an issue report.

To use it, please open `.minecraft/config/vanilla-disable-mixin.properties`, and add lines using the following format:
```properties
mixin.option=boolean
```
For example, if I wanted to disable the knockback mixins, I would do:
```properties
mixin.knockback=false
```

## How do I use this inside my mod?

To disable my mod's feature(s) inside your own mod, put the following in your `fabric.mod.json`:
```json
"custom": {
    "vanilla_disable:options": {
        "mixin.option": boolean,
        "mixin.anotherOption": boolean
    }
}
```
For example, for knockback and damage, it would be:
```json
"custom": {
    "vanilla_disable:options": {
        "mixin.damage": false,
        "mixin.knockback": false
    }
}
```

## What options can I disable?

You can disable any gamerule category's code, and stop the gamerules from being registered.
Below are all options in the latest stable release:

- `mixin.advancement`: Gamerules for toggling all advancements.
- `mixin.ai`: Gamerules for toggling the AI of different mobs.
- `mixin.arrow`: Gamerules for toggling different types of arrow variants.
- `mixin.blocks`: Gamerules for toggling various properties of most blocks.
- `mixin.commands`: Gamerules for toggling whether certain commands are enabled.
- `mixin.damage`: Gamerules for toggling whether certain damage types are enabled.
- `mixin.death`: Gamerules for toggling whether certain damage types can kill the player.
- `mixin.despawning`: Gamerules for toggling whether certain entities can despawn, and how far away.
- `mixin.dispenser`: Gamerules for toggline different special behaviours of dispensers.
- `mixin.effects`: Gamerules for toggling whether certain effects are enabled.
- `mixin.enchantments`: Gamerules for toggling whether certain enchantments are enabled.
- `mixin.entity`: Gamerules for toggling whether certain entities' features are enabled.
- `mixin.fluids`: Gamerules for configuring fluids' properties.
- `mixin.food`: Gamerules for editing the effects of eating foods, and how they are eaten.
- `mixin.items`: Gamerules for toggling the ability to use many items.
- `mixin.knockback`: Gamerules for toggling whether certain knockback types are enabled.
- `mixin.misc`: Miscellaneous gamerules.
- `mixin.mobs`: Gamerules for toggling different features related to mobs, not covered by other categories.
- `mixin.mob_toggles`: Gamerules for toggling whether different mobs can exist.
- `mixin.player`: Gamerules for toggling player-related actions.
- `mixin.potions`: Gamerules for toggling all of the types of potions.
- `mixin.redstone`: Gamerules for toggline redstone features.
- `mixin.spawn_limits`: Gamerules for changing limitations relating to spawning.
- `mixin.spawning`: Gamerules for toggling whether certain entities can spawn.
- `mixin.stats`: Gamerules for toggling different types of player statistics.
- `mixin.worldgen`: Gamerules for toggling whether certain world features, structures, or biomes are enabled.

If you are instead using/testing against the latest commit (i.e. development version), all options can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/trunk/src/main/java/uk/debb/vanilla_disable/mixin_plugins/CaffeineConfigMixinConfigPlugin.java).
