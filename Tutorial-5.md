# PAKET Engine Tutorial 5: Bells and Whistles


This fifth tutorial will teach you about a collection of separate functionalities of the engine, and how to add them to your games, such as sound, dialogues, subrooms, cutscenes, loading screens and more! You can find the full documentation of the PAKET engine [here](https://github.com/santiontanon/paket/wiki).  
  
You can do this tutorial from scratch without any additional file, other than the PAKET engine jar file. But we have prepared data files ready for you so that you can just download them and compile the resulting game. You can find the files in the examples/tutorials folder.  
  
The starting point is Tutorial 3. So, let's assume that we have Tutorial 3 finished, and let's start adding stuff to it bit by bit. Most of the sections below are independent, so, you do not need to follow all of them, just follow those that contain the parts you want to learn about.  


Step 1: Loading Screens (CPC-only)
=================================

Loading screens was a very common practice in the 80s videogames, specially those that loaded from tape. Loading a game takes a long time, and it is nicer to do that with a nice image on screen. Notice that adding a loading screen increases the loading time of your game (as there is now more data that needs to be loaded), but it is a nice nostalgic touch. The CPC and CPC6128 platforms support loading screens. The MSX platforms do not, as those are compiled into cartridges, and load time is instantaneous, so, a loading screen does not make sense. You can still add a splash screen to your game if you want, but you can do so via a cutscene as we will explain below.  
  
Let's start by drawing a loading screen for CPC. You have two options:  

*   Mode 0 image: 160 \* 200 pixels in resolution and 16 colors palette
*   Mode 1 image: 320 \* 200 pixels in resolution and 4 colors palette.

Draw your loading screen in either of those formats (for the tutorial we will be using the loading screen of "The Key: Episode 1"):  
  

<img width="640" height="400" alt="loading-screen" src="https://github.com/user-attachments/assets/fa90cd99-6776-4389-8407-4c0693bf1903" />

  
And then just add this to your game definition .pak file:

    
    loading-screen("loading-screen.png", cpc-mode0)
    

And that's it! Your game already has a loading screen! You can add more than one loading screen by just repeating this command several times, and they will be loaded in sequence. For tape games, loading screens are just loaded and displayed one after another (and then the game is loaded), and for disk games, the loading screen is shown and a 5 second pause is inserted before the next loading screen/game is loaded.  

  

Step 2: Cutscenes
=================

Point and click games typically have lots of cutscenes, where action happens without the player doing anything. One such example is the intro sequence, where usually some credits, animations, etc. are played. Let us show how to add cutscenes to your games.  
  
We will add two cutscenes to the example game. One will just contain an image and some text, and the other will make the player move and say something. The key to adding cutscenes is the concept of a "script". A script is just a piece of code that is executed whenever some event happens. For example, you could define a script like this:

    
    script("my-script"):
        message("hey! this is printed from a script")
        wait-for-space()
        clear-text-area()
    

  
And then you can call it form any of your rules with call-script("my-script"). You can define as many scripts as you want, and the only constraint is that each script must use less than 128 bytes of space when compiled by the engine. In practice, this is not a big restriction, since if your script grows large, you can split it into parts, and have a master script that calls each of the subparts, etc. Basically, you can think of a script as a function in a regular programming language (except that it does not take input arguments, nor returns any value).  
  
Ok, so, let's use this to define a script that will display some introduction for our game (assuming a CPC platform):  

    
    script("my-cutscene-script"):
        clear-screen(cpc-mode0)
        draw-cutscene-image-rectangle(6, 8, "my-cutscene-img", 0, 0, 4, 3)
        wait-for-space()
        clear-screen(cpc-mode1)
        set-palette(0,0,0)
        print(80, 80, 3, "Tutorial 5: Bells & Whistles")
        call-script("text-fade-in")
        wait-for-space()
        call-script("text-fade-out")
        clear-screen(cpc-split-mode1-mode0)
        set-palette("room_tutorial")
    
    cutscene-image("my-cutscene-img", "cutscene1.tmx", self-contained-tileset, cpc-mode0)
    
    script("text-fade-in"):
        set-palette(0, 0, 1)
        pause(10)
        set-palette(0, 0, 13)
        pause(10)
        set-palette(0, 0, 26)
    
    script("text-fade-out"):
        set-palette(0, 0, 13)
        pause(10)
        set-palette(0, 0, 1)
        pause(10)
        set-palette(0, 0, 0)
    

Notice that we went fancy here, and introduced lots of different things. Let us explain it step by step. The script starts by clearing the screen, and setting it to "mode 0", since we do not want text initially. Then, it draws an image using the "draw-cutscene-image-rectangle" command. This is a useful command to draw images for your cutscenes. What we did was first to draw an image like this:  

<img width="256" height="96" alt="cutscene1" src="https://github.com/user-attachments/assets/52b2169b-aecf-4745-85ec-cc95611a24ed" />

  
And then, convert it to a TILED image (.tmx file). I personally just create .tmx files with a text editor, but I understand others would prefer to use the TILED editor for that). In any case, You can check the tutorial files for an example (but you should be already familiar with how to create .tmx files from having authored rooms before). Once you have the tmx file, the way the script works is this:

*   You first define a cutscene image with the "cutscene-image" command. This command has some arguments: the name you want to give to this image, then a path to a .tmx file (cutscene images are defined by TILED files), and then a list of platform-specific tags. The "self-contained-tileset" tag is necessary in the current version of the engine. And since this is a mode 0 image, we will pass "cpc-mode0".
*   Once we have our image defined, we can draw it, or parts of it with the "draw-cutscene-image-rectangle" command (there are variants of this command, like "draw-cutscene-image" or "draw-cutscene-image-horizontal-section" for convenience, but they are just syntactic sugar over the base "draw-cutscene-image-rectangle").
*   The "draw-cutscene-image-rectangle" command takes first the x, y coordinates (in tiles) of the top-left where we want to draw our image in screen, then the name of a cutscene image, and then the part of the image we want to draw as "x1, y1, x2, y2", where "x1, y1" are the top-left coordinates, and "x2, y2" the bottom-right coordinates (in tiles) of the sub-part of the image we want to draw.

The rest of the script then waits for the user to press space, then clears the screen (to mode 1, so we can display text), and then it prints some message to the center of the screen, fading it in and out. The fade-in/out is accomplished by first setting the palette to all black, printing the message in black color, then printing the text, and then changing the color with some pauses.  
  
Finally, the script restores the screen mode to the mode 0 / mode 1 split mode that is used for the game, and restores the palette to that in the first room with set-palette("room\_tutorial"). You can refer to the palette used by any of the rooms in your game as "room\_\[room name\]", where you replace any special characters like spaces by underscores in the room name.  
  
Alright, we have our script, now let's call it!  
  
We want to call this script at the very beginning of the game, before the first room is even drawn, so, we can do that by adding this rule to the first room:  

    
        on-room-load-rule true():
            call-script("my-cutscene-script")
    

  
This rule will be triggered when the first room is loaded ("on-room-load-rule"), but before it is displayed. The engine requires a room to be loaded at all times to work, so, we cannot execute scripts before any room is loaded. So, this is the way to achieve cutscenes before the first room starts. Notice that "true()" trigger, which means that there is no condition, and this rule will always be triggered when the room is loaded (more on that below).  
  
Let us now add a second script, that will be triggered once the room is actually displayed, and where we will make our character do things. We can define it like this:  

    
    script("my-cutscene-script-2"):
        message("Oh no! I need to go to work, but where are my keys?!")
        skippable-pause(100)
        clear-text-area()
        walk-to(56, 80)
        message("I don't see them anywhere!")
        skippable-pause(50)
        clear-text-area()
        walk-to(72, 80)
    

  
Nothing interesting in this script, just printing some messages, waiting some time for the player to read, and making the player "walk-to" different positions of the screen.  
  
Let us now call that script, we want it to be called after the room has been rendered, so, we will do that by adding this rule to the room:  

    
        on-room-start-rule true():
            call-script("my-cutscene-script-2")
    

  
