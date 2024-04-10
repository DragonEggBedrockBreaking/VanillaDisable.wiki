# Dependencies

## General

This mod has no hard dependencies, and will run on its own. However, if you are on Fabric or Quilt, installing [ModMenu](https://modrinth.com/mod/modmenu) will give you a global GUI. Installing [Fabric API](https://modrinth.com/mod/fabric-api) for Fabric or [Quilted Standard Libraries](https://modrinth.com/mod/qsl) for Quilt is also recommended. This mod also has some libraries included in the jar, which leads to the increased file size.

## JiJ

Here are a list of all libraries that are included inside the jar file in the latest release, along with their purpose, license, and links.

- [h2](https://github.com/h2database/h2database) is an SQL database. It is the core system for the command configuration part of the mod. Using an only in-memory database plus memoization using the caffeine lib (details below) allows for the use of an SQL database to not be a serious performance hit, although it's still noticable. This is the easiest way to essentially store tables of data, while accessing quickly by column/row names. It is available under the [MPL 2.0 and EPL 1.0](https://github.com/h2database/h2database/blob/master/LICENSE.txt) licenses.

