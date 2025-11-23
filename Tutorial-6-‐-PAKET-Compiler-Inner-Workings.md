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

Text, object, room and tile data use a lot of space in RAM. So, the PAKET engine attempts to optimize this to save space and be able to fit a larger game in memory. The idea is the following:
* Imagine that we are creating a game to be loaded from tape, and which has 8kb of text data in a game. Imagine also that if we compress this text, it compresses to, say, 4kb.
* If we were to just store the text uncompressed, we would use 8kb of space in the tape, and 8kb of space in RAM, and that's it.
* If we were to just compress it, we would use 4kb of space in the tape, but then in RAM, we would have a problem. Because compressed text is unusable unless we decompress it, and decompressing it again uses 8kb of space. So, we would need to store the 4kb of compressed text *and* also have a free 8kb buffer where we can decompress the text to when needed. So, this is not very useful, as we still need those 8kb of RAM free.
* What the PAKET engine does is something different. The idea is to break the text data into "banks" of a given size, for example 1kb. Now, we could group all our text data into 8 banks, each of 1kb and compress each separately. It is well known that compressing smaller files is harder. So, maybe when compressing each bank separately or text now compresses to maybe 5kb instead of the original 4kb if we were to compress it all in one go. But this is ok, since now, if we want to use the text, we only need to decompress one bank, hence needing only 5kb + a 1kb buffer. This has saved us 2kb in RAM: from "8kb when having the whole text uncompressed" to "5kb of compressed text + 1kb buffer when compressing by banks". This is what the PAKET engine does.
* Now you would say: and what does compression have to do with "optimization"? The optimizers that the PAKET engine use have the purpose of optimizing how the different data items (text, tiles, objects, rooms) are grouped together in these banks, so that they compress as much as possible. For example, imagine that there are two sentences in the game, one of which says "Look! What's that? A key?", and the other says "Look! What's there? A door?". Clearly these two sentences are similar, and if you were to put them in the same bank, we would get good compression. But if you put them in separate banks, the compressor cannot exploit the commonalities. So, the optimizers explore the different possibilities of assigning items to different banks, trying to optimize compression size. This technique was used in earlier CPC games we developed and was very useful. You can read more about how we did this for Phantomas 2.0 [here](https://santiontanon.blogspot.com/2019/02/space-saving-techniques-in-phantomas-20.html).

### What data is optimized for compression?

There are four different types of data that are optimized (in reality 5, since music might also be optimized, but that is done in a different way, and will be explained later):
* *Text*: the compiler collects every single sentence used in the game into a list, removing duplicates. This set of sentences is what is then allocated into banks and compressed. Internally, the assembler code of the engine does not refer to text sentences with pointers, but as "sentence 4, from bank 5" (so, it's two 1 byte numbers). When a text sentence needs to be rendered, we first decompress the bank where the sentence is stored into a decompression buffer (the engine has a `general_buffer` that it uses for may of these decompression operations), and then the wanted sentence is extracted from there. The flag `-text-bank-size` determines the size of each of the banks in bytes. The larger the bank size, the better the compression, but the slower the decompression (as a whole bank has to be decompressed for a single sentence). Also, the decompression buffer will be larger, so, it is sometimes a tradeoff. We found that bank sizes between 512 - 1024 bytes are usually the sweet spot (default is 512).
* *Rooms*: each room in the game contains information such as dimensions, screen position, room flags, tile maps, collision, list of object instances and rules. Rooms are compressed also together into banks. The size of each bank can be changed with the `-rooms-per-bank` flag. By default this size is "1" (i.e., 1 room per bank, and hence just compress each room separately). At run time, when loading a room, the corresponding room bank is decompressed into the `general_buffer`, and then the specific room within the bank is copied to the current room structure.
* *Object Types*: all the object types used in the game are also allocated to banks, and then compressed. The bank size is set with the `-objects-per-bank` flag, the size is set in number of objects, rather than bytes. By default, banks are of size 4. At run time, when a new room is loaded, the different object types used in that one room are first decompressed (one by one) into the `general_buffer`, and then th enecessary object types are copied into a separate buffer called `tiles_and_object_type_data_buffer`. This buffer is shared between the background tiles and the object types (some rooms might have a smaller number of different tiles, but more object types, and viceversa). Notice that the number of different object types and tiles that you use in a room at once determines the size of this buffer (this is computed by the compiler when compiling the game). You can check the value of the `ROOM_TILES_OBJECT_COMBINED_BUFFER_SIZE` constant in the generated assembler code to see the size that the compiler has assigned for your game.
* *Tiles*: the room backgrounds are made out of tiles. In the room structure, the tile layer is just a "width * height" array with one byte per tile, indicating which tile goes in each position. The lower 7 bits of this byte indicate the tile number, and the most significant bit indicates if the tile is "flipped" (since this happens often, the compiler identifies if any tile is a flipped version of another, to reduce the number of tiles stored in the game; flipped tiles are generated at runtime procedurally and the game author does not need to worry about this, it happens automatically). This means that we can only have 128 different tiles per room (ignoring flipped tiles), but a game might have a much larger set of tiles, say 500, that the graphic artist has defined. In order to allow for this, the engine divides all the tiles that the game uses into "bank sets". Each "bank set" has at most 128 tiles, and each room specifies which of the different bank sets it uses. The engine tries to divide the tiles into bank sets as well as possible, but it might be possible that some tile has to be replicated into more than one bank set, since it is used by many different rooms, which use different bank sets (again, this process is automatic, and the game author does not need to worry about any of this). Then, each bank set is compressed separately, by assigning tiles into tile banks, of size 16 (16 tiles per bank). When a new room is loaded, like for object types, the different tile banks needed are decompressed into the `general_buffer` one by one, and the used tiles copied to the `tiles_and_object_type_data_buffer` (is it at this point that if one of the tiles used is "flipped", it will be synthesized and inserted into the `tiles_and_object_type_data_buffer`.

The following diagram attempts to illustrate the information presented above:

<img width="1280" alt="PAKET-compression" src="https://github.com/user-attachments/assets/bd00930a-7960-4856-97b8-be297adf3dbd" />


### How the optimization process works?

There are two possibilities for optimization, for each of the 4 categories of data above:
* *No optimization* (if the number of optimization steps for any of the above is set to 0): in this case, a heuristic is used to group items into banks using a simple [edit distance](https://en.wikipedia.org/wiki/Edit_distance) to group together things that have low edit distance. This is done with the `PAKETOptimizer.heuristicCompressionOrder` method. This method is very fast, but it's not as good as direct optimization.
* *Optimization*: for any of the categories of data for which the number of optimization steps is set to > 1. This is what happens: 
  * The optimizer state is initialized (from scratch if compiling for the first time, or if there are changes to the data), or using the last optimization step otherwise.
  * As many optimization steps as requested are executed. Notice that this can be a very slow process. For example, for "The Key", text optimization takes ~1 minute per step. If in one optimization step, no improvements are seen, then optimization stops, and is skipped from that point on, making compilation faster.

An optimization step work as follows:
* Two compressors are used: the target compressor (ZX0 by default), and a fast compressor (Pletter by default). This is because Pletter is much faster, and during optimization we need to compress things many times. If ZX0 is used as the "fast compressor", the process would take much longer. It is possible that the order that makes Pletter compress more is different than the one that makes ZX0 compress more. So, this process is not perfect, but it is a good enough approximation.
* Optimization starts by computing the size of the data compressed by both the target and the fast compressor using the current best order (or the initial order of this is the first time the optimizer is executed).
* Assuming there are `n` items:
  * For every possible pair of indexes `i`, `j`, such that `0 < i < j < n`:
  * swap item `i` with item `j`: this potentially changes the banks where items `i` and `j` are located.
  * recompute the compressed size with the fast compressor after the swap.
  * if compression size is reduced, keep the swap.
  * if compression size does not change, keep the swap with 50% chance.
  * if compression size increases, discard the swap and put elements `i` and `j` where they were before.
* After all possible pairs of indexes have been tried, we recompute the size of the compressed data using the target compressor. If it's better than the initial size at the beginning of the step, then the new order is kept. Otherwise, the initial order is kept and no more optimization steps will be done in future compilations.
* Notice that the process above does not try all possible `n!` permutations of the data. But that would be impractical. So, this "greedy" search approach seems to produce good results in practice.


### What happens in "Step 5.1: Initialize Optimizers"?

Now that we understand how optimizers work, this step just initializes the optimizers for text, objects, rooms and tiles. It first looks to see if there is a state file in the build folder from previous runs of the optimizer. If not, then the optimizer is initialized from scratch. If such state is found, the optimizer tries to load it so that we start from that point. Also, if the items to optimize in the file do not match the current ones we are optimizing (i.e., if something has changed in the game), then the optimizer is also initialized from scratch.


## Step 5.2: Instantiate Target Platform

Each target platform (CPC, MSX, etc.) might have specific features that have to be dealt with in a case-by-case basis, and it is not trivial to write general code that handles all platforms. Because of this, the PAKET compiler puts all the platform-specific code inside of a [`Platform`](https://github.com/santiontanon/paket/blob/main/src/paket/platforms/Platform.java) class. At the moment of writing this text, there were 4 supported platforms: CPC, CPC6128, MSX and MSXMegaROM. Each platform contains code to handle tasks such as:
* Managing color palettes: as each platform has different palette types, sizes, etc.
* Convert graphic data to bytes: each platform requires saving data in different formats. For example, in MSX, tiles are stored by representing the "pattern" and the "attributes" separately, while in CPC, these are stored together. 
* Generate any code/constants related to video memory handling.
* Manage platform-specific script arguments (e.g. for text printing, clearing screen, etc.)
* Memory allocation

In you want to add a new platform. I recommend taking a look at the current [CPC](https://github.com/santiontanon/paket/blob/main/src/paket/platforms/CPC.java) and [MSX](https://github.com/santiontanon/paket/blob/main/src/paket/platforms/MSX.java) platform implementation, and reimplement that functionality for your platform of choice. Notice that, in addition to implementing your new platform class, you will also have to implement the engine in assembler for your target platform (and put the assembler code for your new platform [here](https://github.com/santiontanon/paket/tree/main/src/paket/templates)).

In this step, the corresponding platform class, according to the input flags is instantiated for later use.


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


