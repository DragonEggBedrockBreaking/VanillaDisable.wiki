# Worldgen Config

Once the world has loaded, it is too late to configure worldgen features. However, configuring them before world creation is not good because then the list of features must be hardcoded and cannot be pulled from Minecraft's registries. The solution is simple: Create a file just after world creation has begun, pause worldgen, and prompt the user to configure it.

## GUI

You will be prompted in worldgen with a GUI (that can be disabled in global config through ModMenu) that will lead you to the pre-generated file to configure. I tried adding a proper configuration GUI, but at this early stage in world loading, many things don't work properly. You can then edit the file.

## Server Side

To edit worldgen server side you have two options. a) Generate a world in singleplayer, configure world generation, and copy over `worldSaveFolder/vanilla_disable_worldgen.toml`, or b) Generate the world in the server, configure worldgen, then stop the server, delete all chunks, and start the server. Otherwise, only newly generated chunks will have the new config.

## Options

You can toggle all structures, biomes, and placed features in the game. NOTE: Disabling biomes could potentially cause mod compatibility issues. Do at your own risk, and any such compatibility issues will likely not be fixed, unless they occur even without any configuration being applied. The options are also reflected in the `/locate <structure/biome>` commands.

