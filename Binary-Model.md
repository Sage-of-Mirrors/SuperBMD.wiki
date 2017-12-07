The Binary Model (BMD) format is part of Nintendo's J3D library, which they used in first-party games developed for the GameCube and the Nintendo Wii. The earliest known usage of the BMD format is in the GameCube's BIOS, where it is used for both the boot animation and the menu background. These models carry the [magic](https://github.com/Sage-of-Mirrors/SuperBMD/wiki/Format-Specification#magic) `J3D1bmd1`, confirming that they are from the earliest version of the format.

BMD later appeared in <i>Luigi's Mansion</i> (GameCube, 2001), though it was only used for models that required complex rendering effects. *Luigi's Mansion* primarily relies on the BIN format for map models and the MDL format for skinned character meshes. These formats appear to be distinct from BMD, and may have been developed before it was created.

The following games are known to use BMD as their primary model format:

* <i>Super Mario Sunshine</i> (GameCube, 2002)
* <i>Mario Kart: Double Dash!!</i> (GameCube, 2003)
* <i>Pikmin 2</i> (GameCube, 2004)
* <i>The Legend of Zelda: Twilight Princess</i> (GameCube, 2006)

## BDL
A second version of the format, called BDL, was also developed. This format includes an additional section of data, MDL3, which contains graphic display lists for the GameCube's graphics hardware. These display lists consist of [Bypass Raster State (BP)](http://hitmen.c02.at/files/yagcd/yagcd/chap5.html#sec5.11.1) commands and [Transform Unit (XF)](http://hitmen.c02.at/files/yagcd/yagcd/chap5.html#sec5.11.4) commands, and together with the model's materials, augment how the model is rendered. This is the only difference between BMD and BDL; a BDL can be properly loaded and rendered as a BMD with minor adjustments.

<i>The Legend of Zelda: The Wind Waker</i> was the first game to make use of BDL. It began development using BMD, but for an unknown reason, the developers switched to BDL half way through the game's development. While some earlier meshes are still in the BMD format, the majority of them are stored as BDLs. BDL was later used as the main model format in the <i>Super Mario Galaxy</i> games.

The following games are known to use BDL as their primary format:

* <i>The Legend of Zelda: The Wind Waker</i> (GameCube, 2002)
* <i>Super Mario Galaxy</i> (Nintendo Wii, 2007)
* <i>Super Mario Galaxy 2</i> (Nintendo Wii, 2010)