# PAKET Compiler

The PAKET Compiler is a Java tool that takes as input a game definition (.pak) file, and generates a binary that can be loaded directly on an 8 bit platform. For example, when compiling for CPC, it generates .cdt and .dsk files, and when compiling for MSX, it generates a .rom file.  
  
Given the PAKET.jar file, you can call the compiler as follows:  

    
    java -cp:PAKET.jar compiler.PAKET [game definition file] [platform] [language] [destination folder] [options]
        

For example:

    
    java -cp:PAKET.jar compiler.PAKET data/game.pak cpc es output/cpc
        

Currently only "cpc", "cpc6128", "msx", "msxmegarom", "msx-wt", "msxmegarom-wt" are supported as platforms (see the [platforms](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Platforms) section above for more details):  
  
**Options**:

*   \-fb \[folder\]: fallback data folder. If a file cannot be found on the same folder as the game definition file, fallback folders are searched. This is useful for having a game defined for a platform in one folder, and defining it for another platform on a separate folder, but leaving the files that are the same only in the original folder, to avoid replication. Coordinates across MSX/CPC platforms differ in their x coordinate, but you could make two versions, one for CPC464 and one for CPC6128 and you might want to have some custom files for one of them.
*   \-compressor \[zx0/pletter\]: choose which compressor to use (default zx0).
*   \-quiet: turns off all console output during compilation of the game.
*   \-diggest: only prints summary messages during compilation (default).
*   \-info: prints all messages during compilation.
*   \-text-opt \[number\]: sets the number of optimization passes over text banks (default 0). The larger, the better optimization achieved (diminishing returns after 4-5 iterations).
*   \-object-opt \[number\]: sets the number of optimization passes over object banks (default 0). The larger, the better optimization achieved (diminishing returns after 4-5 iterations).
*   \-room-opt \[number\]: sets the number of optimization passes over room banks (default 0). If rooms-per-bank == 1, this parameter has no effect. The larger, the better optimization achieved (diminishing returns with more iterations).
*   \-tile-opt \[number\]: sets the number of optimization passes over tile banks (default 0). The larger, the better optimization achieved (diminishing returns with more iterations).
*   \-no-song-opt: deactivates song splitting optimization. When there is more than one song in a game, the PAKET compiler compresses each song, and only the one being played is decompressed into a RAM buffer. Since the RAM buffer needs to be large enough for fitting a whole song, sometimes it is worth splitting a song into several parts (which will be played in succession), to make this RAM buffer smaller. Each part is compressed less efficiently, but it often compensates. This is done automatically by the compiler, but takes a few seconds. So, if you don't want this feature, turn it off with the "-no-song-opt" flag. Also, for now, only songs that do not contain any "PlaySong" command can be optimized this way. **Note:** song splitting might cause audio issues when changing rooms it it just happens that a player changes room at the exact moment when a song is changing from one part to another. If this risk is acceptable in your game, leave the default option on. But if you do not want to take chances with audio glitches, use -no-song-opt to be safe (at the cost of probably using more space).
*   \-text-bank-size \[number\]: size of each text bank (default 768). Larger means better compression, but slower to get text during gameplay. Set the right value for your game, but a value between 512 and 1024 is recommended. Notice that you might have to delete the "PAKETOptimizerState-text\*" files in the "build" folder for this to have an effect in case optimization had already converged.
*   \-objects-per-bank \[number\]: sets the number of object to compress per bank (default 4). Find a tradeoff that minimizes space in your game (4 tends to work well).
*   \-rooms-per-bank \[number\]: sets the number of rooms to compress per bank (default 1). Only 1 and 2 are supported values for now (find the best for your game).
*   \-sfx-player \[pak/ayfx\]: selects which sfx player to use in the generated binary (default 'pak'). See below for differences.
*   \-partial-localization: use this flag if the localization file for the language you are compiling for only specifies changes for a subset of text strings, instead of all of them. By default, if a text string is missing in the localization file, compilation will stop with an error.
*   \-page0-data \[amount\]: \[cpc6128/msxmegarom platforms only\] In some platforms, by default, the compiler uses RAM/MegaROM page 0 for code only, but there might be space left (it is hard to determine how much before compiling the game, hence no data is allocated there by default). If you set this to > 0, the compiler will try to use that space if there are any blocks that fit.
*   \-rle-ls: \[cpc/cpc6128 platforms only\] use RLE to encode the loading screens in the .cdt and .dsk files so that they use less space. Note: using RLE during tape loading pushes the timing of loading from tape a bit to the limit, and the game might not load in some old tape players (should be fine in emulators). So, use this with care. It is safe to use for .dsk games.
*   \-transparent-items: \[cpc/cpc6128 platforms only\] allows items to have transparent pixels (off by default to save CPU), so that they do not erase the GUI behind them.

**About optimization:** the "-text-opt", "-object-opt", "-room-opt" and "-tile-opt" run an internal optimizer that tries to group sentences, object types, rooms, etc. together in banks such that compression size is minimized. If we wanted to solve this problem optimally, we would have to text an exponential number of possible orders. Thus, PAKET implements a greedy optimizer approach. In each compilation you can ask it to perform a number of "greedy passes" (0 by default). After such pass, the compiler will save the best solution it found in some temporary files (for example, you'll see a "PAKETOptimizerState-text.txt" file in the build directory of your game). The next time you compile, the optimizer will load that file and will continue optimizing from there. So, it is possible that each time you compile, your game gets a few bytes smaller. Eventually, if the optimizer cannot optimize further, and if you do not make any changes to the game, this will be noted, and the optimizer will not be run anymore, saving compilation time. Moreover, this optimization is greedy and stochastic and does not guarantee finding the global optimum. So, it is possible that even if the optimizer cannot optimize any further, you change a sentence or two in the game, compile, and then undo the changes, and the new size you get could be better or worse than what you had before the change (even if you undid the change, and hence you have the same exact game again). Again, this is because optimization passes are stochastic. If you ever want to reset the optimization process, just either delete the build directory altogether, or just the optimizer state text files.  
  
**About the sfx player:** the PAKET engine allows you to choose between two different sfx players. The default, "pak", is a very simple player that uses less CPU in exchange of SFX being a little bigger. If your game is tight on CPU, but you have extra RAM, this might be the best player. The "ayfx" player uses more CPU, but the SFX use less space (even if the player is a big bigger). If you are tight on space, and you have several SFX in your game, this might be the better option.  
  
Moreover, it is not necessary to define the whole game in a single .pak file. It can be divided into several .pak files that will be included into the main file, for example, something like this:

    
          include("globals.pak")
          include("items.pak")
          include("objects.pak")
          include("room1/objects.pak")
          include("room2/objects.pak")
          include("rooms.pak")
          include("globalrules.pak")
          include("dialogues.pak")
        

### Multi-language Games

If you want to develop a multi-language game (e.g., a game released in English, Spanish, etc.), you should first create your game for a single main language. After compiling the game, the compiler will generate a localization.template file. Fill this template for as many languages as you want (and replace the .template, but the corresponding language identifiers in the file name). Place these localization files in the same folder as your main .pak file, and you should already be able to compile specifying a different language.  

### Requirements

For the compiler to work, you will need a working Java runtime.

Back [home](https://github.com/santiontanon/paket/wiki).
