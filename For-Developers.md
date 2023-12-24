# Build System

This mod uses the Gradle build system, like most other Minecraft mods. This mod used to use Brachyura, but switched away due to issues with some dependencies.

### Prequisites

You only need Java installed. For this mod, Java 17 or newer is required.

### Building

Inside IDEs, you are now able to build, run clients, run servers, etc., but it is possible to use commands. Use the following commands.A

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

This mod currently uses Mojang's Official Mappings (mojmap). This is due to the stability of the mappings, and their ability to be used cross-platform. Although they are proprietary, they can be used in mod development. This mod also uses Parchment (mappings only for method parameters and method javadocs), which builds on top of mojmap, which does not have official parameter mappings. This is useful for understanding what vanilla code does.