You can now see that the difference between "on-room-load-rule" and "on-room-start-rule" is that "on-room-load-rule"s are checked immediately after a room is loaded, but before it is rendered, while "on-room-start-rule"s are checked after the room has been loaded and rendered.  
  
We now know how to add scripts and cutscenes, but there is a small problem. If our game were to have two rooms, each time we came back to this first room, the two cutscenes would be triggered! We do not want that! So, we can protect them with some variable, for example, changing the rules to this:  

    
        on-room-load-rule variable-eq(intro-custcenes-played, 0):
            call-script("my-cutscene-script")
    
        on-room-start-rule variable-eq(intro-custcenes-played, 0):
            call-script("my-cutscene-script-2")
            set-variable(intro-custcenes-played, 1)  
    

  
Now, that variable will be set to 1 after the second cutscene is played, and hence, the rules will not be triggered anymore.  
  
**Note:** if you are working on an MSX platform and want to have a loading screen. your only option is to use a cutscene as described in this section.  
  
**Note 2 (space saving trick):** imagine that you have a cutscene where one of the tiles, A, is an exact horizontal mirror of another tile B. If you have this, and you want to save some bytes. You can set the tile number of A in the .tmx file as "B + 128". This saves one tile, and the engine knows how to mirror tiles on the fly. Notice that TILED will complain and the image will not be correctly displayed there. But it will be correctly displayed in the engine.  
  

  

Step 3: Custom Assembler routines
=================================

The PAKET Engine is very minimalistic, and it is very likely that you will want to add functionality that is not supported by the engine. When this happens, the engine allows you to define custom assembler functions that can be called at different parts of the game execution.  
  
To define a custom assembler function, just write it in your own .asm file, and then include that file into the project like this (you can put this line in game.pak for example, but anywhere is fine):

    
        additional-assembler-file("custom-assembler.asm")    
    

  
And now, all you have to do is to call your function! The PAKET Engine supports two different ways to do this:

*   **Directly calling them**: from any script/rule you can call a custom assembler function by doing something like: `call-assembler("function_name")`
*   **Installing a recurrent callback**: you can also tell the engine that you want a function called every time a certain event happens. There are two events where you can install custom assembler calls:
    *   Room redraw events: if you call `custom-assembler-room-draw("function_name")` from any rule/script. From that point on (and until the player moves to a different room), each time the room is redrawn, your "function\_name" method will be called (after redraw is done). This includes partial redraws (like when part of the room is redrawn because an object has an animation). If you want your function to be called only when there is a full redraw (i.e., when entering a room, or when ascript calls `redraw-room()`), you can do that with `custom-assembler-room-draw("function_name", only-full-redraw)`. You can always remove your callback with `clear-custom-assembler-room-draw()`.
    *   At each game update cycle: similarly, you can install a callback at each game update cycle with `custom-assembler-on-update("function_name")`, and remove it with `clear-custom-assembler-on-update()`.

Let's give these a try!  
  
