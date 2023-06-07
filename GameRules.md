# GameRules

This mod's features are controlled through the usage of Minecraft gamerules. All features should be disabled/vanilla by default, therefore any vanilla discrepancies are a BUG, therefore should be reported. This mod currently adds **990** new gamerules.

Below are the features found on v2.2.0. [Here is a link](https://github.com/DragonEggBedrockBreaking/VanillaDisable/tree/v2.2.0) to the source code of all of the features, as they are in that version. The `trunk` branch is the main **development** branch, and on that branch, gamerules may have been removed, added, or modified, so this list only applies to the latest release. If you wish to contribute to the project, it may be necessary to read through the development source code to see what gamerules exist there.

## Working with GameRules

Before you see the list, you should know how to work with the gamerules, in case this is your first time using them.

To toggle GameRules before world creation, you need to open the menu on the world creation screen. On the left are the GameRule names. Hover your mouse over them to see a description (not all vanilla GameRules have a description, but all added by this mod do). On the right are the default values of the GameRules. If the GameRule is a boolean, click on the button to toggle between `true` and `false`. If it is an integer, click on the box, and edit the number there.

GameRules inside the world use commands. To get the current value of a GameRule, run the command `/gamerule gameruleName`. If you wish to change the value of the gamerule, run the command `/gamerule gameruleName newValue`. Integer gamerules may have limits (e.g. must be between 1 and 15). If you try to set those to a value outside of that range, you will get an error that will state this limit.

## Damage GameRules

<br>

- `damageEnabled`: Deal damage
- `projectileDamage`: Deal damage from projectiles
- `explosionDamage`: Deal damage from explosions
- `voidDamage`: Deal damage from the void
- `magicDamage`: Deal damage from magic
- `creativePlayerDamage`: Deal damage from creative players
- `lightningDamage`: Deal damage from lightning
- `wallDamage`: Deal damage from suffocation in walls
- `crammingDamage`: Deal damage from cramming
- `starvationDamage`: Deal damage from starvation
- `cactusDamage`: Deal damage from cacti
- `flyIntoWallDamage`: Deal damage from flying into walls
- `witherDamage`: Deal damage from withers
- `dragonDamage`: Deal damage from dragons
- `sweetBerryBushDamage`: Deal damage from sweet berry bushes
- `entityDamage`: Deal damage from any entities not in other gamerules (e.g. anvils, falling stalactites)

## Knockback GameRules

<br>

- `knockbackEnabled`: Apply knockback
- `fireballKnockback`: Apply knockback from ghast fireballs
- `witherSkullKnockback`: Apply knockback from wither skulls
- `dragonKnockback`: Apply knockback from ender dragons
- `arrowKnockback`: Apply knockback from arrows
- `tridentKnockback`: Apply knockback from tridents
- `llamaSpitKnockback`: Apply knockback from llama spit
- `shulkerBulletKnockback`: Apply knockback from shulker bullets
- `mobAttackKnockback`: Apply knockback from general mobs attacking
- `playerAttackKnockback`: Apply knockback from players attacking
- `explosionKnockback`: Apply knockback from explosions

## Spawning GameRules

<br>

- `monsterSpawning`: Toggle monsters spawning
- `creatureSpawning`: Toggle creatures spawning
- `ambientSpawning`: Toggle ambient mobs spawning
- `axolotlSpawning`: Toggle axolotls spawning
- `glowsquidSpawning`: Toggle glowsquids spawning
- `waterCreatureSpawning`: Toggle water creatures spawning
- `waterAmbientSpawning`: Toggle water ambient mobs spawning
- `spawnersEnabled`: Toggle mob spawners
- `pigSpawners`: Toggle mob spawners with pigs
- `caveSpiderSpawners`: Toggle mob spawners with cave spiders
- `silverfishSpawners`: Remove mob spawners with silverfish
- `zombieSpawners`: Toggle mob spawners with zombies
- `skeletonSpawners`: Toggle mob spawners with skeletons
- `blazeSpawners`: Toggle mob spawners with blazes
- `spiderSpawners`: Toggle mob spawners with spiders
- `magmaCubeSpawners`: Toggle mob spawners with magma cubes
- `animalBreeding`: Toggle animal breeding

## Despawning GameRules

<br>

- `minSpawnDistance`: How far away from the player mobs can spawn
- `monstersDespawn`: Toggle monsters despawning
- `creaturesDespawn`: Toggle creatures despawning
- `ambientDespawn`: Toggle ambient mobs despawning
- `axolotlsDespawn`: Toggle axolotls despawning
- `glowsquidsDespawn`: Toggle glowsquids despawning
- `waterCreaturesDespawn`: Toggle water creatures despawning
- `waterAmbientDespawn`: Toggle ambient water mobs despawning
- `monsterMaxDespawn`: Range where monsters instantly despawn outside
- `creatureMaxDespawn`: Range where creatures instantly despawn outside
- `ambientMaxDespawn`: Range where ambient mobs instantly despawn outside
- `axolotlMaxDespawn`: Range where axolotls instantly despawn outside
- `glowsquidMaxDespawn`: Range where glowsquids instantly despawn outside
- `waterCreatureMaxDespawn`: Range where water creatures instantly despawn outside
- `waterAmbientMaxDespawn`: Range where ambient water mobs instantly despawn outside
- `monsterMinDespawn`: Range where monsters cannot despawn inside
- `creatureMinDespawn`: Range where creatures cannot despawn inside
- `ambientMinDespawn`: Range where ambient mobs cannot despawn inside
- `axolotlMinDespawn`: Range where axolotls cannot despawn inside
- `glowsquidMinDespawn`: Range where glowsquids cannot despawn inside
- `waterCreatureMinDespawn`: Range where water creatures cannot despawn inside
- `waterAmbientMinDespawn`: Range where ambient water mobs cannot despawn inside
- `itemDespawnTime`: How long items take to despawn
- `enderPearlsDespawnOnDeath`: Whether ender pearls despawn when the owner dies

## Spawn Limit GameRules

<br>

- `monsterMobcap`: Maximum number of monsters that can spawn
- `creatureMobcap`: Maximum number of creatures that can spawn
- `ambientMobcap`: Maximum number of ambient mobs that can spawn
- `axolotlMobcap`: Maximum number of axolotls that can spawn
- `glowsquidMobcap`: Maximum number of glowsquids that can spawn
- `waterCreatureMobcap`: Maximum number of water creatures that can spawn
- `waterAmbientMobcap`: Maximum number of ambient water mobs that can spawn
- `monsterMaxLightLevel`: The light level at which most monsters can spawn

## Command GameRules

<br>

- `commandsEnabled`: Whether commands are enabled
- `advancementCommand`: Toggle the `/advancement` command
- `attributeCommand`: Toggle the `/attribute` command
- `bossBarCommand`: Toggle the `/bossbar` command
- `chaseCommand`: Toggle the `/chase` command
- `clearCommand`: Toggle the `/clear` command
- `cloneCommand`: Toggle the `/clone` command
- `datapackCommand`: Toggle the `/datapack` command
- `dataCommand`: Toggle the `/data` command
- `difficultyCommand`: Toggle the `/difficulty` command
- `effectCommand`: Toggle the `/effect` command
- `enchantCommand`: Toggle the `/enchant` command
- `executeCommand`: Toggle the `/execute` command
- `experienceCommand`: Toggle the `/experience` command
- `fillCommand`: Toggle the `/fill` command
- `fillBiomeCommand`: Toggle the `/fillbiome` command
- `forceLoadCommand`: Toggle the `/forceload` command
- `functionCommand`: Toggle the `/function` command
- `gameModeCommand`: Toggle the `/gamemode` command
- `giveCommand`: Toggle the `/give` command
- `helpCommand`: Toggle the `/help` command
- `itemCommand`: Toggle the `/item` command
- `jfrCommand`: Toggle the `/jfr` command
- `kickCommand`: Toggle the `/kick` command
- `killCommand`: Toggle the `/kill` command
- `listCommand`: Toggle the `/list` command
- `locateCommand`: Toggle the `/locate` command
- `lootCommand`: Toggle the `/loot` command
- `meCommand`: Toggle the `/me` command
- `messageCommand`: Toggle the `/msg` command
- `particleCommand`: Toggle the `/particle` command
- `placeCommand`: Toggle the `/place` command
- `playSoundCommand`: Toggle the `/playsound` command
- `publishCommand`: Toggle the `/publish` command
- `raidCommand`: Toggle the `/raid` command
- `recipeCommand`: Toggle the `/recipe` command
- `reloadCommand`: Toggle the `/reload` command
- `resetChunksCommand`: Toggle the `/resetchunks` command
- `returnCommand`: Toggle the `/return` command
- `sayCommand`: Toggle the `/say` command
- `scheduleCommand`: Toggle the `/schedule` command
- `scoreboardCommand`: Toggle the `/scoreboard` command
- `seedCommand`: Toggle the `/seed` command
- `setBlockCommand`: Toggle the `/setblock` command
- `setWorldSpawnCommand`: Toggle the `/setworldspawn` command
- `spawnPointCommand`: Toggle the `/spawnpoint` command
- `spectateCommand`: Toggle the `/spectate` command
- `spreadPlayersCommand`: Toggle the `/spreadplayers` command
- `stopSoundCommand`: Toggle the `/stopsound` command
- `summonCommand`: Toggle the `/summon` command
- `tagCommand`: Toggle the `/tag` command
- `teamCommand`: Toggle the `/team` command
- `teamMsgCommand`: Toggle the `/teams` command
- `teleportCommand`: Toggle the `/teleport` command
- `tellRawCommand`: Toggle the `/tellraw` command
- `timeCommand`: Toggle the `/time` command
- `titleCommand`: Toggle the `/title` command
- `triggerCommand`: Toggle the `/trigger` command
- `weatherCommand`: Toggle the `/weather` command
- `worldBorderCommand`: Toggle the `/worldborder` command

<br> **The following commands only work on dedicated servers:** <br>

- `banDedicatedCommand`: Toggle the `/ban` command on dedicated servers
- `banIpDedicatedCommand`: Toggle the `/ban-ip on dedicated servers` command
- `banListDedicatedCommand`: Toggle the `/banlist` command on dedicated servers
- `deOpDedicatedCommand`: Toggle the `/deop` command on dedicated servers
- `opDedicatedCommand`: Toggle the `/op` command on dedicated servers
- `pardonDedicatedCommand`: Toggle the `/pardon` command on dedicated servers
- `pardonIpDedicatedCommand`: Toggle the `/pardon-ip on dedicated servers` command
- `perfDedicatedCommand`: Toggle the `/perf` command on dedicated servers
- `saveAllDedicatedCommand`: Toggle the `/save-all on dedicated servers` command
- `saveOffDedicatedCommand`: Toggle the `/save-off on dedicated servers` command
- `saveOnDedicatedCommand`: Toggle the `/save-on on dedicated servers` command
- `setIdleTimeoutDedicatedCommand`: Toggle the `/setidletimeout` command on dedicated servers
- `stopDedicatedCommand`: Toggle the `/stop` command on dedicated seformat and syntax of this string
HSTS options:rvers
- `whitelistDedicatedCommand`: Toggle the `/whitelist` command on dedicated servers

## Fluid GameRules

<br>

- `waterReachesFar`: Whether water flows for 4 blocks or 8
- `lavaReachesFar`: Whether lava flows for 4 blocks or 8
- `lavaReachesFarInNether`: Whether lava flows for 4 blocks or 8 in the nether
- `waterFlowSpeedFactor`: How fast water flows
- `lavaFlowSpeedFactor`: How fast lava flows
- `lavaFlowSpeedFactorNether`: How fast lava flows in the nether
- `waterPlaceableInNether`: Toggle placing water in the nether
- `bubbleColumnsEnabled`: Toggle bubble columns

## Mob GameRules

<br>

- `curableZillagers`: Toggle zombie villager villager curing
- `villagersConvertToZillagers`: Toggle villager -> zombie villager conversion
- `villagersConvertToWitches`: Toggle villager -> witch conversion
- `piglinsConvertToZiglins`: Toggle piglin -> zombified piglin conversion
- `hoglinsConvertToZoglins`: Toggle hoglin -> zoglin conversion
- `husksConvertToZombies`: Toggle husk -> zombie conversion
- `zombiesConvertToDrowned`: Toggle zombie -> drowned conversion
- `skeletonsConvertToStrays`: Toggle skeleton -> stray conversion
- `pigsBreedWithWheat`: Whether pigs breed with carrots/potatoes/beetroot, or with wheat
- `mobsBurnInSunlight`: Toggle some mobs burning in sunlight
- `dragonFireballs`: Toggle dragon fireballs
- `fireAspectIgnitesCreepers`: Toggle fire aspect igniting creepers
- `villagersSpawnCats`: Toggle villagers spawning cats in villages
- `villagersSpawnGolems`: Toggle villagers spawning golems when scared
- `raidWavesEasy`: The number of waves in a raid on easy difficulty
- `raidWavesNormal`: The number of waves in a raid on normal difficulty
- `raidWavesHard`: The number of waves in a raid on hard difficulty

## Mob Toggle GameRules

<br>

- `allaysEnabled`: Toggle allays being enabled (existing allays will disappear).
- `batsEnabled`: Toggle bats being enabled (existing bats will disappear).
- `camelsEnabled`: Toggle camels being enabled (existing bats will disappear).
- `catsEnabled`: Toggle cats being enabled (existing cats will disappear).
- `chickensEnabled`: Toggle chickens being enabled (existing chickens will disappear).
- `codsEnabled`: Toggle cod being enabled (existing cods will disappear).
- `cowsEnabled`: Toggle cows being enabled (existing cows will disappear).
- `donkeysEnabled`: Toggle donkeys being enabled (existing donkeys will disappear).
- `foxesEnabled`: Toggle foxes being enabled (existing foxes will disappear).
- `frogsEnabled`: Toggle frogs being enabled (existing frogs will disappear).
- `horsesEnabled`: Toggle horses being enabled (existing horses will disappear).
- `mooshroomsEnabled`: Toggle mooshrooms being enabled (existing mooshrooms will disappear).
- `mulesEnabled`: Toggle mules being enabled (existing mules will disappear).
- `ocelotsEnabled`: Toggle ocelots being enabled (existing ocelots will disappear).
- `parrotsEnabled`: Toggle parrots being enabled (existing parrots will disappear).
- `pigsEnabled`: Toggle pigs being enabled (existing pigs will disappear).
- `pufferfishEnabled`: Toggle pufferfish being enabled (existing pufferfish will disappear).
- `rabbitsEnabled`: Toggle rabbits being enabled (existing rabbits will disappear).
- `salmonsEnabled`: Toggle salmons being enabled (existing salmons will disappear).
- `sheepEnabled`: Toggle sheep being enabled (existing sheep will disappear).
- `skeletonHorsesEnabled`: Toggle skeleton horses spawning being enabled (existing skeleton horses will disappear).
- `snowGolemsEnabled`: Toggle snow golems being enabled (existing snow golems will disappear).
- `sniffersEnabled`: Toggle sniffers being enabled (existing sniffers will disappear).
- `squidsEnabled`: Toggle squids being enabled (existing squids will disappear).
- `stridersEnabled`: Toggle striders being enabled (existing striders will disappear).
- `tadpolesEnabled`: Toggle tadpoles being enabled (existing tadpoles will disappear).
- `tropicalFishEnabled`: Toggle tropical fish being enabled (existing tropical fish will disappear).
- `turtlesEnabled`: Toggle turtles being enabled (existing turtles will disappear).
- `villagersEnabled`: Toggle villagers being enabled (existing villagers will disappear).
- `wanderingTradersEnabled`: Toggle wandering traders being enabled (existing wandering traders will disappear).
- `beesEnabled`: Toggle bees being enabled (existing bees will disappear).
- `caveSpidersEnabled`: Toggle cave spiders being enabled (existing cave spiders will disappear).
- `dolphinsEnabled`: Toggle dolphins being enabled (existing dolphins will disappear).
- `endermenEnabled`: Toggle endermen being enabled (existing endermen will disappear).
- `goatsEnabled`: Toggle goats being enabled (existing goats will disappear).
- `ironGolemsEnabled`: Toggle iron golems being enabled (existing iron golems will disappear).
- `llamasEnabled`: Toggle llamas being enabled (existing llamas will disappear).
- `pandasEnabled`: Toggle pandas being enabled (existing pandas will disappear).
- `piglinsEnabled`: Toggle piglins being enabled (existing piglins will disappear).
- `polarBearsEnabled`: Toggle polar bears being enabled (existing polar bears will disappear).
- `spidersEnabled`: Toggle spiders being enabled (existing spiders will disappear).
- `traderLlamasEnabled`: Toggle trader llamas being enabled (existing trader llamas will disappear).
- `wolvesEnabled`: Toggle wolves being enabled (existing wolves will disappear).
- `zombifiedPiglinsEnabled`: Toggle zombified piglins being enabled (existing zombified piglins will disappear).
- `blazesEnabled`: Toggle blazes being enabled (existing blazes will disappear).
- `creepersEnabled`: Toggle creepers being enabled (existing creepers will disappear).
- `drownedEnabled`: Toggle drowned being enabled (existing drowned will disappear).
- `elderGuardiansEnabled`: Toggle elder guardians being enabled (existing elder guardians will disappear).
- `endermitesEnabled`: Toggle endermites being enabled (existing endermites will disappear).
- `evokersEnabled`: Toggle evokers being enabled (existing evokers will disappear).
- `ghastsEnabled`: Toggle ghasts being enabled (existing ghasts will disappear).
- `guardiansEnabled`: Toggle guardians being enabled (existing guardians will disappear).
- `hoglinsEnabled`: Toggle hoglins being enabled (existing hoglins will disappear).
- `husksEnabled`: Toggle husks being enabled (existing husks will disappear).
- `magmaCubesEnabled`: Toggle magma cubes being enabled (existing magma cubes will disappear).
- `phantomsEnabled`: Toggle phantoms being enabled (existing phantoms will disappear).
- `piglinBrutesEnabled`: Toggle piglin brutes being enabled (existing piglin brutes will disappear).
- `pillagersEnabled`: Toggle pillagers being enabled (existing pillagers will disappear).
- `ravagersEnabled`: Toggle ravagers being enabled (existing ravagers will disappear).
- `shulkersEnabled`: Toggle shulkers being enabled (existing shulkers will disappear).
- `silverfishEnabled`: Toggle silverfish being enabled (existing silverfish will disappear).
- `skeletonsEnabled`: Toggle skeletons being enabled (existing skeletons will disappear).
- `slimesEnabled`: Toggle slimes being enabled (existing slimes will disappear).
- `straysEnabled`: Toggle strays being enabled (existing strays will disappear).
- `vexesEnabled`: Toggle vexes being enabled (existing vexes will disappear).
- `vindicatorsEnabled`: Toggle vindicators being enabled (existing vindicators will disappear).
- `wardensEnabled`: Toggle wardens being enabled (existing wardens will disappear).
- `witchesEnabled`: Toggle witches being enabled (existing witches will disappear).
- `witherSkeletonsEnabled`: Toggle wither skeletons being enabled (existing wither skeletons will disappear).
- `zoglinsEnabled`: Toggle zoglins being enabled (existing zoglins will disappear).
- `zombiesEnabled`: Toggle zombie being enabled (existing zombies will disappear).
- `zombieVillagersEnabled`: Toggle zombie villagers being enabled (existing zombie villagers will disappear).
- `dragonsEnabled`: Toggle ender dragons being enabled (existing dragons will disappear)
- `withersEnabled`: Toggle withers being enabled (existing withers will disappear)

## Effect GameRules

<br>

- `effectsEnabled`: Whether effects are enabled
- `absorptionEffect`: Toggle the absorption effect
- `badOmenEffect`: Toggle the bad omen effect
- `blindnessEffect`: Toggle the blindness effect
- `conduitPowerEffect`: Toggle the conduit power effect
- `darknessEffect`: Toggle the darkness effect
- `dolphinsGraceEffect`: Toggle the dolphins grace effect
- `fireResistanceEffect`: Toggle the fire resistance effect
- `glowingEffect`: Toggle the glowing effect
- `hasteEffect`: Toggle the haste effect
- `healthBoostEffect`: Toggle the health boost effect
- `hungerEffect`: Toggle the hunger effect
- `instantDamageEffect`: Toggle the instant damage effect
- `instantHealthEffect`: Toggle the instant health effect
- `invisibilityEffect`: Toggle the invisibility effect
- `jumpBoostEffect`: Toggle the jump boost effect
- `levitationEffect`: Toggle the levitation effect
- `luckEffect`: Toggle the luck effect
- `miningFatigueEffect`: Toggle the mining fatigue effect
- `nauseaEffect`: Toggle the nausea effect
- `nightVisionEffect`: Toggle the night vision effect
- `poisonEffect`: Toggle the poison effect
- `regenerationEffect`: Toggle the regeneration effect
- `resistanceEffect`: Toggle the resistance effect
- `saturationEffect`: Toggle the saturation effect
- `slownessEffect`: Toggle the slowness effect
- `slowFallingEffect`: Toggle the slow falling effect
- `speedEffect`: Toggle the speed effect
- `strengthEffect`: Toggle the strength effect
- `unluckEffect`: Toggle the unlucky effect
- `waterBreathingEffect`: Toggle the water breathing effect
- `weaknessEffect`: Toggle the weakness effect
- `witherEffect`: Toggle the wither effect

## Enchantment GameRules

<br>

- `enchantmentsEnabled`: Whether enchantments are enabled
- `aquaAffinityEnchantment`: Toggle the aqua affinity enchantment
- `baneOfArthropodsEnchantment`: Toggle the bane of arthropods enchantment
- `blastProtectionEnchantment`: Toggle the blast protection enchantment
- `channelingEnchantment`: Toggle the channeling enchantment
- `depthStriderEnchantment`: Toggle the depth strider enchantment
- `efficiencyEnchantment`: Toggle the efficiency enchantment
- `featherFallingEnchantment`: Toggle the feather falling enchantment
- `fireAspectEnchantment`: Toggle the fire aspect enchantment
- `fireProtectionEnchantment`: Toggle the fire protection enchantment
- `flameEnchantment`: Toggle the flame enchantment
- `fortuneEnchantment`: Toggle the fortune enchantment
- `frostWalkerEnchantment`: Toggle the frost walker enchantment
- `impalingEnchantment`: Toggle the impaling enchantment
- `infinityEnchantment`: Toggle the infinity enchantment
- `knockbackEnchantment`: Toggle the knockback enchantment
- `lootingEnchantment`: Toggle the looting enchantment
- `loyaltyEnchantment`: Toggle the loyalty enchantment
- `luckOfTheSeaEnchantment`: Toggle the luck of the sea enchantment
- `lureEnchantment`: Toggle the lure enchantment
- `mendingEnchantment`: Toggle the mending enchantment
- `multishotEnchantment`: Toggle the multishot enchantment
- `piercingEnchantment`: Toggle the piercing enchantment
- `powerEnchantment`: Toggle the power enchantment
- `projectileProtectionEnchantment`: Toggle the projectile protection enchantment
- `protectionEnchantment`: Toggle the protection enchantment
- `punchEnchantment`: Toggle the punch enchantment
- `quickChargeEnchantment`: Toggle the quick charge enchantment
- `respirationEnchantment`: Toggle the respiration enchantment
- `riptideEnchantment`: Toggle the riptide enchantment
- `sharpnessEnchantment`: Toggle the sharpness enchantment
- `silkTouchEnchantment`: Toggle the silk touch enchantment
- `smiteEnchantment`: Toggle the smite enchantment
- `soulSpeedFactorEnchantment`: Toggle the soul speed enchantment
- `sweepingEnchantment`: Toggle the sweeping enchantment
- `swiftSneakEnchantment`: Toggle the swift sneak enchantment
- `thornsEnchantment`: Toggle the thorns enchantment
- `unbreakingEnchantment`: Toggle the unbreaking enchantment
- `bindingCurse`: Toggle binding the curse
- `vanishingCurse`: Toggle the vanishing curse
- `bootEnchantmentConflicts`: Toggle depth strider and frost walker conflicting
- `bowEnchantmentConflicts`: Toggle infinity and mending conflicting
- `crossbowEnchantmentConflicts`: Toggle multishot and piercing conflicting
- `damageEnchantmentConflicts`: Toggle sharpness, smite, and bane of arthropods conflicting
- `miningEnchantmentConflicts`: Toggle fortune and silk touch conflicting
- `protectionEnchantmentConflicts`: Toggle the protection enchantments conflicting
- `tridentEnchantmentConflicts`: Toggle riptide conflicting with loyalty and channeling

## Worldgen GameRules

<br>

- `ancientCityGeneration`: Toggle ancient city generation
- `bastionRemnantGeneration`: Toggle bastion remnant generation
- `buriedTreasureGeneration`: Toggle buried treasure generation
- `desertPyramidGeneration`: Toggle desert pyramid generation
- `endCityGeneration`: Toggle end city generation
- `endSpikeGeneration`: Toggle obsidian end spike generation
- `fortressGeneration`: Toggle fortress generation
- `iglooGeneration`: Toggle igloo generation
- `junglePyramidGeneration`: Toggle jungle pyramid generation
- `mansionGeneration`: Toggle woodland mansion generation
- `mineshaftGeneration`: Toggle mineshaft generation
- `monumentGeneration`: Toggle ocean monument generation
- `netherFossilGeneration`: Toggle nether fossil generation
- `oceanRuinGeneration`: Toggle ocean ruin generation
- `pillagerOutpostGeneration`: Toggle pillager outpost generation
- `ruinedPortalGeneration`: Toggle ruined portal generation
- `shipwreckGeneration`: Toggle shipwreck generation
- `strongholdGeneration`: Toggle stronghold generation
- `swampHutGeneration`: Toggle witch hut generation
- `trailRuinsGeneration`: Toggle trail ruins generation
- `villageGeneration`: Toggle village generation
- `endVegetation`: Toggle end vegetation generation
- `netherVegetation`: Toggle nether vegetation generation
- `oceanVegetation`: Toggle ocean vegetation generation
- `overworldVegetation`: Toggle overworld vegetation generation
- `undergroundVegetation`: Toggle underground vegetation generation
- `amethystGeodeGeneration`: Toggle amethyst geode generation
- `basaltBlackstoneGeneration`: Toggle basalt/blackstone generation in the nether
- `desertWellGeneration`: Toggle desert well generation
- `dripstoneGeneration`: Toggle dripstone generation in caves
- `dungeonGeneration`: Toggle dungeon generation
- `endFeaturesGeneration`: Toggle end feature generation
- `fossilGeneration`: Toggle fossil generation
- `glowstoneGeneration`: Toggle glowstone generation
- `iceGeneration`: Toggle icebergs and ice spike generation
- `lavaLakeGeneration`: Toggle lava lake generation
- `magmaGeneration`: Toggle magma block generation in the nether
- `netherFireGeneration`: Toggle fire generation in the nether
- `netherOreGeneration`: Toggle ore generation in the nether
- `oceanFloorGeneration`: Toggle ocean floor generation
- `oreGeneration`: Toggle ore generation
- `sculkGeneration`: Toggle skulk vein/patch generation
- `springGeneration`: Toggle spring generation
- `treeGeneration`: Toggle tree generation
- `endPillarCageGeneration`: Toggle obsidian pillar cage generation
- `removeOverworldBiomes`: Toggle removal of overworld biomes
- `removeNetherBiomes`: Toggle removal of nether biomes
- `removeEndBiomes`: Toggle removal of end biomes

## Player GameRules

<br>

- `playerCanBeOnFire`: Whether players can be on fire
- `playerCanSprint`: Whether players can sprint
- `playerCanCrouch`: Whether players can crouch
- `playerCanSwim`: Whether players can swim
- `playerCanJump`: Whether players can jump
- `playerCanBeInvisible`: Whether players can be invisible
- `playerFlyingSpeedFactor`: How fast players can fly in creative mode

## Redstone GameRules

<br>

- `repeaterBaseDelay`: Delay of a repeater per level
- `repeaterSignal`: Signal strength of a repeater
- `comparatorBaseDelay`: Delay of a comparator
- `comparatorEnabled`: Toggle comparators being enabled
- `redstoneTorchEnabled`: Toggle redstone torches being enabled
- `redstoneWireEnabled`: Toggle redstone wire being enabled
- `dropperEnabled`: Toggle droppers being enabled
- `dispenserEnabled`: Toggle dispensers being enabled
- `daylightSensorEnabled`: Toggle daylight sensors being enabled
- `woodButtonPressDuration`: Time to press a wooden button
- `stoneButtonPressDuration`: Time to press a stone button
- `buttonEnabled`: Toggle buttons being enabled
- `leverEnabled`: Toggle levers being enabled
- `lightningRodEnabled`: Toggle lightning rods being enabled
- `observerDelay`: Delay before observer activates
- `observerDuration`: Duration of observer activation
- `observerEnabled`: Toggle observers being enabled
- `pressurePlateEnabled`: Toggle pressure plates being enabled
- `targetBlockEnabled`: Toggle target blocks being enabled
- `trappedChestEnabled`: Toggle trapped chests being enabled
- `tripwireHookEnabled`: Toggle tripwire hooks being enabled
- `pistonEnabled`: Toggle pistons being enabled
- `sculkSensorEnabled`: Toggle sculk sensors being enabled
- `jukeboxEmitsRedstone`: Toggles jukeboxes emitting a redstone signal when playing a disc
- `chiseledBookshelfEmitsRedstone`: Toggles chiseled bookshelves emitting a redstone signal based on books 

## AI GameRules

<br>

- `beeAi`: Toggle the AI of bees
- `blazeAi`: Toggle the AI of blazes
- `catAi`: Toggle the AI of cats
- `dolphinAi`: Toggle the AI of dolphins
- `drownedAi`: Toggle the AI of drowned
- `endermanAi`: Toggle the AI of endermen
- `fishAi`: Toggle the AI of fish
- `foxAi`: Toggle the AI of foxes
- `ghastAi`: Toggle the AI of ghasts
- `golemAi`: Toggle the AI of iron golems
- `guardianAi`: Toggle the AI of guardians
- `llamaAi`: Toggle the AI of llamas
- `ocelotAi`: Toggle the AI of ocelots
- `pandaAi`: Toggle the AI of pandas
- `parrotAi`: Toggle the AI of parrots
- `phantomAi`: Toggle the AI of phantoms
- `polarBearAi`: Toggle the AI of polar bear
- `pufferfishAi`: Toggle the AI of pufferfish
- `rabbitAi`: Toggle the AI of rabbits
- `raiderAi`: Toggle the AI of raiders
- `shulkerAi`: Toggle the AI of shulkers
- `silverfishAi`: Toggle the AI of silverfish
- `slimeAi`: Toggle the AI of slimes
- `spiderAi`: Toggle the AI of spiders
- `squidAi`: Toggle the AI of squids
- `striderAi`: Toggle the AI of striders
- `turtleAi`: Toggle the AI of turtles
- `wolfAi`: Toggle the AI of wolves
- `zombieAi`: Toggle the AI of zombies

## Blocks GameRules

<br>

- `netherPortalsEnabled`: Toggle nether portals
- `endPortalsEnabled`: Toggle end portals
- `endGatewaysEnabled`: Toggle end gateways
- `netherPortalCooldown`: Cooldown for nether portals before an entity can return
- `cropTrampling`: Toggle crop trampling
- `beaconsEnabled`: Toggle beacons applying effects
- `conduitsEnabled`: Toggle conduits applying effects
- `creativeSwordCanBreakBlocks`: Toggle swords breaking blocks in creative
- `containerOpeningBlocked`: Toggle blocks/cats blocking container opening
- `oldTnt`: Toggle old (alpha) tnt, i.e. light it by punching it
- `defaultBlockFrictionFactor`: The friction of most blocks
- `iceFrictionFactor`: The friction of ice
- `slimeFrictionFactor`: The friction of slime
- `defaultBlockSpeedFactor`: The default speed of walking on blocks
- `soulSandSpeedFactor`: The speed of walking on soul sand
- `honeyBlockSpeedFactor`: The speed of walking on honey blocks
- `defaultBlockJump`: The default jump on blocks
- `honeyBlockJump`: The jump on honey blocks
- `fillingCauldrons`: Toggle being able to fill cauldrons with water/lava/powdered snow, using buckets/bottles
- `emptyingCauldrons`: Toggle being able to empty cauldrons using buckets/bottles
- `cauldronsCleanLeatherArmour`: Toggle cauldrons cleaning dyed leather armour
- `cauldronsCleanBanners`: Toggle cauldrons cleaning banners with patterns
- `cauldronsCleanShulkerBoxes`: Toggle cauldrons cleaning dyed shulker boxes
- `dripstoneFillsCauldrons`: Dripstone with lava/water fills cauldrons underneath
- `precipitationFillsCauldrons`: Rain/snow fills cauldrons underneath
- `anvilInteractions`: Toggle being able to use anvils
- `barrelInteractions`: Toggle being able to open barrels
- `beaconInteractions`: Toggle being able to use beacons
- `bedInteractions`: Toggle being able to sleep in beds
- `bellInteractions`: Toggle being able to ring bells
- `blastFurnaceInteractions`: Toggle being able to smelt in blast furnaces
- `brewingStandInteractions`: Toggle being able to brew potions in brewing stands
- `buttonInteractions`: Toggle being able to press buttons
- `cakeInteractions`: Toggle being able to eat cake
- `campfireInteractions`: Toggle being able to cook on campfires
- `cartographyTableInteractions`: Toggle being able to map in cartography tables
- `chestInteractions`: Toggle being able to open chests
- `commandBlockInteractions`: Toggle being able to use command blocks
- `craftingTableInteractions`: Toggle being able to craft in crafting tables
- `dispenserInteractions`: Toggle being able to open dispensers
- `doorInteractions`: Toggle being able to open/close doors
- `dragonEggInteractions`: Toggle being able to teleport dragon eggs
- `dropperInteractions`: Toggle being able to open droppers
- `enderChestInteractions`: Toggle being able to open hoppers
- `furnaceInteractions`: Toggle being able to smelt in furnaces
- `grindstoneInteractions`: Toggle being able to use grindstones
- `hopperInteractions`: Toggle being able to open hoppers
- `jigsawBlockInteractions`: Toggle being able to use jigsaw blocks
- `jukeboxInteractions`: Toggle being able to play records in jukeboxes
- `lecternInteractions`: Toggle being able to use books in lecterns
- `loomInteractions`: Toggle being able to weave in looms
- `noteblockInteractions`: Toggle being able to play noteblocks
- `shulkerBoxInteractions`: Toggle being able to open shulker boxes
- `smithingTableInteractions`: Toggle being able to upgrade in smithing tables
- `smokerInteractions`: Toggle being able to cook in smokers
- `stonecutterInteractions`: Toggle being able to cut stone in stonecutters
- `structureBlockInteractions`: Toggle being able to use structure blocks
- `trapdoorInteractions`: Toggle being able to open/close trapdoors

## Food GameRules

<br>

- `oldHunger`: Toggle old (early beta) hunger
- `appleNutrition`: How much hunger apples provide
- `appleSaturationModifier`: How much saturation apples provide
- `bakedPotatoNutrition`: How much hunger baked potatoes provide
- `bakedPotatoSaturationModifier`: How much saturation baked potatoes provide
- `beefNutrition`: How much hunger beef provides
- `beefSaturationModifier`: How much saturation beef provides
- `beetrootNutrition`: How much hunger beetroot provides
- `beetrootSaturationModifier`: How much saturation beetroot provides
- `beetrootSoupNutrition`: How much hunger beetroot soup provides
- `beetrootSoupSaturationModifier`: How much saturation beetroot soup provides
- `breadNutrition`: How much hunger bread provides
- `breadSaturationModifier`: How much saturation bread provides
- `carrotNutrition`: How much hunger carrots provide
- `carrotSaturationModifier`: How much saturation carrots provide
- `chickenNutrition`: How much hunger chicken provides
- `chickenSaturationModifier`: How much saturation chicken provides
- `chorusFruitNutrition`: How much hunger chorus fruits provide
- `chorusFruitSaturationModifier`: How much saturation chorus fruits provide
- `codNutrition`: How much hunger cod provides
- `codSaturationModifier`: How much saturation cod provides
- `cookedBeefNutrition`: How much hunger cooked beef provides
- `cookedBeefSaturationModifier`: How much saturation cooked beef provides
- `cookedChickenNutrition`: How much hunger cooked chicken provides
- `cookedChickenSaturationModifier`: How much saturation cooked chicken provides
- `cookedCodNutrition`: How much hunger cooked cod provides
- `cookedCodSaturationModifier`: How much saturation cooked cod provides
- `cookedMuttonNutrition`: How much hunger cooked mutton provides
- `cookedMuttonSaturationModifier`: How much saturation cooked mutton provides
- `cookedPorkchopNutrition`: How much hunger cooked porkchops provide
- `cookedPorkchopSaturationModifier`: How much saturation cooked porkchops provide
- `cookedRabbitNutrition`: How much hunger cooked rabbit provides
- `cookedRabbitSaturationModifier`: How much saturation cooked rabbit provides
- `cookedSalmonNutrition`: How much hunger cooked salmon provides
- `cookedSalmonSaturationModifier`: How much saturation cooked salmon provides
- `cookieNutrition`: How much hunger cookies provide
- `cookieSaturationModifier`: How much saturation cookies provide
- `driedKelpNutrition`: How much hunger dried kelp provides
- `driedKelpSaturationModifier`: How much saturation dried kelp provides
- `enchantedGoldenAppleNutrition`: How much hunger enchanted golden apples provide
- `enchantedGoldenAppleSaturationModifier`: How much saturation enchanted golden apples provide
- `goldenAppleNutrition`: How much hunger golden apples provide
- `goldenAppleSaturationModifier`: How much saturation golden apples provide
- `goldenCarrotNutrition`: How much hunger golden carrots provide
- `goldenCarrotSaturationModifier`: How much saturation golden carrots provide
- `honeyBottleNutrition`: How much hunger honey bottles provide
- `honeyBottleSaturationModifier`: How much saturation honey bottles provide
- `melonSliceNutrition`: How much hunger melon slices provide
- `melonSliceSaturationModifier`: How much saturation melon slices provide
- `mushroomStewNutrition`: How much hunger mushrooms provide
- `mushroomStewSaturationModifier`: How much saturation mushrooms provide
- `muttonNutrition`: How much hunger mutton provides
- `muttonSaturationModifier`: How much saturation mutton provides
- `poisonousPotatoNutrition`: How much hunger poisonous potatoes provide
- `poisonousPotatoSaturationModifier`: How much saturation poisonous potatoes provide
- `porkchopNutrition`: How much hunger porkchops provide
- `porkchopSaturationModifier`: How much saturation porkchops provide
- `potatoNutrition`: How much hunger potatoes provide
- `potatoSaturationModifier`: How much saturation potatoes provide
- `pufferfishNutrition`: How much hunger pufferfish provide
- `pufferfishSaturationModifier`: How much saturation pufferfish provide
- `pumpkinPieNutrition`: How much hunger pumpkin pie provides
- `pumpkinPieSaturationModifier`: How much saturation pumpkin pie provides
- `rabbitNutrition`: How much hunger rabbit provides
- `rabbitSaturationModifier`: How much saturation rabbit provides
- `rabbitStewNutrition`: How much hunger rabbit stew provides
- `rabbitStewSaturationModifier`: How much saturation rabbit stew provides
- `rottenFleshNutrition`: How much hunger rotten flesh provides
- `rottenFleshSaturationModifier`: How much saturation rotten flesh provides
- `salmonNutrition`: How much hunger salmon provides
- `salmonSaturationModifier`: How much saturation salmon provides
- `spiderEyeNutrition`: How much hunger spider eyes provide
- `spiderEyeSaturationModifier`: How much saturation spider eyes provide
- `suspiciousStewNutrition`: How much hunger suspicious stew provides
- `suspiciousStewSaturationModifier`: How much saturation suspicious stew provides
- `sweetBerriesNutrition`: How much hunger sweet berries provide
- `sweetBerriesSaturationModifier`: How much saturation sweet berries provide
- `glowBerriesNutrition`: How much hunger glow berries provide
- `glowBerriesSaturationModifier`: How much saturation glow berries provide
- `tropicalFishNutrition`: How much hunger tropical fish provides
- `tropicalFishSaturationModifier`: How much saturation tropical fish provides

## Potion GameRules

<br>

- `potionsEnabled`: Toggle potions being enabled
- `normalPotionsEnabled`: Toggle normal potions being enabled
- `splashPotionsEnabled`: Toggle splash potions being enabled
- `lingeringPotionsEnabled`: Toggle lingering potions being enabled
- `fireResistancePotion`: Toggle fire resistance potions being enabled
- `harmingPotion`: Toggle harming potions being enabled
- `healingPotion`: Toggle healing potions being enabled
- `invisibilityPotion`: Toggle invisibility potions being enabled
- `leapingPotion`: Toggle leaping potions being enabled
- `luckPotion`: Toggle luck potion potions being enabled
- `nightVisionPotion`: Toggle night vision potions being enabled
- `poisonPotion`: Toggle poison potions being enabled
- `regenerationPotion`: Toggle regeneration potions being enabled
- `slowFallingPotion`: Toggle slow falling potions being enabled
- `slownessPotion`: Toggle slowness potions being enabled
- `strengthPotion`: Toggle strength potions being enabled
- `swiftnessPotion`: Toggle swiftness potions being enabled
- `turtleMasterPotion`: Toggle turtle master potions being enabled
- `waterBreathingPotion`: Toggle water breathing potions being enabled
- `weaknessPotion`: Toggle weakness potions being enabled

## Death GameRules

<br>

- `anvilDeath`: Toggle deaths from anvils
- `cactusDeath`: Toggle deaths from cacti
- `crammingDeath`: Toggle deaths from entity cramming
- `dragonBreathDeath`: Toggle deaths from dragon's breath
- `drowningDeath`: Toggle deaths from drowning
- `explosionDeath`: Toggle deaths from explosions
- `fallingBlockDeath`: Toggle deaths from falling blocks
- `fallingDeath`: Toggle deaths from fall damage
- `fallingStalactiteDeath`: Toggle deaths from falling stalactites
- `flyIntoWallDeath`: Toggle deaths from flying elytras into walls
- `freezingDeath`: Toggle deaths from freezing
- `hotFloorDeath`: Toggle deaths from standing on magma
- `inFireDeath`: Toggle deaths from being in fire
- `inWallDeath`: Toggle deaths from suffocation in a wall
- `lavaDeath`: Toggle deaths from lava
- `lightningBoltDeath`: Toggle deaths from lightning bolts
- `magicDeath`: Toggle deaths from magic
- `mobDeath`: Toggle deaths from mobs
- `onFireDeath`: Toggle deaths from being on fire
- `outOfWorldDeath`: Toggle deaths from falling into the void
- `playerDeath`: Toggle deaths from being killed by a player
- `sonicBoomDeath`: Toggle deaths from a sonic boom
- `stalagmiteDeath`: Toggle deaths from falling on stalagmites
- `starvationDeath`: Toggle deaths from starvation
- `stingingDeath`: Toggle deaths from being stung by bees
- `sweetBerryBushDeath`: Toggle deaths from being in sweet berry bushes
- `thornsDeath`: Toggle deaths from thorns
- `witherDeath`: Toggle deaths from withers

## Item GameRules

<br>

- `boatsEnabled`: Toggle boats being placeable
- `booksEnabled`: Toggle books being writable/readable
- `bottlesEnabled`: Toggle bottles being used
- `bowsEnabled`: Toggle bows being fired
- `bucketsEnabled`: Toggle buckets picking up/releasing liquids
- `bundlesEnabled`: Toggle bundles' items being thrown out
- `crossbowsEnabled`: Toggle crossbows being loaded or fired
- `eggsEnabled`: Toggle eggs being thrown
- `enderEyesEnabled`: Toggle eyes of ender being thrown
- `enderPearlsEnabled`: Toggle ender pearls being thrown
- `experienceBottlesEnabled`: Toggle experience bottles being thrown
- `fireworksEnabled`: Toggle fireworks being fired
- `fishingEnabled`: Toggle fishing rods being cast
- `foodOnSticksEnabled`: Toggle food on sticks being used
- `goatHornsEnabled`: Toggle goat horns being used
- `mapsEnabled`: Toggle maps being opened
- `shieldsEnabled`: Toggle shields being raised
- `snowballsEnabled`: Toggle snowballs being thrown
- `spyglassesEnabled`: Toggle spyglasses being used
- `tridentsEnabled`: Toggle tridents being used
- `axesEnabled`: Toggle axes stripping logs
- `boneMealEnabled`: Toggle bonemeal being used on crops
- `compassesEnabled`: Toggle compasses being right clicked
- `endCrystalsEnabled`: Toggle end crystals being blown up
- `fireChargesEnabled`: Toggle fire charges being used
- `flintAndSteelEnabled`: Toggle flint and steels being used
- `hangingEntitiesEnabled`: Toggle paintings or item frames being used
- `hoesEnabled`: Toggle hoes being used
- `honeycombsEnabled`: Toggle honeycombs waxing copper
- `leadsEnabled`: Toggle leads being used
- `minecartsEnabled`: Toggle minecarts being placed
- `recordsEnabled`: Toggle music discs being played
- `shearsEnabled`: Toggle shears shearing sheep
- `shovelsEnabled`: Toggle shovels making paths
- `dyesEnabled`: Toggle dyes dyeing sheep
- `nametagsEnabled`: Toggle nametags naming mobs
- `saddlesEnabled`: Toggle saddles being placed on pigs
- `chorusFruitEffectsEnabled`: Toggle chorus fruits teleporting players
- `honeyBottleEffectsEnabled`: Toggle honey bottles removing poison
- `milkBucketEffectsEnabled`: Toggle milk buckets removing effects
- `suspiciousStewEffectsEnabled`: Toggle suspicious stew's effects
- `totemsEnabled`: Toggle totems being used
- `bowSpamming`: Toggle bow spamming
- `crossbowSpamming`: Toggle crossbow spamming
- `bowDurability`: The amount of durability on a bow (set to 0 to make it unbreakable)
- `carrotOnStickDurability`: The amount of durability on a carrot on a stick (set to 0 to make it unbreakable)
- `crossbowDurability`: The amount of durability on a crossbow (set to 0 to make it unbreakable)
- `elytraDurability`: The amount of durability on an elytra (set to 0 to make it unbreakable)
- `fishingRodDurability`: The amount of durability on a fishing rod (set to 0 to make it unbreakable)
- `flintAndSteelDurability`: The amount of durability on a flint and steel (set to 0 to make it unbreakable)
- `shearsDurability`: The amount of durability on a shears (set to 0 to make it unbreakable)
- `shieldDurability`: The amount of durability on a shield (set to 0 to make it unbreakable)
- `tridentDurability`: The amount of durability on a trident (set to 0 to make it unbreakable)
- `warpedFungusOnStickDurability`: The amount of durability on a warden fungus on a stick (set to 0 to make it unbreakable)
- `woodenToolDurability`: The amount of durability on a wooden tool (set to 0 to make it unbreakable)
- `stoneToolDurability`: The amount of durability on a stone tool (set to 0 to make it unbreakable)
- `ironToolDurability`: The amount of durability on an iron tool (set to 0 to make it unbreakable)
- `goldenToolDurability`: The amount of durability on a golden tool (set to 0 to make it unbreakable)
- `diamondToolDurability`: The amount of durability on a diamond tool (set to 0 to make it unbreakable)
- `netheriteToolDurability`: The amount of durability on a netherite tool (set to 0 to make it unbreakable)
- `leatherHelmetDurability`: The amount of durability on a leather helmet (set to 0 to make it unbreakable)
- `leatherChestplateDurability`: The amount of durability on a leather chestplate (set to 0 to make it unbreakable)
- `leatherLeggingsDurability`: The amount of durability on a leather leggings (set to 0 to make it unbreakable)
- `leatherBootsDurability`: The amount of durability on a leather boots (set to 0 to make it unbreakable)
- `chainmailHelmetDurability`: The amount of durability on a chainmail helmet (set to 0 to make it unbreakable)
- `chainmailChestplateDurability`: The amount of durability on a chainmail chestplate (set to 0 to make it unbreakable)
- `chainmailLeggingsDurability`: The amount of durability on a chainmail leggings (set to 0 to make it unbreakable)
- `chainmailBootsDurability`: The amount of durability on a chainmail boots (set to 0 to make it unbreakable)
- `ironHelmetDurability`: The amount of durability on an iron helmet (set to 0 to make it unbreakable)
- `ironChestplateDurability`: The amount of durability on an iron chestplate (set to 0 to make it unbreakable)
- `ironLeggingsDurability`: The amount of durability on an iron leggings (set to 0 to make it unbreakable)
- `ironBootsDurability`: The amount of durability on an iron boots (set to 0 to make it unbreakable)
- `goldenHelmetDurability`: The amount of durability on a golden helmet (set to 0 to make it unbreakable)
- `goldenChestplateDurability`: The amount of durability on a golden chestplate (set to 0 to make it unbreakable)
- `goldenLeggingsDurability`: The amount of durability on a golden leggings (set to 0 to make it unbreakable)
- `goldenBootsDurability`: The amount of durability on a golden boots (set to 0 to make it unbreakable)
- `diamondHelmetDurability`: The amount of durability on a diamond helmet (set to 0 to make it unbreakable)
- `diamondChestplateDurability`: The amount of durability on a diamond chestplate (set to 0 to make it unbreakable)
- `diamondLeggingsDurability`: The amount of durability on a diamond leggings (set to 0 to make it unbreakable)
- `diamondBootsDurability`: The amount of durability on a diamond boots (set to 0 to make it unbreakable)
- `netheriteHelmetDurability`: The amount of durability on a netherite helmet (set to 0 to make it unbreakable)
- `netheriteChestplateDurability`: The amount of durability on a netherite chestplate (set to 0 to make it unbreakable)
- `netheriteLeggingsDurability`: The amount of durability on a netherite leggings (set to 0 to make it unbreakable)
- `netheriteBootsDurability`: The amount of durability on a netherite boots (set to 0 to make it unbreakable)
- `turtleHelmetDurability`: The amount of durability on a turtle helmet (set to 0 to make it unbreakable)
- `netheriteBurns`: Toggle netherite blocks burning in fire

## Dispenser GameRules

<br>

- `dispenserBonemealsPlants`: Toggle dispensers bonemealing plants
- `dispenserBucketsItems`: Toggle dispensers bucketing items
- `dispenserEquipsArmour`: Toggle dispensers equipping armour
- `dispenserFillsBottles`: Toggle dispensers filling bottles
- `dispenserFillsRespawnAnchor`: Toggle dispensers filling respawn anchors
- `dispenserFiresProjectiles`: Toggle dispensers firing projectiles
- `dispenserFiresTridents`: Toggle dispensers firing tridents
- `dispenserFlintsAndSteels`: Toggle dispensers lighting blocks with flint and steels
- `dispenserLaunchesFireworks`: Toggle dispensers launching fireworks
- `dispenserLaunchesFireCharges`: Toggle dispensers launching fire charges
- `dispenserLightsTnt`: Toggle dispensers lighting and placing tnt
- `dispenserPlacesArmourStands`: Toggle dispensers placing armour stands
- `dispenserPlacesBoats`: Toggle dispensers placing boats
- `dispenserPlacesHeads`: Toggle dispensers placing heads/spawning snow golems/iron golems/withers
- `dispenserPlacesMinecarts`: Toggle dispensers placing minecarts
- `dispenserPlacesShulkerBoxes`: Toggle dispensers placing shulker boxes
- `dispenserShearsSheep`: Toggle dispensers shearing sheep
- `dispenserSpawnsMobs`: Toggle dispensers spawning mobs
- `dispenserWatersMud`: Toggle dispensers creating mud
- `dispenserWaxesCopper`: Toggle dispensers waxing copper

## Arrow GameRules

<br>

- `tippedArrowsEnabled`: Toggle tipped arrows
- `fireResistanceTippedArrow`: Toggle tipped arrows having fire resistance
- `harmingTippedArrow`: Toggle tipped arrows having harming
- `healingTippedArrow`: Toggle tipped arrows having healing
- `invisibilityTippedArrow`: Toggle tipped arrows having invisibility
- `leapingTippedArrow`: Toggle tipped arrows having leaping
- `luckTippedArrow`: Toggle tipped arrows having luck
- `nightVisionTippedArrow`: Toggle tipped arrows having night vision
- `poisonTippedArrow`: Toggle tipped arrows having poison
- `regenerationTippedArrow`: Toggle tipped arrows having regeneration
- `slowFallingTippedArrow`: Toggle tipped arrows having slow falling
- `slownessTippedArrow`: Toggle tipped arrows having slowness
- `strengthTippedArrow`: Toggle tipped arrows having strength
- `swiftnessTippedArrow`: Toggle tipped arrows having swiftness
- `turtleMasterTippedArrow`: Toggle tipped arrows having turtle master
- `waterBreathingTippedArrow`: Toggle tipped arrows having water breathing
- `weaknessTippedArrow`: Toggle tipped arrows having weakness
- `spectralArrowsEnabled`: Toggle spectral arrows

## Advancement GameRules

<br>

- `advancementsEnabled`: Toggle advancements
- `adventureAdvancementAdventure`: Toggle the adventure advancement 'Adventure'
- `adventureAdvancementSweetDreams`: Toggle the adventure advancement 'Sweet Dreams'
- `adventureAdvancementAdventuringTime`: Toggle the adventure advancement 'Adventuring Time'
- `adventureAdvancementWhatADeal`: Toggle the adventure advancement 'What a Deal'
- `adventureAdvancementStarTrader`: Toggle the adventure advancement 'Star Trader'
- `adventureAdvancementMonsterHunter`: Toggle the adventure advancement 'Monster Hunter'
- `adventureAdvancementMonstersHunted`: Toggle the adventure advancement 'Monsters Hunted'
- `adventureAdvancementTakeAim`: Toggle the adventure advancement 'Take Aim'
- `adventureAdvancementThrowawayJoke`: Toggle the adventure advancement 'A Throwaway Joke'
- `adventureAdvancementVeryFrightening`: Toggle the adventure advancement 'Very Very Frightening'
- `adventureAdvancementHiredHelp`: Toggle the adventure advancement 'Hired Help'
- `adventureAdvancementSniperDuel`: Toggle the adventure advancement 'Sniper Duel'
- `adventureAdvancementPostmortal`: Toggle the adventure advancement 'Postmortal'
- `adventureAdvancementOldBetsy`: Toggle the adventure advancement 'Ol' Betsy'
- `adventureAdvancementWhosThePillagerNow`: Toggle the adventure advancement 'Who's the Pillager Now'
- `adventureAdvancementTwoBirdsOneArrow`: Toggle the adventure advancement 'Two Birds One Arrow'
- `adventureAdvancementArbalistic`: Toggle the adventure advancement 'Arbalistic'
- `adventureAdvancementVoluntaryExile`: Toggle the adventure advancement 'Voluntary Exile'
- `adventureAdvancementHeroOfVillage`: Toggle the adventure advancement 'Hero of the  Village'
- `adventureAdvancementStickySituation`: Toggle the adventure advancement 'Sticky Situation'
- `adventureAdvancementBullseye`: Toggle the adventure advancement 'Bullseye'
- `adventureAdvancementLightAsRabbit`: Toggle the adventure advancement 'Light As a Rabbit'
- `adventureAdvancementSurgeProtector`: Toggle the adventure advancement 'Surge Protector'
- `adventureAdvancementIsItABird`: Toggle the adventure advancement 'Is It a Bird'
- `adventureAdvancementIsItABalloon`: Toggle the adventure advancement 'Is It a Balloon'
- `adventureAdvancementSoundOfMusic`: Toggle the adventure advancement 'The Sound of Music'
- `adventureAdvancementIsItAPlane`: Toggle the adventure advancement 'Is It a Plane'
- `adventureAdvancementCavesAndCliffs`: Toggle the adventure advancement 'Caves And Cliffs'
- `adventureAdvancementItSpreads`: Toggle the adventure advancement 'It Spreads'
- `adventureAdvancementSneak100`: Toggle the adventure advancement 'Sneak 100'
- `adventureAdvancementRespectingTheRemnants`: "Adventure advancement 'respecting the remnants'
- `adventureAdvancementCarefulRestoration`: "Adventure advancement 'careful restoration'
- `adventureAdvancementThePowerOfBooks`: "Adventure advancement the 'power of books'
- `husbandryAdvancementSmellsFunny`: Toggle the husbandry advancement 'smells funny'
- `husbandryAdvancementLittleSniffs`: Toggle the husbandry advancement 'little sniffs'
- `husbandryAdvancementPlantingThePast`: Toggle the husbandry advancement 'planting the past'
- `husbandryAdvancementCraftingANewLook`: Toggle the husbandry advancement 'crafting a new look'
- `husbandryAdvancementSmithingWithStyle`: Toggle the husbandry advancement 'smithing with style'
- `husbandryAdvancementHusbandry`: Toggle the husbandry advancement 'Husbandry'
- `husbandryAdvancementSeedyPlace`: Toggle the husbandry advancement 'A Seedy Place'
- `husbandryAdvancementParrotsAndBats`: Toggle the husbandry advancement 'The Parrots And Tje Bats'
- `husbandryAdvancementBalancedDiet`: Toggle the husbandry advancement 'A Balanced Diet'
- `husbandryAdvancementSeriousDedication`: Toggle the husbandry advancement 'Serious Dedication'
- `husbandryAdvancementBestFriends`: Toggle the husbandry advancement 'Best Friends Forever'
- `husbandryAdvancementTwoByTwo`: Toggle the husbandry advancement 'Two By Two'
- `husbandryAdvancementFishyBusiness`: Toggle the husbandry advancement 'Fishy Business'
- `husbandryAdvancementTacticalFishing`: Toggle the husbandry advancement 'Tactical Fishing'
- `husbandryAdvancementCutestPredator`: Toggle the husbandry advancement 'Cutest Predator'
- `husbandryAdvancementHealingFriendship`: Toggle the husbandry advancement 'The Healing Power of Friendship'
- `husbandryAdvancementCompleteCatalogue`: Toggle the husbandry advancement 'A Complete Catalogue'
- `husbandryAdvancementBeeOurGuest`: Toggle the husbandry advancement 'Bee Our Guest'
- `husbandryAdvancementWaxOn`: Toggle the husbandry advancement 'Wax On'
- `husbandryAdvancementWaxOff`: Toggle the husbandry advancement 'Wax Off'
- `husbandryAdvancementBukkit`: Toggle the husbandry advancement 'Bukkit Bukkit'
- `husbandryAdvancementSquadHopsIntoTown`: Toggle the husbandry advancement 'When the Squad Hops Into Town'
- `husbandryAdvancementPowersCombined`: Toggle the husbandry advancement 'With Our Powers Combined'
- `husbandryAdvancementBeelocation`: Toggle the husbandry advancement 'Total Beelocation'
- `husbandryAdvancementFloatsYourGoat`: Toggle the husbandry advancement 'Whatever Floats Your Goat'
- `husbandryAdvancementGlowAndBehold`: Toggle the husbandry advancement 'Glow And Behold'
- `husbandryAdvancementFriendInMe`: Toggle the husbandry advancement 'You've Got a Friend In Me'
- `husbandryAdvancementBirthdaySong`: Toggle the husbandry advancement 'Birthday Song'
- `netherAdvancementNether`: Toggle the nether advancement 'Nether'
- `netherAdvancementReturnToSender`: Toggle the nether advancement 'Return To Sender'
- `netherAdvancementTerribleFortress`: Toggle the nether advancement 'A Terrible Fortress'
- `netherAdvancementSubspaceBubble`: Toggle the nether advancement 'Subspace Bubble'
- `netherAdvancementUneasyAlliance`: Toggle the nether advancement 'Uneasy Alliance'
- `netherAdvancementSpookyScarySkeleton`: Toggle the nether advancement 'Spooky Scary Skeleton'
- `netherAdvancementWitheringHeights`: Toggle the nether advancement 'Withering Heights'
- `netherAdvancementIntoFire`: Toggle the nether advancement 'Into Fire'
- `netherAdvancementBringHomeBeacon`: Toggle the nether advancement 'Bring Home the Beacon'
- `netherAdvancementBeaconator`: Toggle the nether advancement 'Beaconator'
- `netherAdvancementLocalBrewery`: Toggle the nether advancement 'Local Brewery'
- `netherAdvancementFuriousCocktail`: Toggle the nether advancement 'A Furious Cocktail'
- `netherAdvancementHowDidWeGetHere`: Toggle the nether advancement 'How Did We Get Here'
- `netherAdvancementHiddenInDepths`: Toggle the nether advancement 'Hidden In the Depths'
- `netherAdvancementCoverInDebris`: Toggle the nether advancement 'Cover Me In Debris'
- `netherAdvancementCountryLode`: Toggle the nether advancement 'Country Lode, Take Me Home'
- `netherAdvancementCuttingOnions`: Toggle the nether advancement 'Who Is Cutting Onions'
- `netherAdvancementNotQuiteNineLives`: Toggle the nether advancement 'Not Quite Nine Lives'
- `netherAdvancementBoatHasLegs`: Toggle the nether advancement 'This Boat Has Legs'
- `netherAdvancementFeelsLikeHome`: Toggle the nether advancement 'Feels Like Home'
- `netherAdvancementHotTouristDestinations`: Toggle the nether advancement 'Hot Tourist Destinations'
- `netherAdvancementThoseWereTheDays`: Toggle the nether advancement 'Those Were the Days'
- `netherAdvancementWarPigs`: Toggle the nether advancement 'War Pigs'
- `netherAdvancementOhShiny`: Toggle the nether advancement 'Oh Shiny'
- `storyAdvancementMinecraft`: Toggle the story advancement 'Minecraft'
- `storyAdvancementStoneAge`: Toggle the story advancement 'Stone Age'
- `storyAdvancementGettingUpgrade`: Toggle the story advancement 'Getting an Upgrade'
- `storyAdvancementAcquireHardware`: Toggle the story advancement 'Acquire Hardware'
- `storyAdvancementIronPick`: Toggle the story advancement 'Isn't It Iron Pick'
- `storyAdvancementDiamonds`: Toggle the story advancement 'Diamonds'
- `storyAdvancementHotStuff`: Toggle the story advancement 'Hot Stuff'
- `storyAdvancementSuitUp`: Toggle the story advancement 'Suit Up'
- `storyAdvancementEnchanter`: Toggle the story advancement 'Enchanter'
- `storyAdvancementIceBucketChallenge`: Toggle the story advancement 'Ice Bucket Challenge'
- `storyAdvancementNotTodayThanks`: Toggle the story advancement 'Not Today, Thank You'
- `storyAdvancementCoverWithDiamonds`: Toggle the story advancement 'Cover Me With Diamonds'
- `storyAdvancementGoDeeper`: Toggle the story advancement 'We Need To Go Deeper'
- `storyAdvancementZombieDoctor`: Toggle the story advancement 'Zombie Doctor'
- `storyAdvancementEyeSpy`: Toggle the story advancement 'Eye Spy'
- `theEndAdvancementTheEnd`: Toggle the end advancement 'The End?'
- `theEndAdvancementFreeTheEnd`: Toggle the end advancement 'Free the End'
- `theEndAdvancementRemoteGetaway`: Toggle the end advancement 'Remote Getaway'
- `theEndAdvancementEndAgain`: Toggle the end advancement 'The End... Again...'
- `theEndAdvancementCityAtEnd`: Toggle the end advancement 'The City At the End of the Game'
- `theEndAdvancementYouNeedMint`: Toggle the end advancement 'You Need a Mint'
- `theEndAdvancementGreatView`: Toggle the end advancement 'Great View From Up Here'
- `theEndAdvancementSkyIsLimit`: Toggle the end advancement 'Sky's the Limit'
- `theEndAdvancementNextGeneration`: Toggle the end advancement 'The Next Generation'

## Stat GameRules

<br>

- `statsEnabled`: Toggle player statistics
- `itemStats`: Toggle counting statistics from interactions with items
- `entityKillStats`: Toggle counting statistics from killing/being killed by entities
- `timeStats`: Toggle counting statistics related to time spent
- `distanceStats`: Toggle counting statistics related to distance travelled
- `damageStats`: Toggle counting statistics related to dealing damage
- `guiBlockInteractionStats`: Toggle counting statistics from interacting with blocks' GUIs
- `generalBlockInteractionStats`: Toggle counting statistics from interacting with blocks
- `generalStats`: Toggle counting general statistics

## Entity GameRules

<br>

- `alternatePaintingsEnabled`: Toggle paintings being varied
- `albanPainting`: Toggle the painting variant 'alban' being enabled
- `aztec2Painting`: Toggle the painting variant 'aztec2' being enabled
- `aztecPainting`: Toggle the painting variant 'aztec' being enabled
- `bombPainting`: Toggle the painting variant 'bomb' being enabled
- `burningSkullPainting`: Toggle the painting variant 'burning skull' being enabled
- `bustPainting`: Toggle the painting variant 'bust' being enabled
- `courbetPainting`: Toggle the painting variant 'courbet' being enabled
- `creebetPainting`: Toggle the painting variant 'creebet' being enabled
- `donkeyKongPainting`: Toggle the painting variant 'donkey kong' being enabled
- `earthPainting`: Toggle the painting variant 'earth' being enabled
- `fightersPainting`: Toggle the painting variant 'fighters' being enabled
- `firePainting`: Toggle the painting variant 'fire' being enabled
- `grahamPainting`: Toggle the painting variant 'graham' being enabled
- `kebabPainting`: Toggle the painting variant 'kebab' being enabled
- `matchPainting`: Toggle the painting variant 'match' being enabled
- `pigscenePainting`: Toggle the painting variant 'pigscene' being enabled
- `plantPainting`: Toggle the painting variant 'plant' being enabled
- `pointerPainting`: Toggle the painting variant 'pointer' being enabled
- `poolPainting`: Toggle the painting variant 'pool' being enabled
- `seapPainting`: Toggle the painting variant 'seap' being enabled
- `skeletonPainting`: Toggle the painting variant 'skeleton' being enabled
- `skullAndRosesPainting`: Toggle the painting variant 'skull and roses' being enabled
- `stagePainting`: Toggle the painting variant 'stage' being enabled
- `sunsetPainting`: Toggle the painting variant 'sunset' being enabled
- `voidPainting`: Toggle the painting variant 'void' being enabled
- `wandererPainting`: Toggle the painting variant 'wanderer' being enabled
- `wastelandPainting`: Toggle the painting variant 'wasteland' being enabled
- `waterPainting`: Toggle the painting variant 'water' being enabled
- `windPainting`: Toggle the painting variant 'wind' being enabled
- `witherPainting`: Toggle the painting variant 'wither' being enabled
- `oldBoats`: Toggle old (pre-1.9) boats
- `dragonEggsFall`: Toggle dragon egg blocks being able to fall
- `anvilsFall`: Toggle anvil blocks being able to fall
- `concretePowderFalls`: Toggle concrete powder blocks being able to fall
- `gravelFalls`: Toggle gravel blocks being able to fall
- `sandFalls`: Toggle sand blocks being able to fall
- `pointedDripstoneFalls`: Toggle pointed dripstone blocks being able to fall
- `blocksDropXp`: Toggle blocks dropping xp
- `enderDragonsDropXp`: Toggle ender dragons dropping xp
- `furnacesDropXp`: Toggle furnaces dropping xp
- `grindstonesDropXp`: Toggle grindstones dropping xp
- `mobsDropXp`: Toggle mobs dropping xp
- `xpBottlesDropXp`: Toggle xp bottles dropping xp

## Merchant GameRules

<br>

- `infiniteTrading`: Toggle infinite trading with villagers
- `villagerDailyRestocks`: Number of times villagers restock every day
- `villagerTradingEnabled`: Toggle trading with villagers
- `piglinBarteringEnabled`: Toggle bartering with piglins
- `villagerTypesEnabled`: Toggle villagers having biome types
- `desertVillagerType`: Toggle villagers with the desert biome type
- `jungleVillagerType`: Toggle villagers with the jungle biome type
- `savannaVillagerType`: Toggle villagers with the savanna biome type
- `snowVillagerType`: Toggle villagers with the snow biome type
- `swampVillagerType`: Toggle villagers with the swamp biome type
- `taigaVillagerType`: Toggle villagers with the taiga biome type
- `villagerProfessionsEnabled`: Toggle villagers having professions
- `armourerVillagerProfession`: Toggle villagers with the armourer profession
- `butcherVillagerProfession`: Toggle villagers with the butcher profession
- `cartographerVillagerProfession`: Toggle villagers with the cartographer profession
- `clericVillagerProfession`: Toggle villagers with the cleric profession
- `farmerVillagerProfession`: Toggle villagers with the farmer profession
- `fishermanVillagerProfession`: Toggle villagers with the fisherman profession
- `fletcherVillagerProfession`: Toggle villagers with the fletcher profession
- `leatherworkerVillagerProfession`: Toggle villagers with the leatherworker profession
- `librarianVillagerProfession`: Toggle villagers with the librarian profession
- `masonVillagerProfession`: Toggle villagers with the mason profession
- `shepherdVillagerProfession`: Toggle villagers with the shepherd profession
- `toolsmithVillagerProfession`: Toggle villagers with the toolsmith profession
- `weaponsmithVillagerProfession`: Toggle villagers with the weaponsmith profession

## Biome GameRules

<br>

- `biomesEnabled`: Toggle biomes being enableds generating (plains replaces it if disabled)
- `badlandsBiome`: Toggle badlands biomes generating (plains replaces it if disabled)
- `bambooJungleBiome`: Toggle bamboo jungle biomes generating (plains replaces it if disabled)
- `beachBiome`: Toggle beach biomes generating (plains replaces it if disabled)
- `birchForestBiome`: Toggle birch forest biomes generating (plains replaces it if disabled)
- `cherryGroveBiome`: Toggle cherry grove biomes generating (plains replaces it if disabled)
- `coldOceanBiome`: Toggle cold ocean biomes generating (plains replaces it if disabled)
- `darkForestBiome`: Toggle dark forest biomes generating (plains replaces it if disabled)
- `deepColdOceanBiome`: Toggle deep cold oceans generating (plains replaces it if disabled)
- `deepDarkBiome`: Toggle deep dark biomes generating (plains replaces it if disabled)
- `deepFrozenOceanBiome`: Toggle deep frozen ocean biomes generating (plains replaces it if disabled)
- `deepLukewarmOceanBiome`: Toggle deep lukewarm ocean biomes generating (plains replaces it if disabled)
- `deepOceanBiome`: Toggle deep ocean biomes generating (plains replaces it if disabled)
- `desertBiome`: Toggle desert biomes generating (plains replaces it if disabled)
- `dripstoneCavesBiome`: Toggle dripstone caves biomes generating (plains replaces it if disabled)
- `erodedBadlandsBiome`: Toggle eroded badlands biomes generating (plains replaces it if disabled)
- `flowerForestBiome`: Toggle flower forest biomes generating (plains replaces it if disabled)
- `forestBiome`: Toggle forest biomes generating (plains replaces it if disabled)
- `frozenOceanBiome`: Toggle frozen ocean biomes generating (plains replaces it if disabled)
- `frozenPeaksBiome`: Toggle frozen peaks biomes generating (plains replaces it if disabled)
- `frozenRiversBiome`: Toggle frozen rivers biomes generating (plains replaces it if disabled)
- `groveBiome`: Toggle grove biomes generating (plains replaces it if disabled)
- `iceSpikesBiome`: Toggle ice spikes biomes generating (plains replaces it if disabled)
- `jaggedPeaksBiome`: Toggle jagged peaks biomes generating (plains replaces it if disabled)
- `jungleBiome`: Toggle jungle biomes generating (plains replaces it if disabled)
- `lukewarmOceanBiome`: Toggle lukewarm ocean biomes generating (plains replaces it if disabled)
- `lushCavesBiome`: Toggle lush caves biomes generating (plains replaces it if disabled)
- `mangroveSwampBiome`: Toggle mangrove swamp biomes generating (plains replaces it if disabled)
- `meadowBiome`: Toggle meadow biomes generating (plains replaces it if disabled)
- `mushroomFieldsBiome`: Toggle mushroom fields biomes generating (plains replaces it if disabled)
- `oceanBiome`: Toggle ocean biomes generating (plains replaces it if disabled)
- `oldGrowthBirchForestBiome`: Toggle old growth birch forest biomes generating (plains replaces it if disabled)
- `oldGrowthPineTaigaBiome`: Toggle old growth pine taiga biomes generating (plains replaces it if disabled)
- `oldGrowthSpruceTaigaBiome`: Toggle old growth spruce taiga biomes generating (plains replaces it if disabled)
- `riverBiome`: Toggle river biomes generating (plains replaces it if disabled)
- `savannaBiome`: Toggle savanna biomes generating (plains replaces it if disabled)
- `savannaPlateauBiome`: Toggle savanna plateau biomes generating (plains replaces it if disabled)
- `snowyBeachBiome`: Toggle snowy beach biomes generating (plains replaces it if disabled)
- `snowyPlainsBiome`: Toggle snowy plains biomes generating (plains replaces it if disabled)
- `snowySlopesBiome`: Toggle snowy slopes biomes generating (plains replaces it if disabled)
- `snowyTaigaBiome`: Toggle snowy taiga biomes generating (plains replaces it if disabled)
- `sparseJungleBiome`: Toggle sparse jungle biomes generating (plains replaces it if disabled)
- `stonyPeaksBiome`: Toggle stony peaks biomes generating (plains replaces it if disabled)
- `stonyShoreBiome`: Toggle stony shore biomes generating (plains replaces it if disabled)
- `sunflowerPlainsBiome`: Toggle sunflower plains biomes generating (plains replaces it if disabled)
- `swampBiome`: Toggle swamp biomes generating (plains replaces it if disabled)
- `taigaBiome`: Toggle taiga biomes generating (plains replaces it if disabled)
- `warmOceanBiome`: Toggle warm ocean biomes generating (plains replaces it if disabled)
- `windsweptForestBiome`: Toggle windswept forest biomes generating (plains replaces it if disabled)
- `windsweptGravellyHillsBiome`: Toggle windswept gravelly hills biomes generating (plains replaces it if disabled)
- `windsweptHillsBiome`: Toggle windswept hills biomes generating (plains replaces it if disabled)
- `windsweptSavannaBiome`: Toggle windswept savanna biomes generating (plains replaces it if disabled)
- `woodedBadlandsBiome`: Toggle wooded badlands biomes generating (plains replaces it if disabled)
- `basaltDeltasBiome`: Toggle basalt deltas biomes generating (nether wastes replaces it if disabled)
- `crimsonForestBiome`: Toggle crimson forest biomes generating (nether wastes replaces it if disabled)
- `soulSandValleyBiome`: Toggle soul sand valley biomes generating (nether wastes replaces it if disabled)
- `warpedForestBiome`: Toggle warped forest biomes generating (nether wastes replaces it if disabled)
- `endBarrensBiome`: Toggle end barrens biomes generating (the end replaces it if disabled)
- `endHighlandsBiome`: Toggle end highlands biomes generating (the end replaces it if disabled)
- `endMidlandsBiome`: Toggle end midlands biomes generating (the end replaces it if disabled)
- `smallEndIslandsBiome`: Toggle small end islands biomes generating (the end replaces it if disabled)

## Misc GameRules

<br>

- `recipeBookEnabled`: Toggle the recipe book being enabled
