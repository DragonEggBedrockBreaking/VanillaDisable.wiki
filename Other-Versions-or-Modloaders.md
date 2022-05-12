## What this mod uses

This mod currently uses the Fabric mod loader with mojang mappings. It aims to support the latest stable version (currently 1.18.2), and may support snapshots on an unreleased branch.

## Why not Forge

This mod relies a lot on Mixin, which Fabric has better support for. Forge is a heavier modloader, and is more diffiult to work with. Yarn mappings are not available on forge - I would have to use either the badly licensed MCP mappings, or the badly made official "Mojmap" mappings. Furthermore, Brachyura does not yet support Forge, and Gradle is significantly worse to use. Others are free to port my mod to Forge so long as they follow my license. I would prefer if they informed me about it, either when they started making it, or after they released it.

## Why not older versions

Yes, I can use fabric for 1.14+, and legacy fabric for older versions. But, it takes time to develop features for one version, and to test for that version. Porting to multiple versions would mean I would have to port features (can be time consuming, since sometimes not only mappings are changed, but also other code - e.g. the names of the mob groups were changed in 1.13 and again in 1.16). I would also have to test all of those versions, and support all of those versions.

## What about Quilt

There is a branch on the github repository that ports the mod to quilt. Currently, the fabric releases support both fabric and quilt. If you use it on fabric, you will get messages warning you of its deprecation (these do not occur if you use the mod on quilt). In 1.19, the mod will only get a release for quilt. The only reason the 1.19 snapshot branch is not on quilt is that qsl is not on quilt.

## Why not a Carpet extension

I am aware that Carpet mod exists. I strongly support and enjoy its `/carpet` command system, and use both it and many other Carpet extensions when I play. But, carpet extensions rely on Carpet. This either means using JiJ, which would significantly increase jar size a dependency, most of which the mod doesn't even use, or asking the players to download it, causing inconveniences for those who may've missed the instruction to do so. In both cases, this mod depends on another mod - not a library. It has its own features, which one may not want or use. It is, in my opinion, unnecessary fluff, for a mod that already has an extremely large number of gamerules. Furthermore, there are some mods that are incompatible with Carpet, or sometimes become incompatible and fix it. This is extra compatibility that I have to support and deal with, which I do not wish to do. Finally, there are gamerules in this mod for worldgen features - these need to be toggled before initial world generation, which is easy with the new gamerule gui, but is more difficult (not impossible) with carpet, in short requiring them to be set in another world, then copied over through a text file.