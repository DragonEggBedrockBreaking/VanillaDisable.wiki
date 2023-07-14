## What is this??

[CaffeineMC's Mixin-Config](https://github.com/CaffeineMC/mixin-config) is a mod that allows the user, or other mods, to disable certain features in this mod.

## How and when do I use it?

If you are a mod user, you likely will not need this. This should only be used if you have an incompatibility issue between this and another mod, or a feature is breaking vanilla. If this is the case, and you manually need to disable a set of mixins, please remember to also open an issue report. You can also disable options if they are causing low performance. `mixin.entities.command.spawning` can significantly lower performance, so if you don't configure it, you could consider disabling it.

To use it, please open `.minecraft/config/vanilla-disable-mixin.properties`, and add lines using the following format:
```properties
mixin.option=boolean
```
For example, if I wanted to disable the knockback mixins, I would do:
```properties
mixin.command.entity.knockback=false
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
        "mixin.command.entity.damage": false,
        "mixin.command.entity.knockback": false
    }
}
```

## Categories

Disabling a higher package will disable all subpackages, e.g. disabling `command.entity.breeding` will also disable `command.entity.breeding.tempt_goal`.

## What options can I disable?

You can find a list of all options in [this file](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/trunk/src/main/java/uk/debb/vanilla_disable/mixin_plugin/CaffeineConfigMixinPlugin.java). NOTE: This is the list of options in the latest development branch. If you want options for your version, please use the tags in GitHub Releases to navigate to the file for your version.

## Util mixins

Any options starting with `mixin.util.` are utility mixins necessary for the configuration system. You can disable these, but disabling them also disables all mixins relating to the properties they configure.
