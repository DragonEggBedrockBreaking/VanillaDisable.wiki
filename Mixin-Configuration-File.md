## What is this??

[CaffeineConfig](https://github.com/altrisi/CaffeineConfig) is a mod that allows you, or other mods,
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

Super-options supercede sub-options, so this here:
```properties
mixin.worldgen=false
```
...is the same as this here:
```properties
mixin.worldgen=false
mixin.worldgen.biomes=false
```
And in this here:
```properties
mixin.worldgen=false
mixin.worldgen.biomes=true
```
The second line is ignored.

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

You can disable any gamerule category's code. Note that the gamerules will still exist,
they just won't do anything. Below are all options in the latest stable release:

- `mixin.commands`: Gamerules for toggling whether certain commands are enabled.
- `mixin.damage`: Gamerules for toggling whether certain damage types are enabled.
- `mixin.despawning`: Gamerules for toggling whether certain entities can despawn, and how far away.
- `mixin.effects`: Gamerules for toggling whether certain effects are enabled.
- `mixin.enchantments`: Gamerules for toggling whether certain enchantments are enabled.
- `mixin.enchantments.enchantment_conflicts`: Gamerules for toggling whether certain enchantments conflict (e.g. infinity + mending).
- `mixin.fluids`: Gamerules for configuring fluids.
- `mixin.knockback`: Gamerules for toggling whether certain knockback types are enabled.
- `mixin.misc`: Gamerules in the `VanillaDisable Misc` category.
- `mixin.misc.container`: Gamerules for toggling container opening limits.
- `mixin.misc.hunger`: Gamerules for toggling old hunger.
- `mixin.mob`: All other gamerules relating to mobs.
- `mixin.player`: Gamerules for toggling player-related actions.
- `mixin.redstone`: Gamerules for toggline redstone features.
- `mixin.spawn_limits`: Gamerules for changing limitations relating to spawning.
- `mixin.spawning`: Gamerules for toggling whether certain entities can spawn.
- `mixin.worldgen`: Gamerules for toggling whether certain world generation features are enabled.

If you are instead using/testing against the latest commit (i.e. development version), all options can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/trunk/src/main/java/uk/debb/vanilla_disable/mixin_plugins/CaffeineConfigMixinConfigPlugin.java).
