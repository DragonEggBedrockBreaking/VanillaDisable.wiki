# GameRules

This mod's features are controlled through the usage of Minecraft gamerules. All features should be disabled/vanilla by default, therefore any vanilla discrepancies are a BUG and MUST be reported. This mod currently adds 335 new gamerules.

## Damage GameRules

This mod has many gamerules for toggling different types of damage. Vanilla has `fireDamage` for damage from fire, lava, magma, etc., `drowningDamage` for damage from drowning, `freezingDamage` for damage from freezing from the new 1.17 powdered snow, and `fallDamage` for fall damage. The rest are from this mod. These gamerules only apply to damage dealt to players. All of these are `true` by default.

<br>

- The source code for the following rules is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/damage/MixinPlayer.java).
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

- The source code for the following rules is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/knockback/MixinLivingEntity.java).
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
- The code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/knockback/MixinServerGamePacketListenerImpl.java).
- `explosionKnockback`: Knockback from explosions (disabling this requires `explosionDamage` to be disabled).

## Spawning GameRules

This mod has many gamerules for toggling different mob groups spawning. Vanilla has `doMobSpawning` for toggling all mobs spawning, and `doInsomnia` for phantoms. The rest are from this mod. All of these are `true` by default.

<br>

- The source code for the following rules is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/spawning/MixinNaturalSpawner.java).
- `monsterSpawning`: Spawn monsters (hostile mobs).
- `creatureSpawning`: Spawn creatures (animals).
- `ambientSpawning`: Spawn ambient mobs (bats).
- `axolotlSpawning`: Spawn axolotls.
- `glowsquidSpawning`: Spawn glowsquids.
- `waterCreatureSpawning`: Spawn water creatures (dolphins and squids).
- `waterAmbientSpawning`: Spawn ambient water mobs (fish).
- The source code for the following rules is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/spawning/MixinBaseSpawner.java)
- `spawnersEnabled`: Mob spawners being enabled.
- `pigSpawners`: Pig (default) spawners working.
- `caveSpiderSpawners`: Cave spider (mineshaft) spawners working.
- `silverfishSpawners`: Silverfish (stronghold) spawners working.
- `zombieSpawners`: Zombie (dungeon) spawners working.
- `skeletonSpawners`: Skeleton (dungeon) spawners working.
- `blazeSpawners`: Blaze (nether fortress) spawners working.
- `spiderSpawners`: Spider (dungeon) spawners working.
- `magmaCubeSpawners`: Magma cube (bastion) spawners working.
- The source code for the following rule is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/spawning/MixinEntityType.java).
- `spawnEggs`: Spawn eggs working.
- The source code for the following rule is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/spawning/MixinBreedGoal.java)
- `animalBreeding`: Animals (and also hoglins and villagers) being able to be bred.

## Despawning GameRules

This mod has many gamerules for toggling different mob groups despawning, and how far away they can, and will despawn.

<br>

- The source code for the following rule is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/despawning/MixinNaturalSpawner.java).
- `minSpawnDistance`: How far away mobs start to spawn (default `24`).
- The two files of source code for the following rules are [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/despawning/MixinMob.java) and [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/despawning/MixinMobCategory.java).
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
- The source code for the following rule is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/despawning/MixinItemEntity.java)
- `itemDespawnTime`: How long it takes for items to despawn, in seconds (default `300`).
- The source code for the following rule is [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/despawning/MixinThrownEnderpearl.java).
- `enderPearlsDespawnOnDeath`: Whether or not ender pearls despawn when a player dies (default `true`).

## Mob Spawning Limit GameRules

This mod has many gamerules for changing how many mobs maximum can spawn (this is called a mob cap).

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/spawn_limits/MixinMobCategory.java).
- `monsterMobCap`: How many monsters can spawn in total, if they can at all (default `70`).
- `creatureMobCap`: How many creatures can spawn in total, if they can at all (default `10`).
- `ambientMobCap`: How many ambient mobs can spawn in total, if they can at all (default `15`).
- `axolotlMobCap`: How many axolotls can spawn in total, if they can at all (default `5`).
- `glowsquidMobCap`: How many glowsquids can spawn in total, if they can at all (default `6`).
- `waterCreatureMobCap`: How many water creatures can spawn in total, if they can at all (default `5`).
- `waterAmbientMobCap`: How many ambient water mobs can spawn in total, if they can at all (default `20`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/spawn_limits/MixinMonster.java).
- `monsterMaxLightLevel`: The maximum light level at which monsters can spawn, if they can at all (default `0`).

