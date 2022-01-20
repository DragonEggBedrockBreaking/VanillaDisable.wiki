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