# Client-Side Config

You can configure a few features of the mod in the client side config. It can be opened by installing the [ModMenu mod](https://modrinth.com/mod/modmenu) on Fabric/Quilt (or using Neoforge's inbuilt mod menu), navigating to this mod, and clicking on the configuration button. You can also just edit `.minecraft/config/vanilla_disable.properties`.

## Options

- autoMigration: Until v2.4.1, the mod used a different config system. This mod tries to migrate many features from the old system to the new system. This is only run if a) no config file exists (so don't delete it), and b) if this is not the first time the world is being generated. Disable this if a) you have migrated all of your worlds, or b) if you have not used this mod before.
- worldgenUpdateMessage: When new world generation features are added to the game, they are automatically enabled (vanilla behaviour). If you have disabled at least one worldgen option up to then, you will get a message in chat when updating to a version with new worldgen features, in case you would like to toggle them. This option allows you to disable this chat message.