## Command GameRules

This mod has gamerules for toggling each vanilla command, except for `/gamerule` itself. All commands are enabled by default. Commands that only work on dedicated servers can only be toggled on dedicated servers - the gamerules for those commands (which are labelled as such) will do nothing in singleplayer.

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/commands/MixinCommands.java).
- `commandsEnabled`: Toggle whether commands are enabled
- `advancementCommand`: Toggle whether the `/advancement` command works
- `attributeCommand`: Toggle whether the `/attribute` command works
- `bossBarCommand`: Toggle whether the `/bossbar` command works
- `chaseCommand`: Toggle whether the `/chase` command works
- `clearCommand`: Toggle whether the `/clear` command works
- `cloneCommand`: Toggle whether the `/clone` command works
- `datapackCommand`: Toggle whether the `/datapack` command works
- `dataCommand`: Toggle whether the `/data` command works
- `difficultyCommand`: Toggle whether the `/difficulty` command works
- `effectCommand`: Toggle whether the `/effect` command works
- `enchantCommand`: Toggle whether the `/enchant` command works
- `executeCommand`: Toggle whether the `/execute` command works
- `experienceCommand`: Toggle whether the `/experience` command works
- `fillCommand`: Toggle whether the `/fill` command works
- `forceLoadCommand`: Toggle whether the `/forceload` command works
- `functionCommand`: Toggle whether the `/function` command works
- `gameModeCommand`: Toggle whether the `/gamemode` command works
- `giveCommand`: Toggle whether the `/give` command works
- `helpCommand`: Toggle whether the `/help` command works
- `itemCommand`: Toggle whether the `/item` command works
- `jfrCommand`: Toggle whether the `/jfr` command works
- `kickCommand`: Toggle whether the `/kick` command works
- `killCommand`: Toggle whether the `/kill` command works
- `listCommand`: Toggle whether the `/list` command works
- `locateCommand`: Toggle whether the `/locate` command works
- `lootCommand`: Toggle whether the `/loot` command works
- `meCommand`: Toggle whether the `/me` command works
- `messageCommand`: Toggle whether the `/msg` command works
- `particleCommand`: Toggle whether the `/particle` command works
- `placeCommand`: Toggle whether the `/place` command works
- `playSoundCommand`: Toggle whether the `/playsound` command works
- `publishCommand`: Toggle whether the `/publish` command works
- `raidCommand`: Toggle whether the `/raid` command works
- `recipeCommand`: Toggle whether the `/recipe` command works
- `reloadCommand`: Toggle whether the `/reload` command works
- `resetChunksCommand`: Toggle whether the `/resetchunks` command works
- `sayCommand`: Toggle whether the `/say` command works
- `scheduleCommand`: Toggle whether the `/schedule` command works
- `scoreboardCommand`: Toggle whether the `/scoreboard` command works
- `seedCommand`: Toggle whether the `/seed` command works
- `setBlockCommand`: Toggle whether the `/setblock` command works
- `setWorldSpawnCommand`: Toggle whether the `/setworldspawn` command works
- `spawnPointCommand`: Toggle whether the `/spawnpoint` command works
- `spectateCommand`: Toggle whether the `/spectate` command works
- `spreadPlayersCommand`: Toggle whether the `/spreadplayers` command works
- `stopSoundCommand`: Toggle whether the `/stopsound` command works
- `summonCommand`: Toggle whether the `/summon` command works
- `tagCommand`: Toggle whether the `/tag` command works
- `teamCommand`: Toggle whether the `/team` command works
- `teamMsgCommand`: Toggle whether the `/teams` command works
- `teleportCommand`: Toggle whether the `/teleport` command works
- `tellRawCommand`: Toggle whether the `/tellraw` command works
- `timeCommand`: Toggle whether the `/time` command works
- `titleCommand`: Toggle whether the `/title` command works
- `triggerCommand`: Toggle whether the `/trigger` command works
- `weatherCommand`: Toggle whether the `/weather` command works
- `worldBorderCommand`: Toggle whether the `/worldborder` command works

