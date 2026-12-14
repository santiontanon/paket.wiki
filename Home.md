# PAKET (Point And Klick Engine Tool) Compiler v1.3.1

PAKET is a tool designed to create point and click adventure games for 8 bit platforms. PAKET was developed by Santiago Ontañón in 2019, in collaboration with Jordi Sureda, in order to create a series of point and click games for 8 bit platforms. It currently supports generating games for Amstrad CPC 464 and for MSX computers. Any questions about the engine can be addressed to us via email or social media (we should be easy to find).  
  
PAKET consists of a game definition language, with which all the objects, rooms and scripts of the game are defined, and a compiler that generates the game binary given the game definition.  

*   Game definition language (.pak)]
*   PAKET Compiler

The main features of PAKET are:

*   Cross-platform compiler (Java-based) to generate games given .pak definitions.
*   The same .pak game definition can be compiled to different platforms (CPC464 and MSX), given appropriate graphic files.
*   Localization files can be added to add different languages to the game (e.g., Spanish, English, etc.).
*   The resulting games are played in the style of classic Lucasarts games, with 4 main verbs (examine, pick-up, use and talk), auxiliary verbs that are available contextually (exit), and an inventory system.
*   The game is controlled using a cursor-key controlled pointer plys space, plus a few short-cuts:
    *   Arrow keys: move the cursor.
    *   Space: click.
    *   Shift: slow the speed of the cursor, for better pixel hunting, if needed.
    *   TAB: cycles throught he verbs.
    *   I/J: automatically cycles the pointer through the iterms in the inventory.
    *   M: mute/unmute music (in Amstrad CPC).
    *   F1: mute/unmute music (in MSX).
*   The engine support savegames to cassette tape and disk in Amstrad CPC, and using a password system in MSX.

The PAKET engine is very limited, but this was enough for us to develop all threee episodes of The Key. For example, it does not support things like controlling multiple characters, or many other advanced features you would expect in classic point-and-click adventure games like Maniac Mansion.
  
Example screenshots of a game developed with PAKET are below (running on an Amstrad CPC 464, graphics by Jordi Sureda):

<img width="420" height="300" alt="ss1-cpc" src="https://github.com/user-attachments/assets/3dab9522-1e0c-42ea-ab50-b3ad0d35e68d" />
<img width="420" height="300" alt="ss2-cpc" src="https://github.com/user-attachments/assets/f3654579-3200-4701-be21-2b41fcfda3fa" />


* * *

# Outline

*   [Overview](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Overview)
*   [Supported Platforms](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Platforms)
*   [Game Definition Language (.pak)](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak))
    *   [Comments](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#comments)
    *   [Global Text Definitions](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#text)
    *   [Screen Dimensions Definitions](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#screen)
    *   [Other Global Definitions](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#global)
    *   [Localization Files](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#localization)
    *   [Item Definition](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#items)
    *   [Object Type Definition](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#objects)
    *   [Room Definition](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#rooms)
    *   [Scripts](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#scripts)
    *   [Dialogue Definitions](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#dialogue)
    *   [Cutscene Definitions](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#cutscenes)
    *   [Saving and Loading Games](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#savegames)
    *   [Sound Effects](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#sound)
    *   [Music](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Game-Definition-Language-(.pak)#music)
*   [PAKET Compiler](https://github.com/santiontanon/paket/wiki/Documentation-%E2%80%90-Compiler)

* * *

# Tutorials

* [Tutorial 1: Hello World](https://github.com/santiontanon/paket/wiki/Tutorial-1)
* [Tutorial 2: Objects](https://github.com/santiontanon/paket/wiki/Tutorial-2)
* [Tutorial 3: Player](https://github.com/santiontanon/paket/wiki/Tutorial-3)
* [Tutorial 4: Multiple Rooms](https://github.com/santiontanon/paket/wiki/Tutorial-4)
* [Tutorial 5: Bells and Whistles](https://github.com/santiontanon/paket/wiki/Tutorial-5)
* [Tutorial 6: PAKET Compiler Inner Workings](https://github.com/santiontanon/paket/wiki/Tutorial-6-%E2%80%90-PAKET-Compiler-Inner-Workings)

* * *

# Example Full Games

See the "examples" folder for the full source code and media files for:
* [Escape the ROM](https://github.com/santiontanon/paket/tree/main/examples/escapetherom)
* [The Key: Ep 1](https://github.com/santiontanon/paket/tree/main/examples/thekey-ep1)
* [The Key: Ep 2](https://github.com/santiontanon/paket/tree/main/examples/thekey-ep2)
* [The Key: Ep 3](https://github.com/santiontanon/paket/tree/main/examples/thekey-ep3)

Note: while "Escape the ROM" purely uses PAKET functionality, the three episodes of The Key make heavy use of custom assembler routines to implement special game mechanics in some of the game puzzles, or in-game cinematics (such as the intro scene where the main character drives the car to the mansion). So, these are also a good source of examples on how to customize the engine with additional features not directly supported.



