# Build System

This mod uses the relatively new Brachyura build system, which is faster, less buggy, and more minecraft-oriented. This build system is currently also being used by a very popular mod called Iris. The way to develop with my mod is simple.

### Prequisites

You only need Java installed. For this mod, Java 17 or newer is required.

### IDE Tasks

To set up Brachyura for your IDE, simply run the following commands.

For IntelliJ IDEA:
```
java -jar brachyura-bootstrap-0.jar idea
```

For NetBeans:
```
java -jar brachyura-bootstrap-0.jar netbeans
```

For Visual Studio Code or Eclipse:
```
java -jar brachyura-bootstrap-0.jar jdt
```

### Other Tasks

Inside IDEs, you are now able to build, run clients, run servers, etc., but it is possible to do those without the use of IDEs. This would be useful for just building the mod, or for running the mod in IDEs that Brachyura doesn’t support. In these cases, use the following commands.

For building:
```
java -jar brachyura-bootstrap-0.jar build
```
Artifacts will be in ‘./build/libs/`.

For running clients/servers:

```
java -jar brachyura-bootstrap-0.jar runMinecraftClient
java -jar brachyura-bootstrap-0.jar runMinecraftServer
```

For publishing the mod to mavens, run:
```
java -jar brachyura-bootstrap-0.jar publish
```
With credentials as environment variables.

Alternatively, for publishing to your computer’s local maven:
```
java -jar brachyura-bootstrap-0.jar publishToMavenLocal
```


# Mappings

This mod currently uses the Yarn mappings. There is currently work being done to convert to the Mojang Official Mappings. The conversion is complete, I am simply waiting for some bug fixes in the build system to make the mod compile. When tested with alternative (worse) build systems, it works, so the only setback is a few minor bugs.