<br> **The following commands only work on dedicated servers:** <br>

- `banDedicatedCommand`: Toggle whether the `/ban` command works on dedicated servers
- `banIpDedicatedCommand`: Toggle whether the `/ban-ip` command works on dedicated servers
- `banListDedicatedCommand`: Toggle whether the `/banlist` command works on dedicated servers
- `deOpDedicatedCommand`: Toggle whether the `/deop` command works on dedicated servers
- `opDedicatedCommand`: Toggle whether the `/op` command works on dedicated servers
- `pardonDedicatedCommand`: Togglethe `/pardon` command works on dedicated servers
- `pardonIpDedicatedCommand`: Toggle whether the `/pardon-ip` command works on dedicated servers
- `perfDedicatedCommand`: Toggle whether the `/perf` command works on dedicated servers
- `saveAllDedicatedCommand`: Toggle whether the `/save-all` command works on dedicated servers
- `saveOffDedicatedCommand`: Toggle whether the `/save-off` command works on dedicated servers
- `saveOnDedicatedCommand`: Toggle whether the `/save-on` command works on dedicated servers
- `setIdleTimeoutDedicatedCommand`: Toggle whether the `/setidletimeout` command works on dedicated servers
- `stopDedicatedCommand`: Toggle whether the `/stop` command works on dedicated servers
- `whitelistDedicatedCommand`: Toggle whether the `/whitelist` command works on dedicated servers

## Fluid GameRules

This mod has many gamerules for changing different properties of vanilla fluids.

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/fluids/MixinWaterFluid.java).
- `waterReachesFar`: Whether or not water can reach up to 8 blocks, or only up to 4 (default `true`).
- `waterFlowSpeed`: The speed at which water can flow (default `5`).
- `infiniteWater`: Whether or not water can be made into an infinite source (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/fluids/MixinLavaFluid.java).
- `lavaReachesFar`: Whether or not lava can reach up to 8 blocks in the overworld/end, or only up to 4 (default `false`).
- `lavaReachesFarInNether`: Whether or not lava can reach up to 8 blocks in the nether, or only up to 4 (default `true`).
- `lavaFlowSpeed`: The speed at which lava can flow in the overworld/end (default `30`).
- `lavaFlowSpeedNether`: The speed at which lava can flow in the nether (default `10`).
- `infiniteLava`: Whether or not lava can be made into an infinite source (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/fluids/MixinBucketItem.java).
- `waterPlaceableInNether`: Whether or not water can be placed in the nether (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/fluids/MixinEntity.java).
- `bubbleColumnsEnabled`: Whether or not bubble columns are enabled (default `true`).

## Mob GameRules

This mod adds gamerules for changing other properties of mobs, that don't fit into to the aforementioned categories.

<br>

- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinZombieVillager.java).
- `curableZillagers`: Toggle whether zombie villagers can be cured (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinZombie.java).
- `villagersConvertToZillagers`: Toggle whether villagers *can* be converted into zombie villagers (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinVillager.java).
- `villagersConvertToWitches`: Toggle whether villagers convert to witches when struck by lightning (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinAbstractPiglin.java).
- `piglinsConvertToZiglins`: Toggle whether piglins convert to zombified piglins when put in the overworld (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinHoglin.java).
- `hoglinsConvertToZoglins`: Toggle whether hoglins convert to zoglins when put in the overworld (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinHuskEntity.java).
- `husksConvertToZombies`: Toggle whether husks convert into zombies when submerged in water (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinZombie.java).
- `zombiesConvertToDrowned`: Toggle whether zombies convert into drowned when submerged in water (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinSkeleton.java).
- `skeletonsConvertToStrays`: Toggle whether skeletons convert into strays when in powdered snow (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinAbstractVillager.java).
- `infiniteTrading`: Toggle whether players can infinitely trade with villagers (default `false`).
**If true, after trades lock up, close and reopen the villager gui to make them unlock again.**
- `villagerTradingEnabled`: Toggle whether players can trade with villagers (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinPiglinAi.java).
- `piglinBarteringEnabled`: Toggle whether players can barter with piglins (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinWitherBoss.java).
- `witherSpawns`: Toggle whether withers can spawn (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinPig.java).
- `pigsBreedWithWheat`: Toggle whether pigs breed with wheat like other mobs, or carrots/potatoes/beetroot like normal.
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinMob.java).
- `mobsBurnInSunlight`: Toggle whether some hostile mobs burn in sunlight.
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinDragonStrafePlayerPhase.java).
- `dragonFireballs`: Toggle whether the ender dragon can use its fireball breathing attack.
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/mob/MixinPlayer.java)
- `fireAspectIgnitesCreepers`: Toggle whether the fire aspect enchantment ignites creepers to explode when hit.

