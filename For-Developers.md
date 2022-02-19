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
Artifacts will be in `./build/libs/`.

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

This mod currently uses Mojang's Official Mappings (mojmap). This is due to the stability of the mappings - yarn mappings often change, therefore porting to new Minecraft versions can be a tedious task, even if there are no logic changes to be completed. With Mojang mappings, existing field/method/class names seldom change. Furthermore, although some parts are not perfectly named, especially to the eyes of a Yarn mapping user, many mappings are clearer than those of Yarn. Many people also argue for the more permissive nature of Yarn's license, but at the end of the day, the use of these mappings neither reduces the open nature of the mod itself, which can continue to be licensed as-is, neither does it reduce the "openness of the experience", since Minecraft itself is proprietary.