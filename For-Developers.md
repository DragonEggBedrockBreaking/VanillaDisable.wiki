# Build System

This mod uses the Gradle build system, like most other Minecraft mods. This mod used to use Brachyura, but switched away due to issues with some dependencies.

### Prequisites

You only need Java installed. For this mod, Java 17 or newer is required.

### Building

Inside IDEs, you are now able to build, run clients, run servers, etc., but it is possible to do those without the use of IDEs. This would be useful for just building the mod, or for running the mod in IDEs that Brachyura doesn’t support. In these cases, use the following commands.

For building:
```
./gradlew build
```
Artifacts will be in `./build/libs/`. Only run in production those that do not end in `-dev` or `-sources`.

For running clients/servers:

```
./gradlew runClient
./gradlew runServer
```

For publishing to your computer’s local maven (for local dependencies):
```
./gradlew publishToMavenLocal
```
Note that this mod can be downloaded to a dev env through the [Modrinth maven](https://docs.modrinth.com/docs/tutorials/maven/).

# Mappings

This mod currently uses Mojang's Official Mappings (mojmap). This is due to the stability of the mappings - yarn mappings often change, therefore porting to new Minecraft versions can be a tedious task, even if there are no logic changes to be completed. With Mojang mappings, existing field/method/class names seldom change. Furthermore, although some parts are not perfectly named, especially to the eyes of a Yarn mapping user, many mappings are clearer than those of Yarn. Many people also argue for the more permissive nature of Yarn's license, but at the end of the day, the use of these mappings neither reduces the open nature of the mod itself, which can continue to be licensed as-is, neither does it reduce the "openness of the experience", since Minecraft itself is proprietary.

This mod also uses Parchment (mappings only for method parameters and method javadocs), which builds on top of mojmap, which does not have official parameter mappings. This is very useful for understanding what vanilla code does.
