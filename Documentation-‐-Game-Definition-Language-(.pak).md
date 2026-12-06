# Game Definition Language (.pak)

Games are defined as a .pak file (which can be split in multiple files via the use of standard "include" directives as in many other languages), like this:

    
    include("my-additional-file.pak")



This .pak file defines first a set of global constants and configuration options (such as the language of the game, etc.), and then needs to define the different items, objects, rooms and dialogues in the game.  

### <a name="comments"></a>Comments

Comments are indicated with the # character, like this:

    
    # This is a comment line


### <a name="text"></a>Global Text Definitions

The main .pak game definition should start by defining the game language, font, and the name of verbs and default error messages.  
When specifying a game as a .pak file, all the texts of the game should be written in the same language (e.g., in English). The language in which these texts are written should be specified with the "language" command. Additional languages are added via localization files (described below). Notice that the name you use to determine your language (e.g. "es") is arbitrary, and as long as you use a different name for each different language, it should all be fine.  
You can specify the font that you want to use with the "font" command, which takes two parameters: an image defining the font, and a set of strings specifying which characters appear in each of the rows of the font image. The system assumes that fonts are 8 pixels in height, but width of each character is arbitrary (with some size constraints, which the compiler will complain about it exceeded). The font image defines the characters in black and white, and blank vertical empty columns indicate character separations (the empty column will be considered part of the previous character). Red color can also be used to separate characters for convenience.  
Finally, the commands "built-in-texts" and "action-names" define the basic error messages and the action names in the game.  

    
    # ------- Global Definitions: -------
    language("es")
    font("font-custom.png", 
         "abcdefghijklmnñopqrstuvwxyz'",
         "ABCDEFGHIJKLMNÑOPQRSTUVWXYZ",
         "0123456789.,:;Çç?!-áéíóúàèìòâêïôü^")
    built-in-texts("No puedo coger eso!",
                   "No sé como usar eso!",
                   "No sé qué decirle!",
                   "Ya lo tengo!",
                   "No llego desde aquí!")
    action-names("Examinar ", "Coger ", "Usar ", "Hablar con ", "Salir por ", " con ")
      

### <a name="screen"></a>Screen Dimension Definitions

We need to define how the screen of our game is going to be divided. The screen of games authored with the PAKET compiler is divided into 3 main areas: text, game and gui (as shown in the figure below)

<img width="640" alt="screen" src="https://github.com/user-attachments/assets/87f31367-4c7a-4fa1-b131-7547be699c70" />

This is achieved with the following commands:

    
    text-area(1, 0, 14, 5)
    game-area(2, 5, 12, 11)
    gui(1, 18, "gui.png")
          

Let us describe them one by one:

