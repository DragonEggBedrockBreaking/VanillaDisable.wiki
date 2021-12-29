# GameRules

This mod's features are controlled through the usage of Minecraft gamerules. All features should be disabled/vanilla by default, therefore any vanilla discrepancies are a BUG and MUST be reported.

## Damage gamerules

This mod has many gamerules for toggling different types of damage. Vanilla has `fireDamage` for damage from fire, lava, magma, etc., `drowningDamage` for damage from drowning, `freezingDamage` for damage from freezing from the new 1.17 powdered snow, and `fallDamage` for fall damage. The rest are from this mod. These gamerules only apply to damage dealt to players
<br>
- `damageEnabled`: Whether or not damage is enabled at all.
- `projectileDamage`: Damage from projectiles, like arrows from bows.
- `explosionDamage`: Damage from explosions, like tnt, end crystals, and beds in the nether.
- `fallingBlockDamage`: Damage from falling blocks, like sand and gravel.
- `voidDamage`: Damage from the void. This also toggles the `/kill` command.
- `magicDamage`: Damage from magic, like instant damage and poison potions.
- `creativePlayerDamage`: Damage from players in creative mode.
- `lightningDamage`: Damage from lightning (not from the fire it places).
- `wallDamage`: Damage from being crushed inside a wall.
- `crammingDamage`: Damage from being crammed by entities - usually 24 or more, although this is changeable.
- `starvationDamage`: Damage from being starved - only applies to normal mode and hard mode.
- `cactusDamage`: Damage from cacti.
- `flyIntoWallDamage`: Damage from flying into a wall with an elytra.
- `witherDamage`: Damage directly from withers and wither roses. Wither skulls damage through `projectileDamage`.
- `anvilDamage`: Damage from anvils falling on a player.
- `dragonDamage`: Damage from a dragon's breath area effect cloud.
- `sweetBerryBushDamage`: Damage from sweet berry bushes.
- `fallingStalactiteDamage`: Damage from falling stalactites.