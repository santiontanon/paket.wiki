# PAKET Engine Tutorial 6: PAKET Compiler Inner Workings

In this tutorial, rather than building a game, what we will do is to learn how does the PAKET compiler actually work. This tutorial is only necessary for those developers who are interested in creating custom assembler methods for their games, or for those who are looking to contribute to the PAKET compiler/engine codebase.

We will organize it by the many stages of the compilation process, explaining what is going on at every stage. The compilation process is just a pipeline with many stages, which we will explain sequentially. Get ready, because this is a long tutorial! Probably no one will read the whole thing, but it is more designed as a reference.


## Step 1: Parsing flags (`PAKET.main`)

The first step when compiling a game is to parse the command line flags, which configure things like:
* Input .pak file
* Platform (CPC, MSX, etc.)
* Compressor to use (zx0/pletter).
* Message level (whether you want to see all the details, `-info`; less info, `-diggest`; or not produce output at all, `-quiet`).
* Optimizer configuration: as we will describe below in more detail in Step 5.1, PAKET attempts to optimize the space data uses when in RAM. However, optimization is slow (it can easily take several minutes for a decently-sized game. Thus, make sure to configure this as it best suits your game.
* SFX player
* Game language
* etc.

The flags are parsed and their values are used to modify the default options stored in the `PAKETConfig` class instance used by the compiler. If you are interested in expanding the compiler with new options, please create new fields in that class, which you can then modify when parsing the flags.

The meaning of some flags might be tricky to understand unless some of the internals of the engine are known. So, we will be explaining most of the flags in the subsections below.


## Step 2: Initialize PAKGame

As we will see below, compilation happens by first parsing all the .pak files, and then using all the parsed information to generate a game binary. When parsing the .pak files, all the information in them (all the rooms, objects, items, scripts, etc.) is stored in the following classes:
* `PAKGame`: this stores all the game content (rooms, rules, etc.)
* `PAKETConfig`: this stores configuration options, which affect the compilation process, but not necessarily the game content. There are a few pieces of information which fall in between, and those were placed in either `PAKGame` or `PAKETConfig` (such as which SFX player to use). 
* `Platform`: there are some game configuration and content options, such as the game palette, which are platform specific. For example, MSX1 computers do not allow redefining the color palette. Another example are the screen configuration options (which in MSX involve setting the screen number, but in amstrad CPC involves setting video memory addresses, screen width, etc.). All of this information is stored in the platform class. There are specific classes for each supported platform (CPC, CPC6128, MSX, etc.). If you are interested in adding support for a new platform you will want to create a class that extends from `Platform` and that implements all the platform-specific functionality the compiler needs.

Moreover, `PAKETConfig` is modified via flags, while `PAKGame` and `Platform` are modified via the information in the .pak files.

In this step, all that is done is to create a new empty instance of `PAKGame` and `Platform`, which the default options.


## Step 3: Create Output Folders

Based on the command line arguments, the output folder path is determined and created if it does not exist. The compiler will just overwrite the existing build folder if one is already in place. It is totally safe to delete the resulting build folder, as it can always just be recreated again by recompiling the game. However, notice that if you are using the optimizers in the compiler (which are slow), their state is cached in the build folder. So, if you delete the build folder, this cached state will be lost, and they will have to be re-run, which might be slow.


## Step 4: Parse .pak Files (`PAKET.processPAKFile`)

The next step is to parse the main .pak file. This is done by the `PAKET.processPAKFile` function, which will recursively be called for any additional .pak file included in the project. As explained above, the result of parsing .pak files is stored in the instance of `PAKGame` that the compiler uses. If you want to extend the compiler, adding any additional custom command, you will have to modify the `PAKET.processPAKFile` function.

As mentioned above, all the information parsed is stored in `PAKGame` and `Platform`.

If there are syntax errors or any other error detected during compilation, the compiler will stop and throw an error at this point.


## Step 5: Compile the Game (`PAKETCompiler.compileGame`)

Once all the information in the .pak files is parsed. The compiler is ready to start processing all the information to generate the game binary. This is the most complex step, and is divided in a long list of sub-steps. Let's go through them one by one.


## Step 5.1: Initialize Optimizers

... [explain optimization process, what data is optimized, and the meaning of banks, and how to configure them with flags]

## Step 5.2: Instantiate Target Platform

...

## Step 5.3: Initialize Password Save System

...

## Step 5.4: Get Player Object Properties

...

## Step 5.5: Generate Color Palettes

...

## Step 5.6: Generate Tile Data (`PAKETCompiler.generateTileData`)

...

## Step 5.7: Generate Font Data (`PAKFont.saveToAssemblerBinary`)

...

## Step 5.8: Generate Text Data (`PAKETCompiler.generateTextData`)

...

## Step 5.9: Generate Music Data (`PAKETCompiler.generateSongData`)

...

## Step 5.10: Generate SFX Data (`PAKETCompiler.generateSFXData`)

...

## Step 5.11: Instantiate Song Source Files (`PAKETCompiler.instantiateSongSourceFiles`)

...

## Step 5.12: Generate Cutscene Data (`PAKETCompiler.generateCutsceneImageData`)

...

## Step 5.13: Generate GUI Data

...

## Step 5.14: Generate Item Data (`PAKETCompiler.generateItemData`)

...

## Step 5.15: Generate Object Type Data (`PAKETCompiler.generateObjectTypeBanks`)

...

## Step 5.16: Generate Room Data (`PAKETCompiler.generateRoomData`)

...

## Step 5.17: Identify Scripting Language (`PAKETCompiler.identifyingMinimalScriptLanguage`)

...

## Step 5.18: Generate Dialogue Data (`PAKETCompiler.generateDialogueData`)

...

## Step 5.19: Generate Global Rule Data

...

## Step 5.20: Maybe Generate Password Savegame Data

...

## Step 5.21: Gather Bounds for Buffer Sizes

...

## Step 5.22: Instantiate Assembler Pattern Variables

...

## Step 5.23: Generate Assembler Code for Game Variable Initialization

...

## Step 5.24: Prepare Game Video Mode (`PAKETCompiler.screenVariables`)

...

## Step 5.25: Memory Allocation (`PAKETCompiler.MemoryAllocation`)

... [explain page0-data flag] 


## Step 5.26: Prepare Additional User-Defined Assembler Files

...

## Step 5.27: Prepare additional User-Defined Binary Files

...

## Step 5.28: Find User-Defined Assembler Functions

...

## Step 5.29: Generate Game Assembler Code

...

## Step 5.30: Generate Binary (MDL)

...


