# Dependencies

## General

This mod has no hard dependencies, and will run on its own. However, installing [ModMenu](https://modrinth.com/mod/modmenu) will give you a global GUI and installing [Fabric API](https://modrinth.com/mod/fabric-api) for Fabric or [Quilted Standard Libraries](https://modrinth.com/mod/qsl) for Quilt will remove the requirement to manually enable a resource pack for translatable text. This mod also has a range of libraries included in the jar, which leads to the increased file size.

## JiJ

Here are a list of all libraries that are included inside the jar file in the latest release, along with their purpose, license, and links.

- [fabric-game-rule-api-v1](https://github.com/FabricMC/fabric/tree/1.20.1/fabric-game-rule-api-v1) is a component of the Fabric API that allows for registering GameRules to the game, including automatic addition to the world creation menu. It is available under the [Apache 2.0](https://github.com/FabricMC/fabric/blob/1.20.1/LICENSE) license.
- [fabric-key-binding-api-v1](https://github.com/FabricMC/fabric/tree/1.20.1/fabric-key-binding-api-v1) is a component of the Fabric API that allows for registering hotkeys to the game, including automatic addition to the hotkey config menu. It is available under the [Apache 2.0](https://github.com/FabricMC/fabric/blob/1.20.1/LICENSE) license.
- [CaffeineConfig](https://github.com/FlashyReese/CaffeineConfig) is a mixin plugin which allows the user, or other mods, to toggle mixin packages (groups of java files which edit vanilla code). The uses and interface are described [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/wiki/Mixin-Configuration-File). It is available under the [LGPL-3.0](https://github.com/FlashyReese/CaffeineConfig/blob/main/LICENSE.txt) license.
- [h2](https://github.com/h2database/h2database) is an SQL database. This takes up the most space in the jar by far - multiple megabytes. It is the core system for the command configuration part of the mod. Using an only in-memory database plus memoization using the caffeine lib (details below) allows for the use of an SQL database to not be a serious performance hit, although it's still noticable. This is the easiest way to essentially store tables of data, while accessing quickly by column/row names. It is available under the [MPL 2.0 and EPL 1.0](https://github.com/h2database/h2database/blob/master/LICENSE.txt) licenses.
- [Toml4j](https://github.com/mwanji/toml4j) is a toml library. This allows for the toml configuration used in worldgen gamerules. It is available under the [MIT](https://github.com/mwanji/toml4j/blob/master/LICENSE) license.
