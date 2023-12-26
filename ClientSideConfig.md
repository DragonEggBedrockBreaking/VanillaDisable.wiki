# Client-Side Config

You can configure a few features of the mod in the client side config. It can be opened by installing the [ModMenu mod](https://modrinth.com/mod/modmenu) on Fabric/Quilt (or using Neoforge's inbuilt mod menu), navigating to this mod, and clicking on the configuration button. You can also just edit `.minecraft/config/vanilla_disable.properties`.

## Options

- autoMigration: Until v2.4.1, the mod used a different config system. This mod tries to migrate many features from the old system to the new system. This is only run if a) no config file exists (so don't delete it), and b) if this is not the first time the world is being generated. Disable this if a) you have migrated all of your worlds, or b) if you have not used this mod before.
- worldLoadingScreen: This mod allows you to configure worldgen features. Due to when registries are initialised, this cannot be done in the world creation screen. Therefore, you will get a popup screen when generating your world. Disable this if you do not plan to configure worldgen features in new worlds.

