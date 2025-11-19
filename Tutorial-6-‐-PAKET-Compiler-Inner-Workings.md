# PAKET Engine Tutorial 6: PAKET Compiler Inner Workings

In this tutorial, rather than building a game, what we will do is to learn how does the PAKET compiler actually work. This tutorial is only necessary for those developers who are interested in creating custom assembler methods for their games, or for those who are looking to contribute to the PAKET compiler/engine codebase.

We will organize it by the many stages of the compilation process, explaining what is going on at every stage. The compilation process is just a pipeline with many stages, which we will explain sequentially. Get ready, because this is a long tutorial! Probably no one will read the whole thing, but it is more designed as a reference.


## Step 1: Parsing flags (`PAKET.main`)

...

## Step 2: Initialize PAKGame

...

## Step 3: Create Output Folders

...

## Step 4: Parse .pak Files (`PAKET.processPAKFile`)

...

## Step 5: Compile the Game (`PAKETCompiler.compileGame`)

...

## Step 5.1: Initialize Optimizers

...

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

...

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