Create a new assembler file and call it, for example custom-assembler.asm. Then type something like this (assuming Amstrad CPC, see the tutorial files for the equivalent code for MSX):

    
    my_assembler_function1:
        ; Write some pixels in the top-left corner of the screen
        ld a, #ff
        ld (#c000), a
        ret
    
    my_assembler_function2:
        ; Write some pixels in the the left part of the game area
        ld a, #ff
        ld (#c200), a
        ret    
    

Now we have two simple assembler functions that write some pixels to the screen (just so that we can see that they actually executed). Go to game.pak, and add this line anywhere:

    
        additional-assembler-file("custom-assembler.asm")    
    

Now, go to scripts.pak, and add the custom assembler call in "my-cutscene-script", for example right after the cutscene image is drawn, it will look like this:

    
    script("my-cutscene-script"):
        clear-screen(cpc-mode0)
        draw-cutscene-image-rectangle(6, 8, "my-cutscene-img", 0, 0, 4, 3)
        call-assembler("my_assembler_function1")
        wait-for-space()
        clear-screen(cpc-mode1)
        set-palette(0,0,0)
        print(80,80,3,"Tutorial 5: Bells & Whistles")
        call-script("text-fade-in")
        wait-for-space()
        call-script("text-fade-out")
        clear-screen(cpc-split-mode1-mode0)
        set-palette("room_tutorial")    
    

If you execute the game now, you will see that there are some pixels drawn on the top-left of the screen when that cutscene is drawn!  
  
Let us now try to install a routine on room redraw. Go to rooms.pak, and edit the on-room-load-rule rule to look like this.

    
        on-room-load-rule variable-eq(intro-custcenes-played, 0):
            call-script("my-cutscene-script")
            custom-assembler-room-draw("my_assembler_function2")    
    

Now as soon as the room redraws some pixels will be drawn on the left-side of the screen. Of course, this is not useful. But you can use these custom assembler routines for achieving things that are hard to do with the engine itself. For example, in "The Key", we used these heavily in puzzles where the background changed based on other interactions, and it was easier to create custom drawing assembler routines than to recreate the visual effect we wanted with tiles and objects, as the engine supports.  
  
Finally, let's look at a nice trick that might come useful. Notice that the "call-assembler" just calls any assembler label. So, we can use it to call engine functions themselves. Once you build your game, you will notice that a file called "pac-en.html" is created in the build folder (the name will actually be "pac-{LANGUAGE}.html" where LANGUAGE is the language of the game you are creating). This is a rendering of the final assembler code that the PAKET compiler generated for your game, and you can see all the source code with all the functions, and variables that were defined. For example, you can see that each variable you used in your game is defined as an assembler variable starting with " game\_state\_variable\_". So, you can use those labels in your custom assembler routines.  
  
Another useful label to know is "game\_start", this is the function that is called when the game starts, and initializes everything and starts the game. If you ever want the game to restart, you can just do: call-assembler("game\_start"), and the game will restart. Let's try this! Add a script like this to your scripts.pak file (this assumes Amstrad CPC, see the tutorial files for the equivalent for MSX):

    
    script("game-over-script"):
        clear-screen(cpc-mode1)
        set-palette(0,0,26)
        print(90,80,3,"Game Over")
        wait-for-space()
        call-assembler("game_start")  # restart the game    
    

Now call this script from any of your game rules (for example exiting through the door once it's open), and you will see that the game will display a Game Over screen, wait for space, and then the game will restart.  
  

Step 4: Music and SFX
=====================

The PAKET engine supports the following format for music files (you cannot mix formats, and all songs must be in the same format):  

*   **TSV**: this is the custom internal PAKET engine music format, where music files are just .tsv files ("tab-separated values"), of the kind that Google Sheets or EXCEL export. It is quite limited in the type of effects or instruments that can be used. But the songs and player are very compact and use very little memory. Please refer to the full engine documentation for an explanation of this format.*   **WYZ**: this is the [WYZTracker](https://github.com/AugustoRuiz/WYZTracker) format. This is a much more powerful player that supports many effects and allows you to create more complex songs, but at the price of being larger and using a bit more CPU.

Let us assume that we already have a song in .tsv format called "music.tsv" (which we placed inside of the "sound" folder), together with any sound effects that the song uses. Music can be played with the following scripts:  

*   play-tsv-song(song-filename, tempo): tarts playing a song in tsv format (see below for music formats) at the given tempo. "tempo=1" is the fastest, and the larger the tempo, the slower the music will play.
*   stop-song(): stops playing the current song.

For example, let's take the "on-room-load-rule" of the room in our tutorial and add the following line:

            play-tsv-song("sound/music.tsv", 16)    
    

Try to run the game now, you'll see that as soon as the room starts, music will start playing. If you wanted to use WYZ music, you can do the exact same thing, except the command is `play-wyz-song(song-filename)`, the file should be a .mus file, and there should be a corresponding .mus.asm file (same file name as the .mus one, just with an added .asm extension) containing the instrument data. Just remember that MSX/CPC have a different PSG base frequency, and you will have to export your song from the WYZTracker differently for each computer, or the note frequencies will not be correct.  
  
Let us now ad sound effects (SFX). The PAKET engine supports three SFX formats:

*   Raw binary files (".bin" extension): the SFX file should be a binary file with a sequence of PSG register/value pairs, e.g., to write value 10, to register 0, you would have bytes 0, 10. Commands are all sent to the PSG within the same frame, until one of the register value bytes has bit 6 set to 1. If you want to skip a frame without sending any commands, specify so with a 0x80. The SFX should end with byte 0x89.
*   Raw assembler files (".asm" extension): same format as above, but the file pointed at by the play-sfx command is an assembler file that when assembled, generates the binary data.
*   [AYFXEdit](https://shiru.untergrund.net/software.shtml) files (".afx" extension): the file pointed at by the command should be a .afx file created using the AYFXEdit program. When using this format, the PAKET compiler will assume sound effects will be played on the PSG channel 3. Have this into account when you compose your game songs.

Let us assume you have some sound effects in .afx format. Let's edit the interaction rules we had for interacting with the drawer to make them look like this (we just added two new lines to play SFX):

        repeating-rule use-object(4) && variable-eq(desk-state, 0):
            change-object-state(4, "open")
            message("You open the drawer.")
            set-variable(desk-state, 1)
            play-sfx("sound/door-open.afx")
    
        repeating-rule use-object(4) && variable-eq(desk-state, 1):
            change-object-state(4, "closed")
            message("You close the drawer.")
            set-variable(desk-state, 0)
            play-sfx("sound/door-close.afx")
    

  
Recompile and run the game again, you'll see that you will get SFX when opening/closing the drawer!  
  
Just remember one final thing. If you are creating games for MSX and Amstrad CPC, recall that their PSG chips have differnt base frequencies, and hence the same .afx/.bin/.asm file will play differently on MSX and CPC (it will sound lower pitch on CPC). So, make sure to create SFX specifically for the platform you are targetting.  


Step 5: Dialogue
================

A key component of classic point and click games is dialogues. While minimalistic, the PAKET engine also has a dialogue system built in, with which you can create scripted dialogue interactions with objects in the game. Let us create an example.  
  
We will start by creating a new object in our scene, that we can talk to (but feel free to just skip this part, and add the interaction to one of the chairs or any other object you prefer in this example). We added a "dog" (pardon the simplistic graphics, this is just a tutorial hehe) to our objects image, and left it like this (example for Amstrad CPC):  

<img width="192" height="80" alt="objects-no-key" src="https://github.com/user-attachments/assets/23ea4c5c-5213-4ff5-837a-72bf6b266ba1" />

Let's add the dog to our room. Add this object definition to the objects.pak file:  

    
        object("dog", "dog", "A big but cute dog, looking a bit too eager to please."):
        state("idle", "left"):
            animation(10,  0, 1):
                image("objects.png", 32, 24, 40, 40)
                image("objects.png", 40, 24, 48, 40)
                collisionmask("0000", "0000", "0000", "1111")
    

And then add the object to the .tmx file in TILED (see Tutorial 2 for how to do this).  
  
Let's now add the actual dialogue. You can add the dialogue wherever you want in the source code, but let's add it to scripts.pak, for example. For now, just add this, and we will explain below how it works:  

    
    dialogue("dialogue-dog"):
        state 1:
            add-dialogue-option(2, "Good boy!")
            add-dialogue-option(3, "Hello there!")
        state 2:
            scrolling-message-pause("Woof!!")
            clear-text-area()
            add-dialogue-option(exit, "Bye now!")
        state 3:
            scrolling-message-pause("Woof, woof!!")
            clear-text-area()
            add-dialogue-option(exit, "Bye bye now!")    
    

Now go to rooms.pak, and add this rule to your room:  

    
        repeating-rule talk-to-object(7):
            start-dialogue("dialogue-dog")    
    

Where "7" here is the ID of the object when we added it to TILED. Just replace "7" with whatever the ID of the dog you added in TILED was. If you run the game, now, you will see that when you use the "talk" action on the dog, a small dialogue will start. Let's look at how the above dialogue definition works:

*   A dialogue is created with a `dialogue("dialogue-name")` command. You can create as many dialogues as you want (if memory allows); just give each of them a different name.
*   The `start-dialogue("dialogue-name")` command can be used in any rule or script to start a dialogue. The only constraint in Amstrad CPC is to make sure you are in a screen mode that has Mode 1 at the top of the screen (as text needs to be rendered in screen Mode 1).
*   A dialogue is made out of a series of states. The dialogue always start at state "1".
*   Each state is just like a regular script. You can use any commands that you would use in a regular script. Additionally, there are a few commands that you can only use in dialogues: add-dialogue-option, goto-dialogue-state, scrolling-message and scrolling-message-pause. These commands are designed to be used only within a dialogue.
*   In each dialogue state, you should add some "add-dialogue-option" commands, which are the options the player can choose from. The first argument is the dialogue state you will reach if selecting this option, and the second is the text of the option. The text should fit within one line of text. If it does not, use the alternative add-dialogue-option(dialogue\_state, text, text2) command, where "text" is what will be displayed as an option (which should fit in 1 line), and "text2" is what the player will actually say after selecting the option (which can be longer than one line).
*   There is a special state "exit" which represents ending the dialogue.


Step 6: Subrooms
================

A "subroom" is one that only uses part of the screen, and that leaves the previous room drawn in the background. This is useful, for example when having a "zoom in" into part of a room, like for opening a drawer and showing its contents. Let us create a subroom for doing precisely that in our small demo game.  
  
We'll start by drawing some tiles for adding a new room that shows the content of the drawer. Use your favorite image editor to add graphics for the drawer and for the key object that will be drawn inside (we had graphics for the "item" version that is rendered in the inventory, but objects that are rendered in the game area are separate from those in the inventory). Specifically:  

*   Add the key to the object graphics, e.g., like this:  
    
<img width="192" height="80" alt="objects" src="https://github.com/user-attachments/assets/37123474-9caa-4fc6-a6ce-c64c3f536a32" />
    
    
*   Add some tiles for drawing the drawer, e.g., like this:  
    
<img width="512" height="32" alt="bg-tiles" src="https://github.com/user-attachments/assets/6147b8ce-e017-487f-b0a8-4cf7936f0ca1" />
    
      
*   In tiled, create a new room that looks like this:  
    
<img width="224" height="192" alt="drawer-tiled-example" src="https://github.com/user-attachments/assets/8508ce57-3bc4-42c5-a9ce-46da44011cc1" />    
      
    Notice that since there will be no player in this room (the only object is the key), there is no need for a collision layer. When you do not define a collision layer in TILED, the engine interprets it as having empty collisions everywhere. Also, see that we left a set of black tiles around the drawer. Feel free to do that or not, but it helps to frame the subroom when drawn on top of the previous room. We saved that TILED file as "room16-drawer", but feel free to use the filename you prefer.

Now that we have the room, let's add it to the game. Specifically, we need to do the following:

*   First, let's add the new object definition for the key object. In the objects.pak file, add this definition at the bottom:
    
        
        object("key", "key", "A key."):
            state("idle", "front"):
                image("objects.png", 40, 0, 48, 8)
        
    
Let's now add the room definition to the game. The room will only need two rules, one for picking up the key, and one for leaving the room, and go back to the previous room:

    
    room("drawer", "room16-drawer.tmx", 4, 1, subroom):
        persistent-rule pickup-object(4):
             gain-item(item-key)
             message("You found a key!")
        persistent-rule-effect:
            remove-object(4)    
    
        rule click-outside-room-area():
            go-to-room("tutorial", 40, 70)
    

A few comments about the code above:

*   In the room definition, notice we used the "subroom" tag. This tells the engine that when drawing this room, the previous one should not be deleted. So that we get the "room within room" effect. You can add a `frame-around-subrooms(false)` if you don't like the frame that the engine draws around subrooms. Try the game with and without it to see the effect.
*   Notice that we set "4, 1" for the room coordinates, so that the room is drawn more or less where the desk is. Play with these numbers to see the effect. Just be careful not to set the room too close to the edges of the screen if you are drawing a frame around the subroom, or you will get graphic glitches.
*   Notice we used a persistent rule for the pickup (see Tutorial 4).
*   Finally, for the rule to exit the room, notice we used a new trigger: `click-outside-room-area()`. This trigger is only useful for subrooms, and triggers when the player clicks outside of the small space occupied by the subroom.

*   Finally, we need to modify the code of the main room so that we can enter this new subroom. Specifically:
    *   Remove this rule we had before:
        
            
                rule examine-object(4) && variable-eq(desk-state, 1) && variable-eq(key-found, 0):
                    gain-item(item-key)
                    message("You found a key!")
                    set-variable(key-found, 1)
            
        
    *   Instead, add this rule:
        
            
                rule examine-object(4) && variable-eq(desk-state, 1):
                    go-to-room("drawer")
            
        
        Notice that we do not need to specify player coordinates this time in `go-to-room` since there is no player in that room.
    *   Now, if you just run the game, when you come back from the drawer, you will notice that the drawer is closed again (but it was open!). That's because we forgot a rule to maintain the state (see Tutorial 4). Add the following rule, and all should now be working!:
        
            
                on-room-load-rule variable-eq(desk-state, 1):
                    change-object-state(4, "open")                
            
        

And that's it! We have added a subroom to the game! You can use this feature to add many different effects. For example, if you wanted to add a zoom-in on the face of the dog while having the dialogue.


Step 7: Localizations
=====================

It is common to release point and click games in multiple languages. The PAKET engine allows you go create translations to different languages (that will be compiled into separate binaries). These are called "localizations". To create a localization, do the following:

*   Go to the "build/cpc" folder (or "build/msx" if you are doing this tutorial on an MSX). And locate a file called "localization.template". The file should look something like this (we only show the beginning of the file here):
    
        
        line:
        "Examine "
        ""
        
        line:
        "Pick up "
        ""
        
        line:
        "Use "
        ""
        
        line:
        "Talk to "
        ""
        
        line:
        "Exit through "
        ""
        
        line:
        " with "
        ""
        
        line:
        "A big but cute dog, looking a bit too eager to please."
        ""
        
        line:
        "A key."
        ""    
        
    
*   As you can see, the file contains all the text strings appearing in the game. Start by making a copy of this file, and place it into the same folder where you have your .pak files. We will assume we are creating a spanish localization, so, we will rename the copy we made of the file as "localization.es".
*   Now you can edit this file, filling in the translations, for example, for the portion of the file shown above, you will leave it as:
    
        
        line:
        "Examine "
        "Examinar "
        
        line:
        "Pick up "
        "Coger "
        
        line:
        "Use "
        "Usar "
        
        line:
        "Talk to "
        "Hablar con"
        
        line:
        "Exit through "
        "Salir por"
        
        line:
        " with "
        " con "
        
        line:
        "A big but cute dog, looking a bit too eager to please."
        "Un enorme perro adorable, pidiendo que le hagan caso."
        
        line:
        "A key."
        "Una llave."    
        
    
    When adding your translations pay attention to capitalization and spaces. If the original string is `" with "`, translate it to `" con "`, with exactly a space before and a space afterwards, and all in lower case, respecting the original casing and spacing. Otherwise, the text might not display properly in the game.
*   Now you can just recompile your game for both languages:
    *   Running this from the tutorial folder (i.e., from `examples/tutorials/tutorial5-bells-and-whistles`) will generate an english version:
    
        
        java -jar ../../../target/PAKET.jar cpc/game.pak cpc en cpc/built

        
    
    *   And running this from the tutorial folder will generate a spanish version:
    
        
        java -jar ../../../target/PAKET.jar cpc/game.pak cpc es cpc/built
        
    
*   You can create as many copies of the localization file as you want, each of them with a different language. Just be careful with one detail: if you change the text in the original language, you will have to update each localization file. So, we recommend leaving localizations for the very end of the development cycle. Another useful flag is `-partial-localization`, in case you want a localizaiton that only overwrites part of the text strings and not all (the localization file can then just contain a small subset of sentences). This is useful, for example, to generate a version with "slang", for which most of the text will be the same, but just some parts want to be replaced.