*   text-area(x, y, w, h): this defines the dimensions of the text area at the top of the screen (x, y of the top corner, and then width and height). The units are in "tiles" (a "tile" is 8x8 pixels in Asmtrad CPC, and 8x8 pixels in MSX, and 18x8 pixels in the MSX-wt platforms, see the [platforms](#platforms) section for more detail). So, the whole screen is either 16 or 32 tiles in width.
*   game-area(x, y, w, h): this defines the dimensions of the game area. Notice that the width and height you specify here also determines the maximum dimensions of the rooms you create in the game. The game area must be below the text area.
*   gui(x, y, image-filename): this defines the position of the gui. You have to specify the x, y coordinates (in tiles), and then the dimensions are determined by the image you specify.

Again, notice that each tile is 8 pixels wide in Amstrad and MSS, but 16 pixels wide in MSX-wt (to compensate for the 2x1 pixel aspect ratio in Amstrad, and make tiles the same size to help with cross-platform development). The maximum width of text/game/gui determine the screen width. The advantage of having a screen width lower than 16, is that in some platforms, e.g. in Amstrad, making the screen narrower frees up video memory that can be used for other things. Also, notice that the coordinates and dimensions you specify above must satisfy certain constraints:

*   Text area must be on top of game area, which must be on top of the gui area.
*   The gui area first Y coordinate must be >= 16 in MSX.
*   The gui image must be 32 pixels tall, and its width must be a multiple of 8 pixels in CPC/MSX, and a multiple of 16 pixels in MSX-wt.
*   In CPC the text area must start at y coordinate 0, and have height 5.
*   In CPC the game area must start at least y coordinate 6 (this is to leave one blank row used for switching from mode 1 to mode 0).
*   In CPC, the text area must use all horizontal space available (i.e., if the gui or game area are N tiles wide, the text area must be also at least N tiles wide).

### <a name="global"></a>Other Global Definitions

The next thing that should be defined are the basic graphics of the game (the loading screen, the pointers, gui, etc.). These are defined with the following commands:

    
    loading-screen("loading-screen.png")
    frame-around-subrooms(false)
    pointers("pointers.png")
    inventory(10, 2)
    use-item-with-item-symmetric(true)
    pathfinding(on-collision)
    double-click-on-exit(true)
    load-save-game-script("my-loading-saving-script" "load or save")
    wyz-instruments-file("instruments.asm")
          

The loading-screen command is optional. If it is not provided, the game will simply not have a loading screen. This feature is currently only supported when compiling for Amstrad CPC. It will be ignored when compiling for MSX. In Amstrad CPC, the engine assumes the loading screens are in Mode 0, but you can specify if the images are in Mode 1 by adding an additional optional parameter to the call specifying the mode, like this: loading-screen("loading-screen.png", cpc-mode1). You can pass "cpc-mode0" or "cpc-mode1" to this additional optional parameter. Additionally, by default, loading screens are displayed for 5 seconds before the loading process continues. But you can change this behavior by specifying an additional integer parameter, which sets the number of seconds the image will be displayed. If you specify 0 seconds, the image will remain on the screen until "space" is pressed. Also, notice that specifying more than 218 seconds might result in random display times. An example of the command with wait time included is: loading-screen("loading-screen.png", 10, cpc-mode1), for displaying the image for 10 seconds.

You can specify more than one loading screen, and they will be loaded in sequence.  
  
The frame-around-subrooms(true/false) command defines whether the engine will draw a frame around subrooms to separate them from the rest of the room or not.  
  
Notice that the way in which pointers are defined depends on the platform (CPC/MSX) we are compiling for. In MSX, pointers are defined by 16x6 sprites, and each pointer can use up to two sprites (so, we can use two colors+transparent). In CPC, pointers are 7 pixels wide (but should be drawn in a 8 by 8 pixel grid) and can have arbitrary height.)  
  
Although the coordinates where the inventory is displayed are still hardcoded in the engine, you can configure the number of items you want to display per row, and how many inventory rows you want to have in your game (maximum of 2 for now) with the "inventory" command, where the first parameter is items per row, and second is number of rows. Notice that the game engine will NOT check if the player picks up more items than you have specified (e.g., if you have "inventory(10, 2)", the game will allocate memory for up to 20 items). It is up to the game designer to ensure that the game does not allow you to pick up more items than memory allocated to them. Otherwise, the game might crash.  
One of the triggers used to create rules is "use-item-with-item". By default, "use-item-with-item(1,2)" is different from use-item-with-item(2,1)". But in some games, it does not matter if you use "the stick with the lighter" or "the lighter with the stick". So, if you want to make this trigger symmetric, just state "use-item-with-item-symmetric(true)".  
  
**Pathfinding:** Pathfinding will make your game more comfortable to play (as the player will navigate around obstacles), but it uses 500-600 extra bytes of space. So, this has to be taken into account if you are tight on space. Also, in some games, you might not want this feature on, as maybe navigation is part of the gameplay. Hence, we leave it up to the game designer to choose what is best for each game. By default it is set to "false". Specifically, the syntax of the pathfinding command is as follows "pathfinding(OPTION1, ..., OPTIONn)", where the options can be:  

*   off: deactivates pathfinding (default).
*   on-click: activates pathfinding, and calls it each time the player clicks something, and the player needs to move.
*   on-collision: activates pathfinding, but calls it only when the player collides with an object before reaching the goal.
*   stop-early: stops 1 tile early in the X axis when moving in the game. This is useful in some games to prevent the player from blocking the object you want to interact with after going to the object for examining it.
*   do-not-stop-early: the player will just go to the destination without stopping early (default).
*   max-path-length:NUMBER: sets the maximum length of paths. By default, this is 32. But if your rooms might result in very windy paths, you might want to set this to a higher number. The buffer necessary for the path uses 2 \* NUMBER bytes. So, do not make this too large. You will know that 32 is too low for your game if you notice that no path is found when there should be one.

The "double-click-on-exit(true)" command, activates a feature of the engine, where if the player double clicks on an exit (and there is a path to it), the game will directly execute the effect of the rule associated with that exit (to directly teleport to the other room, without waiting for the player to arrive at the exit). By default this is off, but it helps reducing the tediousness of navigating through rooms in point-and-click games. Also, note that this feature can only be turned on if path finding is turned on.  
  
The "load-save-game-script("my-loading-saving-script", "load or save")" command is optional and defines which script will be called when the player clicks on the "load/save game" icon in the gui. If this is not specified, loading/saving game will not be supported by the game, and nothing will happen if you click there (you can just leave that space empty when designing the GUI). This command has an optional second argument, that if specified makes the text you write there, in this case "load or save", appears as the preview text when the pointer hovers over the disk icon.

Finally, if you are using WYZTracker for the music, you can use the wyz-instruments-file command to specify the name of the instruments file (see more details on this below in the WYZTracker section).
  
**Palette for importing graphics:** When the compiler processes graphic files, it will try to convert RGB colors to the specific target platform color palette. The PAKET compiler uses a predefined color palette for CPC and MSX for this purpose, but it can be overwritten if necessary as follows (for example):

    
    palette-rgb-tolerance(32)
    cpc-rgb-palette:
      0,0,0
      0,18,144
      0,39,251
      155,23,0
      154,32,145
      149,47,251
      255,48,22
      255,52,146
      255,63,252
      0,143,21
      0,144,146
      0,148,252
      148,145,25
      146,146,146
      142,150,252
      255,150,33
      255,151,148
      255,154,253
      0,249,44
      0,250,150
      0,252,254
      128,250,46
      126,251,150
      120,253,254
      255,253,51
      255,253,152
      255,255,255
          

The example above uses a CPC color palette. For MSX, the command would be "msx-screen2-palette". The "palette-tolerance" command defines how much can colors differ in RGB space for a match to occur. The detaulf value for palette-tolerance is 64. The lower the value, the stricter the compiler will be. If you use "palette-rgb-tolerance(0)", any color used that is even just 1 unit away from the predefined color (e.g., if you used color 120,254,254 but you defined 120,253,254), will cause the compiler to reject the color and crash. 64 is the recommended value, but you might want to use a lower value for debugging purposes if you want to sanity check the palette of your images.

Use "palette-rgb-tolerance" before "cpc-rgb-palette/msx-screen2-rgb-palette", as the latter ones trigger a regeneration of the palette, and if the tolerance is specified afterwards, it will have no effect. Also, notice that these palette commands should specified as early as possible, since any image processing done as a result of a command called before this, will not be affected by the palette change.  
  
**Player scaling (CPC-only feature):** In some games, you might want rooms to have "depth", and hence objects that are far away are scaled down. The PAKET engine supports some limited software scaling of the player sprite to account for this. Specifically, you can set thresholds where the player will be drawn at 75%, 87.5%, 100%, and 112.5% of its original scale (this will only affect its visual appearance, for pointer clicking purposes, the sprite will still act as if it's regular size). The thresholds are based on the "depth" property of the player, which is typically pegged to the bottom "y" coordinate of the sprite. To activate this, add this to your game definition: 
 
  `player-scaling-thresholds(61, 66, 81)`

Where, here "61", "66" and "81" are the thresholds, which you should specify for your game. In the example above, if the player bottom y coordinate goes below "61", it will be drawn at 75% scale, from 61-65 it will be at 87.5% scale, 66 up to 80, it'll be 100% and 81 or larger, it will be drawn at 112.5% scale. If you don't want some of these scales to affect your game (i.e., if you just want 87.5% and 100% and nothing else), you can play with these thresholds so that only those conditions that you want are ever satisfied in your game (e.g., you can make the 112.5% threshold to be 127, which is likely to be outside of the room area). Again, notice that this is not supported in MSX1 platforms, since the player is rendered as sprites, which have a maximum 16x16 size in MSX, and hence, scaling might be tricky if the player would result in a larger graphic thatn 16x16 when scaled up.  
  
**Other definitions:** Some platforms support palette changes. You can use the "set-palette" script to change palettes directly. But if you want to define named palettes, for convenience, you can define them like this:  
`   define-palette("slide1_dark", 0, 1, 1, 0, 0, 13, 4, 3, 16, 25, 6, 5, 4, 1, 17)   `This will define a palette called "slide1\_dark", that you can later use. In platforms that support palettes, each room in the game will also automatically define a palette for itself, called "room\_\[ROOM\_NAME\]". So, you can use those names as well in your set-palette scripts.  
  
Also, notice that each palette definition, generates an assembler label called "palette\_\[PALETTE\_NAME\]". If you define custom assembler scripts, and want to refer to these palettes, you can use these labels.  
  
Even if each room can have its own palette. Notice that items and gui also use colors. If you change the palette at each room, the items in the hud might also change, causing weird graphic glitches. The PAKET compiler tries to define a "base palette" (with all the colors shared by items/gui). However, when there is a mismatch between this palette and the palettes defined by the rooms, items might still display the wrong colors. To have more control over this, you can use the "base-palette" command to overwrite the base palette that PAKET computes. For example, like this:  

`   base-palette(0, 1, 3, 6, 13, 16, 26, 2, 11, 4, 12, 15)   `

The base palette will now start with those colors (the PAKET compiler might still try to add additional colors if any item/gui element has colors not in the base palette. But you can rely on the first colors having that order). Also notice that if you use a "base-palette" command, make sure to specify it very early in your .pak game definition files (before any item/gui is defined), so that it has the expected effect.  
  
  
If you need to define custom assembler code to be used in your game, you can include it using the "additional-assembler-file" command, like:  

`   additional-assembler-file("my-additional-functions.asm")   `

You can now call any functions from that file using the "call-assembler(...)" script (see below).  
  
If you want to include a binary file in that assembler file ("incbin"), the problem is that it might be tricky to find the correct path (as PAKET will move your assembler files to a separate folder before compiling). So, you can just include those binaries with the following command:

`   additional-assembler-incbin("my_binary_label", "my_binary.bin")   `

PAKET has been designed to include all the functions that were necessary for our first games (and those were fairly complex games). But it is perfectly possible that you need additional functionality, not currently in the engine. So, feel free to use this to add such functionality if possible. Otherwise, if even this is not enough, PAKET is open source, so, you should be able to just get the source of the engine and customize it.  
  
All the game state variables are accessible from your custom assembler code, as the engine creates assembler labels of the form "game\_state\_variable\_\[state-variable-name\]" (where all space and "-" characters in the variable name are replaced by "\_").  
  

### <a name="localization"></a>Localization Files

When compiling a game for the same language as the .pak file defines, a file called "localization.template" will be generated. This file will contain one entry per each line of text in the game, together with an empty string. To define a localization file for a separate language, say for English, which we will denote with the code "en", we just need to fill in those empty strings with the translations of the text to English, and then copy it as a "localization.en" file in the same folder as the main .pak file is located. The compiler will automatically find it there if instructed to compile the game to be played in English.


### <a name="items"></a>Item Definition

Items correspond to game objects that can be had as part of the inventory in the game. Thus, they are defined by just their graphic, name and description. The way in which items interact with other items/objects in the game is defined later in the game scripts. Items are specified with the "item" command which has 3 parameters: ID, name and description. Additionally, you associate an graphic with the item with the "image" command. For example, an item can be defined as follows:

    
    item(item-cojin, "cojín", "Un cojín de plumas extrañamente pesado."):
      image("pillow.png")
          

Moreover, if you want to group your game graphics all in a single image, and you don't want to have a separate image for every item, you can also specify the top-left and bottom-right coordinates of the rectangle that contains the item graphic within the provided image, like this:

    
    item(7, "cojín", "Un cojín de plumas extrañamente pesado."):
      image("items.png", 48, 0, 56, 12)
          

You can also define a different default message for when failing to use a certain item, like this:

    
    item(3, "llave pequeña", "Una llave más pequeña de lo normal."):
      image("items.png", 16, 0, 24, 12)
      default-use-message("No encaja aquí.")
          

Finally, the ID of an item should either be a number or a symbol. These IDs will later be used to refer to the items in the game scripts. Therefore, **You must define items before defining any rules that use them.**  
  
The size of the item graphics is fixed in the current version of PAKET (this might be extended in the future if needed), and CPC item graphics should be 8x12 pixels, and MSX item graphics should be 16x16 pixels.


### <a name="objects"></a>Object Type Definition

Rooms in PAKET are defined by two types of elements: background and objects. Anything that can be interacted with (e.g., that can be examined by the player) should be defined as an object. Examples include: doors, items to be picked up, or the player character. Notice the difference between "objects" and "items". Objects are elements that appear inside of game rooms, where as items are elements in the player inventory. So, if there is a key in the floor to be picked up, the way the key is represented when it is not picked up yet, is an "object", and once the player picks it up, there will be a script that removes the object from the room, and adds the corresponding "item" to the inventory. Object types are defined in the .pak files, and then instantiated in the different rooms as explained below.  
  
An object type is defined by an alphanumeric ID (e.g. "key1"), a name (e.g. "small key"), a description (e.g. "a small key made of silver."), and a collection of "states" (e.g., a door can be "open" or "closed"). Each state requires a graphic, and potentially a collision mask, and some other modifiers. For example, the following shows the definition of an object with two states:

    
    object("drawer", "cajón", "Está cerrado con llave."):
        state("closed", "front"):
            image("object-drawer-closed.png")
    
        state("open", "front"):
            image("object-drawer-open.png")
          

Of course, the image command can also include top-left/bottom-right coordinates of the portion of the image to use if desired, as with items. Notice that the "state" command has two parameters: state and direction. The current version of PAKET supports the following states:  

*   idle
*   open
*   closed
*   exit
*   number
*   hidden
*   walking-1
*   walking-2
*   walking-3
*   walking-4

Where the four "walking-?" states correspond to four potential frames of animation while walking (this was designed for characters that move around). When you define the walking animations for your player object, rather than define them as animation, set still frames to each of the 4 different walking-1 / walking-2 / ... states (this is so that the engine can coordinate the frames with the walk speed). The walk animation can have 1, 2 or 4 frames in duration.  
  
Moreover, in addition to the state, PAKET supports the following directions:

*   up
*   right
*   down
*   left
*   0
*   1
*   2
*   ...
*   9

The first four directions are used to identify the direction an object is facing, and the numeric "directions" are only used for objects with state "number", which is a special state used by objects representing digits (this is useful to define puzzles).  
  
The "hidden" state is a special state, and indicates that the object should not be drawn (but can still be selected). So, you can specify any image/animation you want in those states, since it will not be used.  
  
PAKET currently only supports these states/directions, as these were the only ones needed for the first game developed using it. However, obviously, these are quite limiting, and will be expanded in future versions (or probably removed, and replaced by user-defined ones).  
  
Moreover, in addition to the image, there are two other things that can be defined on a state. The first is the type of "selection" this object will have. By default this is set to "pixel" (pixel-level selection). In the CPC version, object selection with the game pointer is pixel perfect with one any additional mask. But in the MSX version, this requires additional data in the object state structure. When this is set to "box", selection is done at a simple bounding-box level. If this is set to "pixel", selection is done in a pixel-perfect fashion (at the expense of more space in the game binary in MSX, of course). When set to "none", an object is not selectable with the pointer. Selection masks are computed directly using the transparency of the state image. Also, "pixel" selection is not supported for the player object in MSX, so, "pixel" will be automatically turned into "box".  
  
The second additional thing that can be specified for a state is the collision mask. If you want the main character to collide with objects and not be able to walk through them, you should specify a collision mask. Collisions are calculated at a 2x4 pixel block in CPC and 4x4 pixel blocks on MSX. The collision mask thus, has just a list of parameters: a series of strings, each representing a row of the collision mask, and where 0 means no collision, and 1 means collision. The following is an example of an object (a couch) with only one state with selection and collision masks.

    
    object("couch", "butaca", "Hay un cojín."):
        state("idle", "front"):
            image("object-couch.png")
            selection(box)
            collisionmask("0000", "0000", "0000", "1111")
          

The engine also supports having animations as the graphic in one state. Be careful with how large you define these animations, as large animations will slowdown the game significantly. To define an animation, instead of the "image" keyword, use the "animation" keyword as follows:

    
    object("candle-corridor", "Vela", "Una vela de cera."):
        state("closed", "front"):
            image("object-candle-corridor-off.png")
            selection(box)
        state("open", "front"):
            animation(10,  0,1,0,2,0,1):
               image("object-candle-corridor-on-1-3-5.png")
               image("object-candle-corridor-on-2-6.png")
               image("object-candle-corridor-on-4.png")
            selection(box)
          

The first parameter of the animation command is the speed of the animation (the number of frames each frame will be displayed). Use "1" for the fastest possible, and larger values for slower animations. The rest of the numbers in the command is the animation sequence. In this case: 0,1,0,2,0,1 means that the animation will have 6 steps, in the first step, frame 0 will be displayed, then frame 1, then frame 0 again, etc. After that, a list of "image" commands (as above) for each of the animation frames defined in the sequence is expected. Since there were three frames used in this sequence (0, 1, 2), it expects three "image" commands.  
  
Notice that an animation with a single frame is equivalent to a single image command.  
  
Player walking animations are defined in a special way however. You cannot specify them with the "animation" command above, as the engine needs to synchronize them with the walk speed. The way walk animations are defined is by specifying individual frames in the "walking-1", "walking-2", "walking-3" and "walking-4" states. Walk animations can only have 1, 2 or 4 frames in duration, if you specify an animation of length duration 3, the engine will complain. For example, a player object, with all the walk animations defined would look like this:

    
    object("player", "me", "Look at me!"):
        state("idle", "down"):
            image("player-8x16.png", 0, 0, 8, 16)
        state("idle", "up"):
            image("player-8x16.png", 0, 16, 8, 32)
        state("idle", "left"):
            image("player-8x16.png", 0, 32, 8, 48)
        state("idle", "right"):
            image("player-8x16.png", 0, 48, 8, 64)
        state("walking-1", "down"):
            image("player-8x16.png", 8, 0, 16, 16)
        state("walking-2", "down"):
            image("player-8x16.png", 16, 0, 24, 16)
        state("walking-1", "up"):
            image("player-8x16.png", 8, 16, 16, 32)
        state("walking-2", "up"):
            image("player-8x16.png", 16, 16, 24, 32)
        state("walking-1", "left"):
            image("player-8x16.png", 0, 32, 8, 48)
        state("walking-2", "left"):
            image("player-8x16.png", 8, 32, 16, 48)
        state("walking-3", "left"):
            image("player-8x16.png", 16, 32, 24, 48)
        state("walking-4", "left"):
            image("player-8x16.png", 24, 32, 32, 48)
        state("walking-1", "right"):
            image("player-8x16.png", 0, 48, 8, 64)
        state("walking-2", "right"):
            image("player-8x16.png", 8, 48, 16, 64)
        state("walking-3", "right"):
            image("player-8x16.png", 16, 48, 24, 64)
        state("walking-4", "right"):
            image("player-8x16.png", 24, 48, 32, 64)
    

Where you can see that each frame was defined separately. Animation frames are synchronized with the movement of the player to produce the animation. Moreover, in versions 1.0.6 or later of the engine, you can specify the speed of these animations, with the "player-walk-animation-speeds" command, like this:

    player-walk-animation-speeds(4, 2, 4, 2)  # up, right, down, left

This command expects 4 parameters, corresponding to the walk speeds for directions up, right, down and left (in this order). The values can be 1, 2, 4 or 8, and corresponds to the number of pixels that the player needs to move to change to the next frame. The value of 1 will play the animation very fast, and the value of 8 will be very slow (only changing one frame every 8 pixels).

Finally, if you want any frame to be an empty image, you could just author a fully transparent image, or for convenience, you san just say "empty-image(width, height)", which is equivalent.  
  
You can also associate rules to objects types. For example, something like this:

    
    object("candle-corridor", "vela", "Está apagada."):
        state("closed", "front"):
            image("rooms/object-candle-corridor-off.png")
            selection(box)
        state("open", "front"):
            animation(10,  0,1,0,2,0,1):
               image("rooms/object-candle-corridor-on-1-3-5.png")
               image("rooms/object-candle-corridor-on-2-6.png")
               image("rooms/object-candle-corridor-on-4.png")
            selection(box)
        repeating-rule use-item-with-object(1,$this) && variable-eq(candle{$this}-state, 1):
            gain-item(2)
            lose-item(1)
            message("He prendido la rama con la vela.")
        on-room-load-rule variable-eq(candle{$this}-state, 1):
            change-object-state($this, "open")
            change-object-description($this, "Una vela encendida.")        
          

Notice the "repeating-rule" and "on-room-load-rule" examples above. You can add four types of rules: "rule", "repeating-rule", "on-room-load-rule", "on-room-start-rule" ("persistent-rule" is not supported in objects). The effect of these is as follows: all rules of type "rule" and "repeating-rule" defined here will cause adding a corresponding rule to any room when an object of this type exists. The "$this" and "{$this}" tokens will be replaced by the object ID. Use "$this" when using the ID as a number, and "{$this}" when using it inside of a string. "on-room-load-rule" / "on-room-start-rule" are similar: for each room where an object of this type appears, a corresponding rule will be added to the room. Basically, defining rules here in object-types is just a way to prevent defining a new rule for each object of this type manually in each room. But if you prefer to manually define rules in each room, instead of here, the effect is the same (it's just that defining them in each room is more error prone, specially if an object type appears many times). See below, for an explanation of how to define rules, the difference between rule and repeating-rule, etc.  
  
For "repeating-rule" or "rule" that are defined in an object-type, if you define a rule in a room with the same exact trigger sequence, the one you defined, overrides the one in the object-type. So, you can consider them as a default.  
  
Finally, the player object has one additional command that can be used to control it's behavior. By default, when the player stops walking, it will switch to the "idle" state in the same direction it was walking. But you can change this by adding the following command:  
`   player-stop-state("idle", "left")   `This specifies a state and direction, and when the player stops, it will switch to that state.  


### <a name="rooms"></a>Room Definition

Rooms are the basic structure that define games in PAKET. Each room requires defining the following:

*   A set of basic properties: room ID, the coordinates in which it will be rendered in screen in case the room is smaller than the gameplay area, etc.*   The room layout (background and objects), which is defined using a .tmx file (that can be created with the TILED map editor).
*   The game scripts: a collection of rules that specify what happens when the player interacts with the different objects in the room.

Concerning the basic properties, these are defined using the command "room", that has 4 mandatory parameters: the room ID (a string), the path to the .tmx file defining the room background and objects, the x, y coordinate of the top-left corner of the room when rendered in the gameplay area (in "tiles"). You can also pass additional arguments, each of them a "flag" to indicate if this room has any particular special property. Supported flags are:

*   subroom: A room should be a subroom when it is, for example, a zoom-in of some part of another room. An example of this is when a room has a desk, and upon examining the desk, a zoomed-in version of the desk is rendered, so that you can interact with it. Subrooms are drawn on top of the corresponding main room, with a gray frame around them, and are usually smaller in size than the main room.
*   lock-player-zoom-75: in case player zoom is enabled, this locks the player zoom to 75% in this room.
*   lock-player-zoom-87: in case player zoom is enabled, this locks the player zoom to 87.5% in this room.
*   lock-player-zoom-100: in case player zoom is enabled, this locks the player zoom to 100% in this room.
*   lock-player-zoom-112: in case player zoom is enabled, this locks the player zoom to 112.5% in this room.

An example of the room command is shown here:  

    
    room("start-room", "room1/room1.tmx", 0, 0, subroom):
          

The .tmx file defining the room can be edited directly with the TILED map editor, with the following considerations:

*   The background of the room should be made out of 8x8 tiles in CPC and 16x8 tiles in MSX.
*   Format: in "Map Properties", make sure the "Tile Layer Format" is set to "CSV".
*   Tiles for a given room should be in a single graphic file. It does not matter if the room uses all the tiles in the graphic file, or if graphic files for different rooms have repeated tiles or not. The compiler will automatically only use the tiles being used, and will look for replicated tiles.
*   In order to save space, the compiler will look to see if a tile is identical to another one but just mirrored horizontally. When this is found, only one copy is stored in the game, and the other will be generated on the fly. Try to exploit this to save space in your game.
*   The map should have just the following layers:
    *   a tile layer for the background, called "background".
    *   an object layer for the objects.
    *   Optionally, a tile layer for the collision masks, called "collision" (see below).
*   Objects should be of the correct size (if size does not match the object type definition, the compiler will complain). The name of each object corresponds to its object type. Additionally, each object should define a "depth" property, that will be used by the game engine to reorder them at game play before drawing them. Roughly, "depth" should be equal to the bottom "y" coordinate, but this can change depending on the shape of the object, or the effect that the user wants to achieve. Additionally, a "direction" and "state" properties should be specified to indicate the state/direction of the objects at room start ("state" can be omitted, and the default is "idle").
*   All objects should have an even "x" coordinate (i.e., 0, 2, 4, 6, 8, etc.), as the engine assumes the "x" coordinate changes in increments of 2, for efficiency reasons.
*   Special care should also be placed to the object IDs that TILED automatically assigns to objects. If you want to use these IDs, you might have to edit them manually outside of TILED, as TILED does not allow editing them once they are set. Alternatively, you can just define a custom property in your objects called "ID", and the PAKET engine will use this property instead of the TILED ID. These IDs should be between 1 and 63. If an object appears in more than one room (e.g., a door that connects two rooms), and you want to keep the state of the door in both rooms synchronized, it is useful to assign the same object ID to both doors (in that way, you can have a single rule in "onRoomLoadRules" that controls the state of that object, but this is not necessary, you can always synchronize objet states using variables). However, that is all up to you, and you can definitively have IDs take any values you want (as long as they are between 1 and 62 for non-player object, and 63 for the player). You can always maintain object state with per-room on-room-load-rules if you want.
*   Finally, in all rooms where the player can walk around, you should include the player object. Only those rooms where the player is not rendered (e.g., when the game shows a zoomed-in version of an object to directly interact with) should not have a player. You can place the player in an arbitrary position, as this will be ignored. The only room where the position of the player matters is the starting room, where the player position indicates the position the player will be at game start.

Be default, the whole room is walkable, except for collisions with objects. If you want to create a collision mask for your room (to prevent players walking through walls, etc.), add a second tile layer called "collision". Make sure the tileset you use for this layer has the string "collision" in its name, so that the engine can identify it (and make sure the tileset you use for the background layer does NOT have the string "collision" in its name). Tiles in this layer should just be black and white. White representing collision, and black representing no-collision. The engine expects the image .png file containing these collision tiles to be a single row of tiles. Also, remember that collision is handled at 2x4 or 4x4 blocks (CPC or MSX). So, do not draw very fine-grained, pixel-level collision masks, as they will be ignored.  
  
The last thing that has to be defined are the scripts (which will be defined in more detail below). But briefly, scripts are defined as a set of rules. Each rule has a "trigger", and then a set of scripts that will be executed if the trigger is satisfied. Rules are defined right after the "room" command, as in the following example:

    
    room("start-room", "room1/room1.tmx", 0, 0):
        rule use-object(47):
            message("No creo que sirva de nada, pero lo intento...")
    
        persistent-rule pickup-object(48):   # Paper
            gain-item(item-paper)
        persistent-rule-effect:
            remove-object(48)
    
        repeating-rule use-object(2) &&
                  variable-eq(drawer-state, 0):
            message("Está cerrado con llave.")
          

There are five types of rules you can add in a room: "rule", "repeating-rule", "persistent-rule", "on-room-load-rule" and "on-room-start-rule":

*   "rule": will be only executed once.
*   "repeating-rule": will be executed every time the trigger is satisfied.
*   "persistent-rule": are like "rule", but can have effects that are permanent, regardless of whether we go to another room and come back. The effects of a persistent rule are divided into two parts, separated by the "persistent-rule-effect:" keyword. Scripts entered before this will be executed once when the rule triggers, and effects after this keyword will be executed when the rule is triggered, but also every time you enter again into this room after the rule has triggered once. Hence, the scripts you put after "persistent-rule-effect:" have a permanent effect in practice. Moreover, notice that this is just syntactic sugar, and you can achieve the same effect with a "rule", by adding a global variable to store whether this rule has been triggered or not, and add a new rule on-room-load-rule. But "persistent-rule" are convenient to simplify things. "persistent-rule"s are particularly useful for rules concerning picking objects up, for example.
*   "on-room-load-rule": this rule will be checked only once each time the room is loaded (before the room is drawn for the first time)
*   "on-room-start-rule": finally, this rule will be checked once when the room has been loaded and already drawn once.

Rules can have a trigger composed of multiple conditions composed with either the "&&" or the "||" operator (but you cannot mix them; remember these are 8bit games, so in order to keep the code simple and efficient, only simple conditions are supported). In case of an "&&", the first condition of the trigger must be a player action (examine-object, use-object, etc.), and the rest of conditions can be any condition supported by the engine. In the case of an "||" all conditions must be a player action.  
  
Moreover, when a room is loaded, the engine goes through the rules of the room, and removes all of those rules that have as an effect a "gain-item" script that the player has already picked-up in the past.  
  
Some rooms might define puzzles where the player needs to click on buttons repeatedly, and it migth be inconvenient to switch to the "use" action every time. You can set the default verb for any room in the following way:  

    
    room("bedel", "rooms/room5-bedel-con-b.tmx", 0, 0):
          default-verb("use")
          

This would set "use" as the default verb for this room. Accepted default verbs are only "examine" or "use" in the current version of the engine.  
  
  
In some platforms (currently in Amstrad CPC), the engine needs to determine the color palette used in each room of the game. Since mode 0 in Amstrad can only display 16 colors at a time, and we are using color 0 to indicate transparency, only 15 colors can be used per room. PAKET tries to automatically determine the palette of each room based on the tiles and objects used in each room. If a room uses more than 15 colors in Amstrad, the compiler will fail. Also, some times an object is used in two rooms, but the colors used by that object are placed in different indexes in the palette of both rooms. If this happens, the compiler will also fail. If this happens, PAKET allows you to manually set the palette of a room, so you can have more control. To do this, you can use the "palette" command in any room, like this:  

    
    room("bedel", "rooms/room5-bedel-con-b.tmx", 0, 0):
        palette(0, 1, 3, 6, 13, 16, 26, 2, 11, 12, 15, 4, 25, 19, 23)
        rule exit-through-object(1):
            go-to-room("pasillo-02", 104, 48)      
          

If you do this, then the palette you specify will be used instead of the palette automatically inferred by PAKET.  
  
One final note is that the game will always start on the very first room that is defined. The other rooms can be in arbitrary order.


### <a name="scripts"></a>Scripts

There are four types of scripts that can be defined in PAKET:

*   Room scripts: are defined as part of the room definitions (AS described above).
*   On room-load scripts: these are scripts that will be executed every time a room is loaded and are specified globally, rather than in a room-by-room basis.
*   Item scripts: these are scripts defining the interactions between inventory items, which are independent of the current room of the player. If there is any item to item, or examine item interaction that is room specific, that should be defined in the corresponding room scripts.
*   Dialogue scripts: these determine the effect of each of the dialogue options while talking to a game NPC.

These are defined after the "room" command, or after the "itemRules", "onRoomLoadRules", "onRoomStartRules" tags respectively. For example, the following snippet shows how to define item to item scripts and scripts that will be executed immediately after a room is loaded:

    
    itemRules:
        rule use-item-with-item(2, 7):
            lose-item(2)
            lose-item(7)
            gain-item(3)
            message("Rajas el cojín y descubres por qué era tan pesado.")
    
        rule  use-item-with-item(3, 4):
            message("A ver, estamos jugando o bebiendo?")
    
    
    onRoomLoadRules:
        rule variable-eq(door-state, 2):
            change-object-description(1, "Está cerrada con llave.")
    
        rule variable-eq(door-state, 3):
            change-object-state(1, "exit")
            change-object-description(1, "No tiene nada de especial.")        
    
    onRoomStartRules:
        rule variable-eq(story-state, 12):
            call-script("cutscene-2")
    
          

Each rule is defined by first using the "rule" keyword (or "repeating-rule" if needed in the room scripts, as explained above), followed by a trigger, then a colon (":"), and then a series of scripts.  
  
In "itemRules" the trigger must be either "use-item-with-item" or "examine-item" followed by any other conditions, in "onRoomLoadRules", the trigger must be a condition that is not an event. As described above, the trigger of rules in rooms must start with an event, and can then have many other conditions (see the previous section for more details). Also notice that "repeating-rule" should not be used with "itemRules", "onRoomLoadRules" or "onRoomStartRules", which are always repeating.  
  
"onRoomLoadRules" are rules that will be checked when a room just finished loading, but before it is drawn to the screen the first time. So, this is a good place to put rules that maintain object states (opening/closing doors depending on global variables, etc.). "onRoomStartRules" are checked **after** the room as been already drawn at least once. So, this is a good place to put rules that might trigger a cutscene when entering a room if certain condition is met.  
  
The following conditions are events:

*   examine-object(object\_ID): when the player examines a room object.
*   pickup-object(object\_ID): when the player picks up a room object.
*   use-object(object\_ID): when the player uses a room object.
*   talk-to-object(object\_ID): when the player talks to a room object.
*   examine-item(item\_ID): when the player examines an item in the inventory
*   use-item-with-object(item\_ID, object\_ID): when the player uses an item on the inventory with a room object.
*   talk-to-item(item\_ID): when the player talks to an item in the inventory.
*   click-outside-room-area(): when the player clicks outside of the current room area.
*   use-item-with-item(item1\_ID, item2\_ID): when the player uses an inventory item on another.
*   exit-through-object(object\_ID): when the player clicks on an object that is currently in the "exit" state (the pointer will automatically change to the "exit" pointer). This is used, for example, for doors that connect rooms.

The following conditions are not events:

*   true(): always true. This is useful for defining scripts that will be executed always when entering a room, such as playing a song, for example.
*   variable-eq(variable\_name, value): when a game state variable equals a certain value. There is no need to define game state variables explicitly, unless you want them to start with a value != 0. The compiler will search for all the variables used in scripts like this one, and automatically create them. These variables are always initialized to 0 at game start unless specified otherwise with the "init-variable" command described below.
*   have-item(item\_ID): if the player has the item in the inventory or not.
*   current-room-is(room\_ID): if the player is currently in room "room\_ID".
*   number-object-equals(object\_ID, value): whether the corresponding object has "value" as its current direction (only for objects in state "number"). This is to check if a number object is currently displaying the specified digit.

The following scripts are supported:

*   message(text): shows the specified text on the text area (in white color).
*   remove-object(object\_ID): removes an object from the current room.
*   gain-item(item\_ID): adds an item to the inventory.
*   lose-item(item\_ID): removes an item from the inventory.
*   change-object-name(object\_ID, text): changes the name of a room object (the text that appears when you hover over it with the pointer). Note that this methods can only change the name to one that is **shorter or equal** to the default name (as it will just overwrite it in memory). You can work around this limitation by adding spaces at the end of the original name if you want. Although this is a hack that should not be abused, as it will use more memory.
*   change-object-description(object\_ID, text): changes the description of a room object. From this point on, if the player examines the object, she will get this new text as a result.
*   go-to-room(room\_ID)/go-to-room(room\_ID, x, y): goes to the specified room. If the target room will feature the player object, the spawn coordinates for the player should be specified.
*   walk-to(x, y): Makes the player walk to the specified coordinates.
*   change-object-state(object\_ID, state\_name): changes the state of a room object to one of the supported states (idle, open, closed, etc.).
*   change-object-direction(object\_ID, direction): sets the direction that a room object is currently displaying.
*   set-variable(variable\_name, value): assigns value to the given game state variable.
*   inc-variable(variable\_name): increments the given game state variable. If you are using a "password" save game mode, any variable affected by this script will require an "init-variable" initialization command specifying the possible range that can be expected.
*   dec-variable(variable\_name): decrements the given game state variable. If you are using a "password" save game mode, any variable affected by this script will require an "init-variable" initialization command specifying the possible range that can be expected.
*   increase-number-object(object\_ID): increases the number that a room object in the "number" state is currently displaying. Increasing from 9, will result in 0.
*   decrease-number-object(object\_ID): decreases the number that a room object in the "number" state is currently displaying. Decreasing from 0 will result in 9.
*   set-number-object(object\_ID, value): sets the number that a room object in the "number" state is currently displaying.
*   start-dialogue(dialogue\_ID): starts the specified dialogue.
*   if: this is an if-then-else statement, that specifies a condition, some scripts that will be only executed if the condition is satisfied, and optionally scripts that will be executed it the condition is not satisfied. The condition might contain either "&&" or "||" connectives, but not both. An example of rule that contains an if statement is shown here:
    
        
          rule use-object(41) &&
             variable-eq(clock-puzzle1, 0):
              change-object-state(3, "open")
              set-variable(clock-puzzle1, 1)
              if variable-eq(clock-puzzle2, 0):
                  message("Se ha oído un clic.")
              else:
                  message("El mecanismo ha abierto un resorte!")
                  gain-item(4)
              endif
                
    
*   wait-for-space(): waits for the user to press space.
*   call-script("script-name"): calls a named script (see below).
*   clear-screen(... platform options ...): clears the screen. In some platforms, you can specify options for different ways of clearing the screen. Currently: in CPC/CPC6128, you can add cpc-mode1 to clear the screen to MODE 1, or cpc-split-mode1-mode0 to clear the screen to the default split screen mode used by the game. No options available in MSX platforms.
*   clear-text-area(): clears the text area of the screen.
*   clear-room-area(): clears the room area of the screen.
*   redraw-room(): redraws the room and gui (useful after coming back from a cutscene, for example).
*   redraw-dirty(): redraws only those parts of the current room have changed (this is useful in a script, if you want to make sure the effect of something like a change-object-state are visualized before the script finishes and control goes back to the main game loop, where the redraw methods are called).
*   draw-fog-over-room-area(): draws a mesh of black pixels over the game area (like what is drawn when you enter a subroom). This is useful if you want to draw an image (e.g. a cutscene), without deleting the room background, but want the room to be a bit darkened, so that the new image stands out. In MSX1 targets, due to tile attribute limitations (color clash), this just changes the palette of the background to black/dark-blue. An example script that uses this could be:
    
        
        rule examine-item(item-carta-amarilla):
            draw-fog-over-room-area()
            draw-cutscene-image(6, 8, "carta-amarilla")
            wait-for-space()
            restore-current-room-palette()
            redraw-room()
                
    
*   collision-map-clear(x1, y1, x2, y2): makes the given rectangle (in pixels) walkable in the collision. Notice that the collision mask is not defined at pixel resolution, but at a coarser resolution. So, the coordinates will be rounded down to the resolution of the collision grid.
*   collision-map-set(x1, y1, x2, y2): makes the given rectangle (in pixels) not walkable in the collision. Notice that the collision mask is not defined at pixel resolution, but at a coarser resolution. So, the coordinates will be rounded down to the resolution of the collision grid.
*   gui-off(): disables the gui and pointer. This can be used if you want to have cutscenes that occur within a room, but without the inventory/pointer being drawn. Notice that this script only sets a flag, but does not redraw the screen or delete the gui if it is currently drawn. You can call redraw-room() for refreshing the screen with the latest changes.
*   gui-on(): turns the gui back on (call redraw-room() for reflecting the change in the screen).
*   print(x,y,color,text): draws text on the screen. Note that this should be used carefully. Using it while the game screen is being displayed is likely to interact badly with the game redraw routines. It's main purpose is to be used in cutscenes. Notice that the "y" coordinate should be a multiple of 8 (it will be rounded to the nearest multiple of 8 otherwise). Depending on the platform, the engine might also round the x coordinate (to a 4 by 4 grid in CPC, for example).
*   print-paragraph(x,y,color,text,width): when you need to print a whole paragraph on a cutscene, you will have to write a series of "print" commands, one per line. It might be tricky to find where to break each sentence to fit in the allocated space in the screen. This method is just a utility method to help with that. It will take "text" split it in lines that are at most "width" pixels wide, and generate a series of "print" statements with "y" increments of 8 pixels. For convenience, notice that you can break long strings into parts in your .pak source code, by writing "my string" + "my string continuation". Also notice that the "y" coordinate should be a multiple of 8 (it will be rounded to the nearest multiple of 8 otherwise). Depending on the platform, the engine might also round the x coordinate (to a 4 by 4 grid in CPC, for example).
*   draw-cutscene-image(tilex, tiley, imagename): draws a previously defined cutscene image (defined with the cutscene-image command). tilex and tiley define the top-left coordinates (in tiles). **Important note:** if the cutscene image you are drawing is a mode0 image in Amstrad CPC, that might corrupt the current palette of the current room, and when going back to the room, the game might crash. Make sure that you issue a "set-palette" (or "restore-current-room-palette") command before the script that called this finishes.
*   draw-cutscene-image-horizontal-section(tilex, tiley, imagename, from-row, to-row): same as the one above, but you specify two extra parameters, that determine which rows of the image to draw. This is useful if you want to create more than one cutscene image in the same cutscene (to reuse the tile palette and save space). Note: this is only implemented for mode 0 images at the moment. 'from-row' and 'to-row' will be ignored in mode 1 images.
*   draw-cutscene-image-rectangle(tilex, tiley, imagename, x1, y1, x2, y2): same as the one above, but you specify four extra parameters, that determine which a rectangle within the image to draw. Note: this is only implemented for mode 0 images at the moment. x1, y1, x2 and y2 will be ignored in mode 1 images.
*   play-sfx(sfx-filename): this commands is used to play sound effects. See the section on sound effects below to learn more.
*   play-tsv-song(song-filename, tempo): starts playing a song in tsv format (see below for music formats). You can optionally pass a third parameter "force-restart" (e.g. play-tsv-song("music/mysong1.tsv", 6, force-restart)). "tempo=1" is the fastest, and the larger the tempo, the slower the music will play. By default, if you call play-tsv-song with the same song that is already playing, the only effect it will have is to overwrite the current tempo (i.e., you can make teh song faster or slower), but if you specify "force-restart", the song will be restarted even if it's the current song it's playing.
*   play-wyz-song(song-filename): starts playing a song in wyz format (see below for music formats). You can optionally pass a third parameter "force-restart" (e.g. play-tsv-song("music/mysong1.mus", force-restart)).
*   stop-song(): stops playing the current song.
*   pause(amount): pauses the game for a predefined amount of time (measured in game frames: pause(25) corresponds to pausing for one second in 50Hz machines).
*   skippable-pause(amount): same as "pause(amount)", but can be skipped pressing space / button 1
*   pause-redrawing(amount): same as the command above, but it keeps redrawing the game room while pausing (to keep animations playing).
*   skippable-pause-redrawing(amount): same as skippable-pause, but it keeps redrawing the game room while pausing (to keep animations playing).
*   set-palette(...): changes the current palette. This only has effect if the current platform supports palette changes. Parameters can be of two forms: you can pass a string, e.g. "my\_palette", to change to a palette previously defined with "define-palette", or you could pass directly the palette, like: "set-palette(1, 13, 20, 12 ...)". The only platform that currently supports palettes is CPC, where the game runs in mode 0. So, you should specify 15 colors for your palette (the first is always hardcoded to 0). Please see the documentation for the "define-palette" above for some more info on palette names.
*   restore-current-room-palette(): restores the palette to the one specified by the current room. This is useful for example, when coming back from a cutscene that could occur in many different rooms, and you need to restore the palette before redrawing the current room.
*   save-game(): saves the current game to tape/disk/cartridge (see below for more info on saving/loading games).
*   load-game(): saves a game from tape/disk/cartridge (see below for more info on saving/loading games).
*   call-assembler("function\_name"): calls an assembler function directly. This can be used to insert custom code in your game. You can add assembler files to your project using the "additional-assembler-file" command (see above). Note: if you execute "call-assembler" as the very first statement in a "rule / repeating-rule / persistent-rule", where the trigger was "use-object", "pickup-object" or "examine-object", you can assume that the pointer to the object you are interacting with will be stored in the "iy" register.
*   custom-assembler-room-draw("function\_name"): install a custom assembler room drawing routine (which will be called right after the internal "draw\_room"). This will take effect only for the current room. As soon as the room changes, it will be reset to the default. Optionally, you could call this script as custom-assembler-room-draw("function\_name", only-full-redraw), in which case the assembler method will only be called when a full room redraw is required (e.g., at room start, or when the "redraw-room()" script is called), but not during regular room partial redraws caused by object animations.
*   clear-custom-assembler-room-draw(): removes the custom assembler room drawing routine that had been installed with "custom-assembler-room-draw".
*   custom-assembler-on-update("function\_name"): install a custom assembler update routine, which will be called once per game frame, after the regular game-loop update functions are executed.
*   clear-custom-assembler-on-update(): removes the custom assembler update routine that had been installed with "custom-assembler-on-update".

You can define named scripts, that act like "functions" you can call in other scripts. To do so, you can do it like this. This should be anywhere in the game definition. For example, before or after the itemRules, onRoomLoadRules and onRoomStartRules:  

    
    script("candle-puzzle-clue-cutscene"):
        clear-screen()
        draw-cutscene-image(3,3,"candle-puzzle-clue-image")
        print(122,72,0,"GP: Gran puerta")
        print(122,80,0,"P: Puerta")
        wait-for-space()
        clear-screen()
        redraw-room()
          

One limitation that you should have in mind is that scripts can only be 127 bytes in size each. So, if you write scripts that are very large, the engine will complain. If this happens, you can break your scripts into sub-parts, and just call the next part with a call-script command at the end of the previous part.  
  
Moreover, there are a few additional scripts that should be only used within dialogues:

*   add-dialogue-option(dialogue\_state, text): adds a new dialogue option, that will take the dialogue to the specified state if selected.
*   add-dialogue-option(dialogue\_state, text, text2): some times the text for a dialogue option is longer than a single line (which is not allowed). This version allows you to specify "text" (which should fit in a line) and "text2", which will be printed after the player selects this dialogue option and can be longer than one line.
*   goto-dialogue-state(dialogue\_state): jumps to the specified dialogue state
*   scrolling-message(text): displays a message during dialogue by scrolling the whole text area up every time a new text line is rendered. This is used, for example, to display what the NPCs say during dialogue.
*   scrolling-message-pause(text): the same as above, but after displaying the text, the player will be asked to press SPACE to continue.

Finally, as mentioned above, some of these scripts can use variables. You don't need to declare these variables if you don't want to. PAKET will search the game definition for variables, and initialize them all to 0 by default. However, if you want any variable to start with a value different than 0, you can do so with the "init-variable" command, as follows:

    
    init-variable(candle4-state, 1)
          

This will tell the engine that the variable "candle4-state" should have value 1 at game start. You can put these init-variable commands anywhere in the global scope of the game definition file. For example, a good place to have them is right before the "onRoomLoadRules", since it's likely these variables will be used there.  
  
Additionally, the "init-variable" command has another use. The PAKET engine sometimes needs to determine the possible range of values of a variable, and for variables that are affected by the "inc-variable" / "dec-variable" scripts, this is very hard. If the engine complains that it cannot determine the range (this should only be needed if you are using a "password" method for saving games), then you can define the range of a variable adding two additional parameters to "init-variable" ("min" and "max" value) like this:

    
    init-variable(candle4-state, 1, 0, 3)  # indicates that this variable is initialized to 1, and can take values 0, 1, 2 and 3.


### <a name="dialogue"></a>Dialogue Definition

Dialogues are defined as finite state machines. Dialogues always start in state 1, and different dialogue options cause state changes. Each state just consists of a series of scripts, that usually starts with a series of add-dialogue-option commands. At the end of each state, the player gets to choose among the set of dialogue options that were specified. If the dialogue ever moves to the "exit" state (which is just a shortcut for state 255), the dialogue ends.  
  
This is an example dialogue definition:

    
    dialogue("dialogue1"):
        state 1:
            add-dialogue-option(2, "- Eres un monstruo de final de fase?")
            add-dialogue-option(4, "- Qué haces tú aquí?")
            add-dialogue-option(exit, "- Me das miedo, adiós.")
    
        state 2:
            scrolling-message-pause("- Me lo dicen mucho, sobretodo las mujeres, pero no, he venido solo a testear esta demo.")
            add-dialogue-option(3, "- Y qué tal está?")
            add-dialogue-option(exit, "- Me das miedo, adiós.")
    
        state 3:
            scrolling-message-pause("- Te lo digo a cambio de una cerveza.")
            goto-dialogue-state(exit)
    
        state 4:
            scrolling-message-pause("- Gutten tag. Qué dise el tío! Estoy buscando el bar. No tendrás una Paulaner por aquí?")
            if have-item(3):
                add-dialogue-option(5, "- Vaya sinver! Solo tengo esta Franziskaner.")
            endif
            add-dialogue-option(exit, "- No he entendido nada de lo que has dicho, adiós.")
    
        state 5:
            scrolling-message-pause("- Bueeno, vaaale, me sirve...")
            goto-dialogue-state(exit)
      

### <a name="cutscenes"></a>Cutscene Definition

Any part of the game where you want something to happen outside of the usual game loop (such as the player doing something automatically, an animation to play, etc.) is considered a cutscene, and it is defined separately in "cutscene scripts". Cutscenes might use additional assets, such as images, which also have to be defined beforehand.  
  
Cutscene images should be created using TILED. To define an image to be used in a cutscene, use the cutscene-image(identifier, tmx-file-path, ... options ...). For example:

    
    cutscene-image("candle-puzzle-clue-image", "cutscenes/bg-tiles-clue-mode1.tmx", self-contained-tileset, cpc-mode1)
        

This defines an image called "candle-puzzle-clue-image", which is loaded from the "cutscenes/bg-tiles-clue-mode1.tmx" TILED file (only the first tiles layer will be used, all object layers ignored). You can add additional options:

*   self-contained-tileset: this tells the compiler that this image uses a separate tileset from that used in the game, which will be compressed in the image itself. Note: for now, this option must be specified, and is the only one supported by the engine. This means that the tileset used in cutscenes is NOT shared with those used for the rooms. Hence, do not bother reusing tiles from those used in the rooms, as it will not save space.
*   cpc-mode0: this is a platform-specific flag (it will be ignored in other platforms like MSX), telling the engine that if we are in an amstrad CPC, this image will be displayed in screen mode 0.
*   cpc-mode1: this is a platform-specific flag (it will be ignored in other platforms like MSX), telling the engine that if we are in an amstrad CPC, this image will be displayed in screen mode 1, instead of the default screen mode 0 used by the in-game graphics.
*   no-palette: tells the engine not to store the palette of this image, and to display it in whichever is the current palette (might not have any effect in platforms like MSX, where the palette cannot be changed anyway).
*   palette=\[palette-name\]: tells the engine to use a specific palette to represent this image.

Once you have the image defined, you can render it with the `draw-cutscene-image(tilex, tiley, imagename)` command. This draws a previously defined cutscene image (defined with the `cutscene-image` command). `tilex` and `tiley` define the top-left coordinates (in tiles). **Important note:** if the cutscene image you are drawing is a mode0 image in Amstrad CPC, that might corrupt the current palette of the current room, and when going back to the room, the game might crash. Make sure that you issue a "set-palette" (or "restore-current-room-palette") command before the script that called this finishes.

To define the actual script/code of a cutscene, use the "define-script" command explained above, and then trigger the cutscene from any rule/script using the "call-script(...)" command.  


### <a name="savegames"></a>Saving to and Loading Games

The engine provides functionality to save the current game to tape/disk/cartridge, and then restore it. To activate this, you first need to use the "load-save-game-script" global configuration option, with this option, you can specify a script that will be executed when the player clicks on the "disc" icon in the gui. If this option is not specified, then that icon does nothing (and you might as well not even draw it in your own gui). For example, this script could be this way if you are saving games to tape:  

    load-save-game-script("my-loading-saving-script", "load or save")
    
    script("my-loading-saving-script"):
        start-dialogue("load-save-game")
    
    dialogue("load-save-game"):
        state 1:
            add-dialogue-option(exit, "- cancel")
            add-dialogue-option(2, "- save game to tape")
            add-dialogue-option(3, "- load game from tape")
        state 2:
            scrolling-message-pause("Insert your savegames tape, press REC and then press space.")
            clear-text-area()
            save-game()
            if variable-eq(io-error,0):
                scrolling-message-pause("Game saved.")
            else:
                scrolling-message-pause("IO error.")
            endif
            goto-dialogue-state(exit)
        state 3:
            scrolling-message-pause("Insert your savegames tape, press PLAY and then press space.")
            clear-text-area()
            load-game()
            # If we are here, is that there was an error:
            scrolling-message-pause("IO error.")
            goto-dialogue-state(exit)
          

What the code above does is:

*   The "load-save-game-script" command tells the game engine that the "disc" icon in the gui triggers the script called "my-loading-saving-script". The second (optional) argument of "load-save-game-script" states that when the mouse hovers over the "disc" icon the text "load or save" will be displayed as a preview.
*   We then define that script, which all it does is to start a dialogue called "load-save-game". Using a dialogue to implement a menu with various options is a simple way to deal with this. But of course, you can do this in many different ways in your own game. For example, calling a custom assembler routine.
*   We then define the dialogue, that in this case has 3 options: one to cancel and return to the game, one to save the game and one to load the game.
*   Saving the game: the "save-game()" script will save the game to tape, disk or cartridge (depending on the platform), but it assumes that a tape/disk/etc. has been placed in the tape recorder, and that the "REC" button has already been pressed (or that a non-write protected disk is present in the disk drive, etc.). Hence the message that we display telling the user to do so. Also, notice that when loading/saving to tape, interrupts are disabled, and hence we cannot maintain the split mode 0/mode 1 screen mode in Amstrad, and hence, we clear the text area ("clear-text-area()") so that we only need mode 0.
*   Loading the game: similarly, the "load-game()" script will restore a game from tape, disk, etc., assuming that there is already a tape in the tape recorder, and that the "PLAY" button has been pressed (or a disk in the drive). If this script succeeds, it will directly jump to the new loaded game, not executing anything further in the script, so, if you write further scripts after "load-from-tape()", you can assume they will only be executed if "load-from-tape()" has failed.
*   Both "save-game()" and "load-game()" might fail, and if they do, they will set a global variable called "io-error" to 1 (it'll be 0 if they succeed). So, you can use that variable to act accordingly.

  
Depending on which platform you compile your game for, the engine supports different modes for saving your games, specifically:

*   cpc: supports only saving games to "tape" (the default).
*   cpc6128: supports only saving games to "disk" (the default).
*   msx: supports only saving games via "password" (the default).
*   msxmegarom: supports only saving games via "password" (the default).

If you want to change the default, you can change this with the "load-save-game-mode" initialization command. For "tape" or "disk", this command does not take any additional argument, and should just be specified like this:

    
    load-save-game-mode(tape)
          

But if you specify the "password" method, it requires a few additional arguments (to define the text strings that will be used), as shown in the following example:

    
    load-save-game-mode(password, 
         "Please note down this code:",
         "Enter a valid code to restore a previous game:",
         "Restore game", "Cancel", "Incorrect code!",
         "abcdefghijklmnopqrstuvwxyzABCDEFGHJKLMNOPQRSTUVWXYZ123456789,.-(")
          

Specifically, it requires 6 additional strings with messages for: save game message, load game message, restore game option, cancel loading game option, and the message that should be displayed when the password entered is incorrect. The final argument is the set of characters that can be used for saving passwords. This final string should contain either 16, 32 or 64 characters (to save 4bits, 5bits or 6bits per character).  
  
Also, when saving games via password, you can greatly simplify the load/save game script, and something like this might work better:

    
    load-save-game-script("my-loading-saving-script")
    
    script("my-loading-saving-script"):
        start-dialogue("load-save-game")
    
    dialogue("load-save-game"):
        state 1:
            add-dialogue-option(exit, "- Cancel")
            add-dialogue-option(2, "- Save game")
            add-dialogue-option(3, "- Load game")
        state 2:
            clear-text-area()
            save-game()
            goto-dialogue-state(exit)
        state 3:
            clear-text-area()
            load-game()
            goto-dialogue-state(exit)
      

### <a name="sound"></a>Sound Effects

To play sound effects in your game, you can use the play-sfx command. Sound effects are specified by external files, and the compiler supports three different file types:

*   Raw binary files (".bin" extension): the SFX file should be a binary file with a sequence of PSG register/value pairs, e.g., to write value 10, to register 0, you would have bytes 0, 10. Commands are all sent to the PSG within the same frame, until one of the register value bytes has bit 6 set to 1. If you want to skip a frame without sending any commands, specify so with a 0x80. The SFX should end with byte 0x89.
*   Raw assembler files (".asm" extension): same format as above, but the file pointed at by the play-sfx command is an assembler file that when assembled, generates the binary data.
*   [AYFXEdit](https://shiru.untergrund.net/software.shtml) files (".afx" extension): the file pointed at by the command should be a .afx file created using the AYFXEdit program. When using this format, the PAKET compiler will assume sound effects will be played on the PSG channel 3. Have this into account when you compose your game songs.

The PAKET compiler can translate among SFX formats, so you can mix effects in all 3 formats within one game.


### <a name="music"></a>Music

The PAKET engine currently only supports two music formats: .tsv and WYZ. The compiler will use one or another based on whether you use the play-tsv-song or play-wyz-song commands. You can only use one or the other, but not mix them.
  
**TSV Music**  
  
This is the native PAKET engine music format. It is designed to be very compact and save space and CPU. But it is very limited. TSV music is defined in .tsv files (tab-separated values). You can edit a .tsv file with either a text editor, or with any spreadsheet editing software, such as OpenOffice, Google Sheets, or Excel. In general, the idea is to store each of the 3 PSG channels in a column, and have each row as a time step (similar to the way you would edit it in a tracker).  
  
You can put whatever you want in the top rows of the tsv file, until you reach a row that has either "instruments:" or "instruments-with-speed:" in the first column. Following this row, you should include the instrument definitions, for example:  

    
    instruments:
    piano 13,13,12,11,10,10,9,9,8,8,7,7,6
    pad 2,6,8,12,12,12,12,12,12,11,10,9,8,7,7,6,6,6,6,5,5,5,5,5,5,5,5,4,4,4,4,4,4,4,4,3
        

or  

    
    instruments-with-speed:
    instrument1 2 10,11,10,11,10,12,10,8,9,10,8,6,7,8,6,-4
    instrument3 4 1,2,3,4,5,6,7,8,9,10,11,12,12,12,12,12,11,10,9,8,7,6,5,4,3,2,1
        

Each instrument will be defined by its name in the first tsv column, and a comma-separated list of volumes in the second column. These volumes define the envelope of the instrument. Any row that has values for both the first and second column after the "instruments:" keyword will try to be parsed as an instrument, all other rows will be ignored, until finding a row that has either "sfx:" or "song:" in the first cell. If the last number is negative, it means a repeat (e.g. "-4" means that the last 4 volume values will be repeated in a loop).  
  
The difference of "instruments:" and "instruments-with-speed:" is that when you specify a speed, each volume is repeated for an extra number of cycles equal to the speed value. So, basically, if you specify "0" as the speed, "instruments-with-speed:" is equivalent to "instruments:", if you specify "1" as the speed for an instrument, then it's like if each volume value was repeated twice, if you specify a "2", it's like if it was repeated 3 times, etc. One caveat is that if you use "instruments-with-speed:" then assembler code to manage the instrument speed will be added to the music player, and it'll be ~100 bytes longer. So, if you are tight on memory and you can do without speed in your instruments, you might be able to save some bytes.  
  
Following the "sfx:" row, you should include sfx definitions if any (if you are not using sfx, then you do not need to even have an "sfx:" tag). For example:  

    
    sfx:
    open_hihat  "sfx_open_hihat.asm"
    drum_short_re "sfx_drum_short_re.asm"
        

Each sfx row has two columns: the SFX name (make sure the sfx name is a symbol that can be used as an assembler label, so, start with a letter, and then use either letters, underscores or numbers), and the file defining the sfx.  
  
When the "song:" tag is found, each subsequent row is considered to be part of the song.  
  
Each cell of the song rows can either be empty, or have a list of commands, separate by commas. The commands that are accepted are:  

*   **Notes**: for example: La1, Do3, Re#2, Sib4, etc. Each note is the note name (Do, Re, Mi, Fa Sol, La Si), optionally a # or b mark, and a number indicating the octave.
*   **Instruments:** The default instrument is "squarewave", which is just playing a raw note on the PSG. But you can specify other instruments (see below).
*   **Sound effects:** sfx(sfx-name).
*   **Control**:
    *   Repeat(n) and EndRepeat: These can be nested (up to 3 levels deep). To control loops.
    *   PlaySong(song:speed): jumps to another song (this is useful if you want to split your songs into smaller pieces so that the music buffer, where songs are decompressed can be smaller, to save memory; but do not break up songs too much, or otherwise, they will not compress well! Find the right balance). If "speed" is 0, it reuses the speed of the current song. By default, the PAKET compiler already tries to split a song in parts to optimize. But if it finds a "PlaySong" command in a song, it assumes that you have done this manually, and will not try to optimize further (see the "-no-song-opt" flag).
*   **Effects:**: volume(n). To set the volume of a channel, between 0 and 15. Notice this is additive ("15" leaves instrument volumes untouched, 14, decreases their volume by 1; 13 decreases by 2, etc.).

In the current version, once a song reaches the end, it will restart from the beginning (this will be customizable in the future).  
  
This is an example of the first few lines of a music tsv file:

    
    Westen House (in-game 1 song)
    Santiago Ontañón, 2021
    
    instruments:
    piano 13,13,12,11,10,10,9,9,8,8,7,7,6
    pad 2,6,8,12,12,12,12,12,12,11,10,9,8,7,7,6,6,6,6,5,5,5,5,5,5,5,5,4,4,4,4,4,4,4,4,3
    
    sfx:
    open_hihat  "sfx_open_hihat.asm"
    drum_short_re "sfx_drum_short_re.asm"
    
    song:
    Repeat(2),Piano,La1 - -
        
        
        sfx(open_hihat)
        
    La1   
    Do2   
        
        
        sfx(open_hihat)
        
    La1   
    Do2   
        
    Re2   
    Re#2    sfx(open_hihat)    
        

  
**WYZ Music**  
  
This is the [WYZTracker](https://github.com/AugustoRuiz/WYZTracker) format. This is a much more powerful player that supports many effects and allows you to create more complex songs, but at the price of being larger and using a bit more CPU. Please see the WYZTracker website for more details on this format.  
  
Just have in mind that you need both the .mus file, and the instruments file (a .asm file) containing the instrument data. If you have only one song, say it is called "my-music.mus", you can just rename the instruments file as "my-music.mus.asm" and the compiler will find it. But if you have more than one song, sicne WYZTracker generates a single unified instruments file for all songs, you can specify the name of your instruments file with a command like this towards the beginning of your main .pak file:

wyz-instruments-file("instruments.asm")


And remember that MSX/CPC have a different PSG base frequency, and you will have to export your song from the WYZTracker differently for each computer, or the note frequencies will not be correct.

Back [home](https://github.com/santiontanon/paket/wiki)