## Effect GameRules

This mod adds gamerules for toggling all status effects, e.g. from potions or mobs. All effects are enabled by default.

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/effects/MixinLivingEntity.java).
- `effectsEnabled`: Whether or not effects are enabled.
- `absorptionEffect`: Whether or not the absorption effect works.
- `badOmenEffect`: Whether or not the bad omen effect works.
- `blindnessEffect`: Whether or not the blindness effect works.
- `conduitPowerEffect`: Whether or not the conduit power effect works.
- `darknessEffect`: Whether or not the darkness effect works.
- `dolphinsGraceEffect`: Whether or not the dolphins grace effect works.
- `fireResistanceEffect`: Whether or not the fire resistance effect works.
- `glowingEffect`: Whether or not the glowing effect works.
- `hasteEffect`: Whether or not the haste effect works.
- `healthBoostEffect`: Whether or not the health boost effect works.
- `hungerEffect`: Whether or not the hunger effect works.
- `instantDamageEffect`: Whether or not the instant damage effect works.
- `instantHealthEffect`: Whether or not the instant health effect works.
- `invisibilityEffect`: Whether or not the invisibility effect works.
- `jumpBoostEffect`: Whether or not the jump boost effect works.
- `levitationEffect`: Whether or not the levitation effect works.
- `luckEffect`: Whether or not the luck effect works.
- `miningFatigueEffect`: Whether or not the mining fatigue effect works.
- `nauseaEffect`: Whether or not the nausea effect works.
- `nightVisionEffect`: Whether or not the night vision effect works.
- `poisonEffect`: Whether or not the poison effect works.
- `regenerationEffect`: Whether or not the regeneration effect works.
- `resistanceEffect`: Whether or not the resistance effect works.
- `saturationEffect`: Whether or not the saturation effect works.
- `slownessEffect`: Whether or not the slowness effect works.
- `slowFallingEffect`: Whether or not the slow falling effect works.
- `speedEffect`: Whether or not the speed effect works.
- `strengthEffect`: Whether or not the strength effect works.
- `unluckEffect`: Whether or not the unlucky effect works.
- `waterBreathingEffect`: Whether or not the water breathing effect works.
- `weaknessEffect`: Whether or not the weakness effect works.
- `witherEffect`: Whether or not the wither effect works.
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/effects/MixinMilkBucketItem.java).
- `milkClearsEffects`: Whether or not milk clears effects.

## Enchantment GameRules

This mod adds gamerules for toggling all enchantments. All enchantments are enabled by default.

<br>

