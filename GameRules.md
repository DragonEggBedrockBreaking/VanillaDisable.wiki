# GameRules

This mod's features are controlled through the usage of Minecraft gamerules. All features should be disabled/vanilla by default, therefore any vanilla discrepancies are a BUG and MUST be reported.

## Damage gamerules

This mod has many gamerules for toggling different types of damage. Vanilla has `fireDamage` for damage from fire, lava, magma, etc., `drowningDamage` for damage from drowning, `freezingDamage` for damage from freezing from the new 1.17 powdered snow, and `fallDamage` for fall damage. The rest are from this mod. These gamerules only apply to damage dealt to players. All of these are `true` by default.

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

This mod has many gamerules for toggling different types of damage. These gamerules only apply to knockback dealt to players. All of these are `true` by default.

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

## Spawning GameRules

This mod has many gamerules for toggling different mob groups spawning. Vanilla has `doMobSpawning` for toggling all mobs spawning, and `doInsomnia` for phantoms. The rest are from this mod. All of these are `true` by default.

<br>

- `monsterSpawning`: Spawn monsters (hostile mobs).
- `creatureSpawning`: Spawn creatures (animals).
- `ambientSpawning`: Spawn ambient mobs (bats).
- `axolotlSpawning`: Spawn axolotls.
- `glowsquidSpawning`: Spawn glowsquids.
- `waterCreatureSpawning`: Spawn water creatures (dolphins and squids).
- `waterAmbientSpawning`: Spawn ambient water mobs (fish).
- `spawnersEnabled`: Mob spawners being enabled.
- `pigSpawners`: Pig (default) spawners working.
- `caveSpiderSpawners`: Cave spider (mineshaft) spawners working.
- `silverfishSpawners`: Silverfish (stronghold) spawners working.
- `zombieSpawners`: Zombie (dungeon) spawners working.
- `skeletonSpawners`: Skeleton (dungeon) spawners working.
- `blazeSpawners`: Blaze (nether fortress) spawners working.
- `spiderSpawners`: Spider (dungeon) spawners working.
- `magmaCubeSpawners`: Magma cube (bastion) spawners working.
- `spawnEggs`: Spawn eggs working.
- `animalBreeding`: Animals (and also hoglins) being able to be bred.

## Despawning GameRules

This mod has many gamerules for toggling different mob groups despawning, and how far away they can, and will despawn.

<br>

- `minSpawnDistance`: How far away mobs start to spawn (default `24`).
- `monstersDespawn`: Whether or not monsters (hostile mobs) despawn (default `true`).
- `creaturesDespawn`: Whether or not creatures (animals) despawn (default `false`).
- `ambientDespawn`: Whether or not ambient mobs (bats) despawn (default `true`).
- `axolotlsDespawn`: Whether or not axolotls despawn (default `true`).
- `glowsquidsDespawn`: Whether or not glowsquids despawn (default `true`).
- `waterCreaturesDespawn`: Whether or not water creatures (squids and dolphins) despawn (default `true`).
- `waterAmbientDespawn`: Whether or not ambient water mobs (fish) despawn (default `true`).
- `monsterMaxDespawn`: How far away monsters will instantly despawn, if they can (default `128`).
- `creatureMaxDespawn`: How far away creatures will instantly despawn, if they can (default `128`).
- `ambientMaxDespawn`: How far away ambient mobs will instantly despawn, if they can (default `128`).
- `axolotlMaxDespawn`: How far away axolotls will instantly despawn, if they can (default `128`).
- `glowsquidMaxDespawn`: How far away glowsquids will instantly despawn, if they can (default `128`).
- `waterCreatureMaxDespawn`: How far away water creatures will instantly despawn, if they can (default `128`).
- `waterAmbientMaxDespawn`: How far away ambient water mobs will instantly despawn, if they can (default `64`).
- `monsterMinDespawn`: How far away monsters start to despawn, if they can (default `32`).
- `creatureMinDespawn`: How far away creatures start to despawn, if they can (default `32`).
- `ambientMinDespawn`: How far away ambient mobs start to despawn, if they can (default `32`).
- `axolotlMinDespawn`: How far away axolotls start to despawn, if they can (default `32`).
- `glowsquidMinDespawn`: How far away glowsquids start to despawn, if they can (default `32`).
- `waterCreatureMinDespawn`: How far away water creatures start to despawn, if they can (default `32`).
- `waterAmbientMinDespawn`: How far away ambient water mobs start to despawn, if they can (default `32`).
- `itemDespawnTime`: How long it takes for items to despawn, in seconds (default `300`).
- `enderPearlsDespawnOnDeath`: Whether or not ender pearls despawn when a player dies (default `true`).

## Mob Spawning Limit GameRules

This mod has many gamerules for changing how many mobs maximum can spawn (this is called a mob cap).

- `monsterMobCap`: How many monsters can spawn in total, if they can at all (default `70`).
- `creatureMobCap`: How many creatures can spawn in total, if they can at all (default `10`).
- `ambientMobCap`: How many ambient mobs can spawn in total, if they can at all (default `15`).
- `axolotlMobCap`: How many axolotls can spawn in total, if they can at all (default `5`).
- `glowsquidMobCap`: How many glowsquids can spawn in total, if they can at all (default `6`).
- `waterCreatureMobCap`: How many water creatures can spawn in total, if they can at all (default `5`).
- `waterAmbientMobCap`: How many ambient water mobs can spawn in total, if they can at all (default `20`).
- `monsterMaxLightLevel`: The maximum light level at which monsters can spawn, if they can at all (default `0`).