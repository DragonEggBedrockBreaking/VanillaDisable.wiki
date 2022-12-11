## What this mod uses

This mod currently uses the Fabric mod loader with mojang mappings. It aims to support the latest stable version (currently 1.19.3), and may support snapshots on an unreleased branch.

## Why not Quilt

Quilt builds upon Fabric, without breaking compatibility with most Fabric mods. Therefore, this mod can be used on Quilt while still being a fabric mod, as long as the Quilted Fabric API is installed. This mod could not yet make use of any Quilt-exclusive features, since projects like QuiltFlower also run on Fabric, however with upcoming technologies like Chasm, this mod could switch to Quilt in the future. However, some users are unable to use Quilt due to some incompatibilities, which was reported in the short 1.19-1.19.2 test period, so I have switched back.

## Why not Forge

This mod relies a lot on Mixin, which Fabric and Quilt have better support for. Forge is a heavier modloader, and is more diffiult to work with. Additionally, Brachyura does not yet support Forge, and Gradle is significantly worse to use. Others are free to port my mod to Forge so long as they follow my license. I would prefer if they informed me about it, though.

## Why not older versions

It takes time to develop features for one version, and to test for that version. Porting to multiple versions would mean I would have to port features (can be time consuming, since sometimes not only mappings are changed, but also other code - e.g. the names of the mob groups were changed in 1.13 and again in 1.16). I would also have to test all of those versions, and support all of those versions.