- The source code for the following gamerules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/enchantments/MixinEnchantmentHelper.java).
- `enchantmentsEnabled`: Whether or not enchantments are enabled.
- `aquaAffinityEnchantment`: Whether or not the aqua affinity enchantment is enabled.
- `baneOfArthropodsEnchantment`: Whether or not the bane of arthropods enchantment is enabled.
- `blastProtectionEnchantment`: Whether or not the blast protection enchantment is enabled.
- `channelingEnchantment`: Whether or not the channeling enchantment is enabled.
- `depthStriderEnchantment`: Whether or not the depth strider enchantment is enabled.
- `efficiencyEnchantment`: Whether or not the efficiency enchantment is enabled.
- `featherFallingEnchantment`: Whether or not the feather falling enchantment is enabled.
- `fireAspectEnchantment`: Whether or not the fire aspect enchantment is enabled.
- `fireProtectionEnchantment`: Whether or not the fire protection enchantment is enabled.
- `flameEnchantment`: Whether or not the flame enchantment is enabled.
- `fortuneEnchantment`: Whether or not the fortune enchantment is enabled.
- `frostWalkerEnchantment`: Whether or not the frost walker enchantment is enabled.
- `impalingEnchantment`: Whether or not the impaling enchantment is enabled.
- `infinityEnchantment`: Whether or not the infinity enchantment is enabled.
- `knockbackEnchantment`: Whether or not the knockback enchantment is enabled.
- `lootingEnchantment`: Whether or not the looting enchantment is enabled.
- `loyaltyEnchantment`: Whether or not the loyalty enchantment is enabled.
- `luckOfTheSeaEnchantment`: Whether or not the luck of the sea enchantment is enabled.
- `lureEnchantment`: Whether or not the lure enchantment is enabled.
- `mendingEnchantment`: Whether or not the mending enchantment is enabled.
- `multishotEnchantment`: Whether or not the multishot enchantment is enabled.
- `piercingEnchantment`: Whether or not the piercing enchantment is enabled.
- `powerEnchantment`: Whether or not the power enchantment is enabled.
- `projectileProtectionEnchantment`: Whether or not the projectile protection enchantment is enabled.
- `protectionEnchantment`: Whether or not the protection enchantment is enabled.
- `punchEnchantment`: Whether or not the punch enchantment is enabled.
- `quickChargeEnchantment`: Whether or not the quick charge enchantment is enabled.
- `respirationEnchantment`: Whether or not the respiration enchantment is enabled.
- `riptideEnchantment`: Whether or not the riptide enchantment is enabled.
- `sharpnessEnchantment`: Whether or not the sharpness enchantment is enabled.
- `silkTouchEnchantment`: Whether or not the silk touch enchantment is enabled.
- `smiteEnchantment`: Whether or not the smite enchantment is enabled.
- `soulSpeedEnchantment`: Whether or not the soul speed enchantment is enabled.
- `sweepingEnchantment`: Whether or not the sweeping enchantment is enabled.
- `swiftSneakEnchantment`: Whether or not the swift sneak enchantment is enabled.
- `thornsEnchantment`: Whether or not the thorns enchantment is enabled.
- `unbreakingEnchantment`: Whether or not the unbreaking enchantment is enabled.
- `bindingCurse`: Whether or not the binding curse is enabled.
- `vanishingCurse`: Whether or not the vanishing curse is enabled.
- The source code for the following gamerules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/tree/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/enchantments/enchantment_conflicts).
- `bootEnchantmentConflicts`: Toggle conflicts between depth strider and frost walker.
- `bowEnchantmentConflicts`: Toggle conflicts between infinity and mending.
- `crossbowEnchantmentConflicts`: Toggle conflicts between multishot and piercing.
- `damageEnchantmentConflicts`: Toggle conflicts between sharpness, smite, and bane of arthropods.
- `miningEnchantmentConflicts`: Toggle conflicts between fortune and silk touch.
- `protectionEnchantmentConflicts`: Toggle conflicts between protection, blast protection, fire protection, and projectile protection.
- `tridentEnchantmentConflicts`: Toggle conflicts between riptide and loyalty/channeling.

## WorldGen GameRules

