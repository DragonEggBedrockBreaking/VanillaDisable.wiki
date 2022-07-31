## What this mod uses

This mod currently uses the Quilt mod loader with mojang mappings. It aims to support the latest stable version (currently 1.19), and may support snapshots on an unreleased branch.

## Why not Fabric

Quilt has many features that build upon Fabric, without breaking compatibility with most Fabric mods. This mod does not yet use any of those Quilt-exclusive features, since projects like QuiltFlower also run on Fabric, however with upcoming technologies like Chasm, this mod will definitely start diverging from Fabric at some point on the future.

## Why not Forge

This mod relies a lot on Mixin, which Fabric and Quilt have better support for. Forge is a heavier modloader, and is more diffiult to work with. Additionally, Brachyura does not yet support Forge, and Gradle is significantly worse to use. Others are free to port my mod to Forge so long as they follow my license. I would prefer if they informed me about it, though.

## Why not older versions

It takes time to develop features for one version, and to test for that version. Porting to multiple versions would mean I would have to port features (can be time consuming, since sometimes not only mappings are changed, but also other code - e.g. the names of the mob groups were changed in 1.13 and again in 1.16). I would also have to test all of those versions, and support all of those versions.

## Why not a Carpet extension

I am aware that Carpet mod exists. I strongly support and enjoy its `/carpet` command system, and use both it and many other Carpet extensions when I play. But, carpet extensions rely on Carpet. This either means using JiJ, which would significantly increase jar size a dependency, most of which the mod doesn't even use, or asking the players to download it, causing inconveniences for those who may've missed the instruction to do so. In both cases, this mod depends on another mod - not a library. It has its own features, which one may not want or use. Furthermore, there are some mods that are incompatible with Carpet, or sometimes become incompatible and fix it. This is extra compatibility that I have to support and deal with, which I do not wish to do. Finally, there are gamerules in this mod for worldgen features - these need to be toggled before initial world generation, which is easy with the new gamerule gui, but is much more difficult and unintuitive with carpet.
