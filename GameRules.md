# GameRules

A few of this mod's features (any miscalleneous features) are controlled through the usage of Minecraft gamerules. All features should be vanilla by default, therefore any vanilla discrepancies are a BUG, and should be reported.

## GameRules

- `raidWavesEasy`: The number of waves in a raid on easy difficulty
- `raidWavesNormal`: The number of waves in a raid on normal difficulty
- `raidWavesHard`: The number of waves in a raid on hard difficulty
- `recipeBookEnabled`: Toggle the recipe book being enabled

## Working with GameRules

Before you see the list, you should know how to work with the gamerules, in case this is your first time using them.

To toggle GameRules before world creation, you need to open the menu on the world creation screen. On the left are the GameRule names. Hover your mouse over them to see a description (not all vanilla GameRules have a description, but all added by this mod do). On the right are the default values of the GameRules. If the GameRule is a boolean, click on the button to toggle between `true` and `false`. If it is an integer, click on the box, and edit the number there.

GameRules inside the world use commands. To get the current value of a GameRule, run the command `/gamerule gameruleName`. If you wish to change the value of the gamerule, run the command `/gamerule gameruleName newValue`. Integer gamerules may have limits (e.g. must be between 1 and 15). If you try to set those to a value outside of that range, you will get an error that will state this limit.

## Migration

This mod used to have ~990 gamerules up to and including version v2.4.1. Now, most of these have been moved to two other configuration systems. This mod tries to migrate those rules to the new systems. However, this is not always successful. If you are concerned that this was not correct, please reset your configuration and re-configure your game. You can also disable migration altogether in the client config, if you are running the mod in singleplayer.

### Won't migrate

This mod does not even attempt to migrate some options, due to complexity.

<details>
    <summary> Mob Categories </summary>

    monsterSpawning
    creatureSpawning
    ambientSpawning
    axolotlSpawning
    glowsquidSpawning
    waterCreatureSpawning
    waterAmbientSpawning
    monstersDespawn
    creaturesDespawn
    ambientDespawn
    axolotlsDespawn
    glowsquidsDespawn
    waterCreaturesDespawn
    waterAmbientDespawn
    monsterMaxDespawn
    creatureMaxDespawn
    ambientMaxDespawn
    axolotlMaxDespawn
    glowsquidMaxDespawn
    waterCreatureMaxDespawn
    waterAmbientMaxDespawn
    monsterMinDespawn
    creatureMinDespawn
    ambientMinDespawn
    axolotlMinDespawn
    glowsquidMinDespawn
    waterCreatureMinDespawn
    waterAmbientMinDespawn
</details>

<details>
    <summary> Enchantments </summary>

    aquaAffinityEnchantment
    baneOfArthropodsEnchantment
    blastProtectionEnchantment
    channelingEnchantment
    depthStriderEnchantment
    efficiencyEnchantment
    featherFallingEnchantment
    fireAspectEnchantment
    fireProtectionEnchantment
    flameEnchantment
    fortuneEnchantment
    frostWalkerEnchantment
    impalingEnchantment
    infinityEnchantment
    knockbackEnchantment
    lootingEnchantment
    loyaltyEnchantment
    luckOfTheSeaEnchantment
    lureEnchantment
    mendingEnchantment
    multishotEnchantment
    piercingEnchantment
    powerEnchantment
    projectileProtectionEnchantment
    protectionEnchantment
    punchEnchantment
    quickChargeEnchantment
    respirationEnchantment
    riptideEnchantment
    sharpnessEnchantment
    silkTouchEnchantment
    smiteEnchantment
    soulSpeedEnchantment
    sweepingEnchantment
    swiftSneakEnchantment
    thornsEnchantment
    unbreakingEnchantment
    bindingCurse
    vanishingCurse
    enchantmentsEnabled
</details>

<details>
    <summary> Placed Features </summary>

    endVegetation
    netherVegetation
    oceanVegetation
    overworldVegetation
    undergroundVegetation
    amethystGeodeGeneration
    basaltBlackstoneGeneration
    desertWellGeneration
    dripstoneGeneration
    dungeonGeneration
    endFeaturesGeneration
    fossilGeneration
    glowstoneGeneration
    iceGeneration
    lavaLakeGeneration
    magmaGeneration
    netherFireGeneration
    netherOreGeneration
    oceanFloorGeneration
    oreGeneration
    sculkGeneration
    springGeneration
    treeGeneration
    endPillarCageGeneration
</details>

<details>
    <summary> Block Factors </summary>

    defaultBlockFrictionFactor
    iceFrictionFactor
    slimeFrictionFactor
    defaultBlockSpeedFactor
    soulSandSpeedFactor
    honeyBlockSpeedFactor
    defaultBlockJumpFactor
    honeyBlockJumpFactor
</details>

<details>
    <summary> Misc. </summary>

    mobsBurnInSunlight
    mobAttackKnockback
    knockbackEnabled
</details>

### Don't exist

The rules `monsterMaxLightLevel` and `minSpawnDistance` were removed from the mod because the code doesn't work for them.