This mod adds gamerules for toggling all structures and generation features. All structures and features are enabled by default.

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/worldgen/MixinMinecraftServer.java).
- `ancientCityGeneration`: Whether or not to allow ancient cities to generate.
- `bastionRemnantGeneration`: Whether or not to allow bastion remnants to generate.
- `buriedTreasureGeneration`: Whether or not to allow buried treasure to generate.
- `desertPyramidGeneration`: Whether or not to allow desert pyramids to generate.
- `endCityGeneration`: Whether or not to allow end cities to generate.
- `endSpikeGeneration`: Whether or not to allow obsidian end spikes to generate.
- `fortressGeneration`: Whether or not to allow fortresses to generate.
- `iglooGeneration`: Whether or not to allow igloos to generate.
- `junglePyramidGeneration`: Whether or not to allow jungle pyramids to generate.
- `mansionGeneration`: Whether or not to allow woodland mansions to generate.
- `mineshaftGeneration`: Whether or not to allow mineshafts to generate.
- `monumentGeneration`: Whether or not to allow ocean monuments to generate.
- `netherFossilGeneration`: Whether or not to allow nether fossils to generate.
- `oceanRuinGeneration`: Whether or not to allow ocean ruins to generate.
- `pillagerOutpostGeneration`: Whether or not to allow pillager outposts to generate.
- `ruinedPortalGeneration`: Whether or not to allow ruined portals to generate.
- `shipwreckGeneration`: Whether or not to allow shipwrecks to generate.
- `strongholdGeneration`: Whether or not to allow strongholds to generate.
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/worldgen/MixinBiomeGenerationSettings.java) and [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/worldgen/MixinSpikeFeature%24EndSpike.java).
- `endVegetation`: Whether or not to allow end vegetation to generate.
- `netherVegetation`: Whether or not to allow nether vegetation to generate.
- `oceanVegetation`: Whether or not to allow ocean vegetation to generate.
- `overworldVegetation`: Whether or not to allow overworld vegetation to generate.
- `undergroundVegetation`: Whether or not to allow underground vegetation to generate.
- `amethystGeodeGeneration`: Whether or not to allow amethyst geodes to generate.
- `basaltBlackstoneGeneration`: Whether or not to allow basalt and blackstone to generate in the nether.
- `desertWellGeneration`: Whether or not to allow desert wells to generate.
- `dripstoneGeneration`: Whether or not to allow dripstone to generate in caves.
- `dungeonGeneration`: Whether or not to allow dungeons to generate.
- `endFeatures`: Whether or not to allow end features to generate.
- `fossilGeneration`: Whether or not to allow fossils to generate.
- `glowstoneGeneration`: Whether or not to allow glowstone to generate.
- `iceGeneration`: Whether or not to allow icebergs and ice spikes to generate.
- `lavaLakeGeneration`: Whether or not to allow lava lakes to generate.
- `magmaGeneration`: Whether or not to allow magma veins to generate.
- `netherFireGeneration`: Whether or not to allow fire to generate in the nether.
- `netherOreGeneration`: Whether or not to allow ores to generate in the nether.
- `oceanFloorGeneration`: Whether or not to allow ocean floors to generate.
- `oreGeneration`: Whether or not to allow ores to generate.
- `sculkGeneration`: Whether or not to allow sculk patches to generate.
- `springGeneration`: Whether or not to allow springs to generate.
- `treeGeneration`: Whether or not to allow trees to generate.
- `wellGeneration`: Whether or not to allow desert wells to generate.
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/worldgen/MixinServerLevel.java).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/worldgen/MixinSpikeFeature%24EndSpike.java).
- `endPillarCageGeneration`: Whether or not to allow iron bar cages to generate on two of the obsidian pillars.
- The of source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/worldgen/MixinMinecraftServer.java)
- `removeOverworldBiomes`: Toggling this on uses datapacks to keep only the plains and ocean biomes in the overworld.
- `removeNetherBiomes`: Toggling this on uses datapacks to keep only the nether wastes biome in the overworld.
- `removeEndBiomes`: Toggling this on uses datapacks to keep only the main end island biome in the end, removing chorus plant biomes.

## Player Gamerules

This mod adds gamerules to toggle player actions.

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/player/MixinEntity.java)
- `playerCanBeOnFire`: Whether or not players can be on fire.
- `playerCanSprint`: Whether or not players can sprint.
- `playerCanCrouch`: Whether or not players can crouch. This includes crouching to stop slime block bouncing, and to hide nametags, etc.
- `playerCanSwim`: Whether or not players can swim.
- `playerCanJump`: Whether or not players can jump.
- `playerCanBeInvisible`: Whether or not players can be invisible. This does not include crouching to hide nametag.


## Redstone Gamerules

This mod adds gamerules to toggle different redstone features.

<br>

- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinRepeaterBlock.java).
- `repeaterBaseDelay`: The base delay of a repeater per level in gameticks (default `2`).
- `repeaterSignal`: The signal strength that a repeater outputs (default `15`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinComparatorBlock.java).
- `comparatorBaseDelay`: The delay that comparators have in gameticks (default `2`).
- `comparatorEnabled`: Whether or not comparators can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinRedstoneTorchBlock.java).
- `redstoneTorchEnabled`: Whether or not redstone torches can power anything (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinRedStoneWireBlock.java).
- `redstoneWireEnabled`: Whether or not redstone wire can power anything (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinDropperBlock.java).
- `dropperEnabled`: Whether or not droppers can drop items (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinDispenserBlock.java).
- `dispenserEnabled`: Whether or not dispensers can dispense items (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinDaylightDetectorBlock.java).
- `daylightSensorEnabled`: Whether or not daylight sensors can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinButtonBlock.java).
- `woodButtonPressDuration`: How long a wooden button stays pressed in gameticks (default `30`).
- `stoneButtonPressDuration`: How long a stone button stays pressed in gameticks (default `20`).
- `buttonEnabled`: Whether or not buttons can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinLeverBlock.java).
- `leverEnabled`: Whether or not levers can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinLightningRodBlock.java).
- `lightningRodEnabled`: Whether or not lightning rods can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinObserverBlock.java).
- `observerDelay`: How long it takes for an observer to output a redstone signal in gameticks (default `2`).
- `observerEnabled`: Whether or not an observer can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinPressurePlateBlock.java).
- `pressurePlateEnabled`: Whether or not pressure plates can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinTargetBlock.java).
- `targetBlockEnabled`: Whether or not target blocks can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinTrappedChestBlock.java).
- `trappedChestEnabled`: Whether or not trapped chests can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinTripWireHookBlock.java).
- `tripwireHookEnabled`: Whether or not tripwire hooks can output a redstone signal (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinPistonBaseBlock.java).
- `pistonEnabled`: Whether or not pistons can extend and retract (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/redstone/MixinSculkSensorBlock.java).


## Misc GameRules

A few gamerules that this mod adds do not fit into other categories, so they are in this one.

<br>

- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinNetherPortalBlock.java).
- `netherPortalsEnabled`: Whether or not nether portals are enabled (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinEndPortalBlock.java).
- `endPortalsEnabled`: Whether or not end portals are enabled (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinTheEndGatewayBlockEntity.java).
- `endGatewaysEnabled`: Whether or not end gateways are enabled (default `true`).
- The source code for the following rules can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinEntity.java).
- `netherPortalCooldown`: The cooldown before an entity can go back through a nether portal (default `300`).
- `oldBoats`: Whether or not boats drop when they hit a block (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinFarmBlock.java).
- `cropTrampling`: Whether or not crops can be broken and farmland can be un-hoed by jumping on it (default `true`).
- The two files of source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/tree/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/hunger).
- `oldHunger`: Whether or not hunger directly increases hunger or health (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinBeaconBlockEntity.java)
- `beaconsEnabled`: Whether or not beacons can give you status effects (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinConduitBlockEntity.java)
- `conduitsEnabled`: Whether or not conduits can give you status effects (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinBlock.java)
- `iceSliding`: Whether or not entities can slide on ice (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinLivingEntity.java).
- `totemsEnabled`: Whether or not totems of undying work (default `true`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinBowItem.java).
- `bowSpamming`: Whether or not the player can spam their bow (cannot simply hold right click, must click fast) (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinCrossbowItem.java).
- `crossbowSpamming`: Whether or not the player can spam their crossbow (cannot simply hold right click, must click fast) (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinSwordItem.java).
- `creativeSwordCanBreakBlocks`: Whether or not swords can break blocks in creative mode (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/MixinBuddingAmethystBlock.java).
- `pushableBuddingAmethyst`: Whether or not budding amethyst blocks can be pushed by pistons (default `false`).
- The source code for the following rule can be found [here](https://github.com/DragonEggBedrockBreaking/VanillaDisable/blob/v2.0.1/src/main/java/uk/debb/vanilla_disable/mixin/misc/container).
- `containerOpeningBlocked`: Whether or not blocks or cats above containers block them (default `true`).
