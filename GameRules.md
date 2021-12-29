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

## Knockback GameRules

This mod has many gamerules for toggling different types of damage. These gamerules only apply to knockback dealt to players.

<br>

- `knockbackEnabled`: Whether or not knockback is enabled at all.
- `fireballKnockback`: Knockback from big fireballs that are shot by ghasts.
- `witherSkullKnockback`: Knockback from skulls shot by withers.
- `dragonKnockback`: Knockback from the ender dragon.
- `arrowKnockback`: Knockback from arrows, for example from skeletons.
- `tridentKnockback`: Knockback from tridents, for example from drowned.
- `llamaSpitKnockback`: Knockback from llamas spitting at you.
- `shulkerBulletKnockback`: Knockback and the levitation effect from shulker bullets.
- `mobAttackKnockback`: Knockback from mobs attacking you with melee hits, e.g. zombies.
- `playerAttackKnockback`: Knockback from players attacking you with melee hits, e.g. with a sword.
- `knockbackEnchantment`: Any extra knockback from the knockback enchantment.
- `explosionKnockback`: Knockback from explosions (disabling this requires `explosionDamage` to be disabled).