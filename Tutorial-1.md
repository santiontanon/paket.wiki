# PAKET Engine Tutorial 1: Hello World


This short tutorial will teach you how to create your very first project using the PAKET Engine. It's the simplest possible project you can create. Other tutorials will teach you more advanced features of the engine. You can find the full documentation of the PAKET engine [here](https://github.com/santiontanon/paket/wiki).
  
You can do this tutorial from scratch without any additional file, other than the PAKET engine jar file. But we have prepared data files ready for you so that you can just download them and compile the resulting game. You can find the files in the `examples/tutorials` folder.
  

Step 1: Font, pointers and GUI graphics.
========================================

The very first step is to draw the graphics needed for the graphical interface of the game. Namely, you need a font, the pointers and a GUI. For this tutorial, we are giving you already drawn files for this that you can use:  

*   **Font:** The font should be drawn on a png file with a pure red background (255, 0, 0). Enclose each character in a black box, and draw the characters in pure white (255, 255, 255). Make sure that colors are pure colors in your image, and no shades are used. Each character must be 8 pixels tall, but can be of an arbitrary width. Arrange all your characters in rows of 8 pixels in height. For example, you can use this font that we drew for "The Key":  
          
<img width="384" alt="font-thekey" src="https://github.com/user-attachments/assets/43e9a8de-3086-4338-82fb-97366bcf5c7e" style="image-rendering: pixelated" alt="No aliasing image"/>


*   **Pointers:** In MSX, pointers are defined by 16x6 sprites, and each pointer can use up to two sprites (so, we can use two colors+transparent). In CPC, pointers are 7 pixels wide (but should be drawn in a 8 by 8 pixel grid) and can have arbitrary height.). For example, here are some pointers for the MSX version:  

<img width="384" alt="pointers" src="https://github.com/user-attachments/assets/8585fb08-5b89-4400-b38c-5301ff902695" style="image-rendering: pixelated" alt="No aliasing image"/>      
    
*   **GUI:** The GUI shows the action verbs, as well as the inventory. It must be 32 pixels tall, but can be of an arbitrary width. The left-hand size will contain the verbs, arranged in two rows of 3 slots in each row. Each verb is 8 pixels wide in CPC and 16 pixels wide in MSX. The remaining area is reserved for the inventory. For example, this is a GUI for CPC that is 112x32 pixels in size:  
      
<img width="448" alt="gui-14" src="https://github.com/user-attachments/assets/23b825f4-8afc-4e0d-b143-508d3eb294c4" style="image-rendering: pixelated" alt="No aliasing image"/>


Step 2: Creating a Room.
========================

The next step is to create a room. Rooms are created using [TILED](https://www.mapeditor.org/). Create a room of your prefered size, but with at most 11 tiles in height, and at most 16 tiles in width. Remember, tiles in CPC are 8x8 pixels in size, and tiles in MSX are 16x8 pixels in size. You can find an example room in the tutorial folder (see "room12.tmx", and "bg-tiles.png"). We will not teach you how to use TILED in this tutorial, but just give you some basic instructions that the rooms must follow:  

*   Dimensions: as stated above, rooms must be at most 16 tiles in width, and at most 11 tiles in height.
*   Layers: for now just create a single tile layer and call it "background".
*   Format: in "Map Properties", make sure the "Tile Layer Format" is set to "CSV".

In later tutorials, we will teach you more about rooms, and how to fill them with objects, how to define collision masks, etc. But for now, let's keep it simple!  
  

Step 3: Creating the Game Script.
=================================

Creating games in the PAKET Engine involves programming in the PAK programming language (.pak files). This is a scripting language similar to SCUMM, but specifically designed for 8bit point and click games.  
  
Create an empty text file, call it whatever you want, but for example "game.pak", and write this in it:  

    
    # Tutorial 1: Hello world!
    
    language("en")
    font("font-thekey.png", 
         " ¡!¿$&'()?,-.",
         "0123456789:;Çüé",
         "ABCDEFGHIJKLMNO",
         "PQRSTUVWXYZàçèï",
         "abcdefghijklmno",
         "pqrstuvwxyzòáíóú",
         "ñÑ^")
    built-in-texts("I can't pick that up!",
                   "I can't use that!",
                   "I don't know what to say!",
                   "I already have it!",
                   "I can't reach from here!")
    action-names("Examine ", "Pick up ", "Use ", "Talk to ", "Exit through ", " with ")
    
    text-area(1, 0, 14, 5)
    game-area(2, 6, 12, 11)
    gui(1, 18, "gui-14.png")
    inventory(10, 2)
    pointers("pointers.png")
    
    room("tutorial", "room12.tmx", 1, 0):
    

Let us see what does this do, line by line:

*   The first line is just a comment, any line starting with "#" is a comment.
*   The second line defines the language of your game. This is just a language name, you can write whatever you want, for example, you can make up your own language, and call it language("foo"). But in this example, we set it to "en", to indicate that this will be in English.
*   The next line defines the font. It has a first argument specifying the name of the font image (that you created above), and then a series of additional arguments, each one stating which characters were defined in each row of the font image.
*   The nest two commands, built-in-texts and action-names, define the basic texts that the engine uses to react to actions that do not work in the game, and also to name the basic verbs that you can use in PAKET Engine games.
*   Next, we set the screen dimensions with "text-area", "game-area" and "gui" (more on this below).
*   After that, we specify the graphics for the GUI, in this case "gui-14.png".
*   Then, we set the inventory size, which will not play any role in this tutorial, as there are no items to pick up, but we should still specify it. This means that we will have 2 rows of 10 items in each row.
*   We then set the pointer graphics with pointers("pointers.png").
*   And finally, we create a room! The "room" command is quite complex and accepts lots of options. But for this tutorial, we will just look at the first 4 arguments: room name, room tmx file, x and y. Here x and y are the position of the top-left corner of the room (in tiles). If all rooms are the same size, and are the size of the screen, then this should be 0, 0. But if you have any room that is smaller, you might want to use this to place it in the approprate place in the screen.

Let us see the screen configuration commands in a bit more detail. The screen of games authored with the PAKET compiler is divided into 3 main areas: text, game and gui (as shown in the figure below)

<img width="640" alt="screen" src="https://github.com/user-attachments/assets/8ea1f64a-a4f0-4ada-a0cb-0b1456c7a67f" style="image-rendering: pixelated" alt="No aliasing image"/>

This is achieved with the following commands:

    
    text-area(1, 0, 14, 5)
    game-area(2, 6, 12, 11)
    gui(1, 18, "gui-14.png")
          

Let us describe them one by one:

*   text-area(x, y, w, h): this defines the dimensions of the text area at the top of the screen (x, y of the top corner, and then width and height). The units are in "tiles" (a "tile" is 8x8 pixels in Asmtrad CPC, and 16x8 pixels in MSX). So, the whole screen is 16 tiles in width.
*   game-area(x, y, w, h): this defines the dimensions of the game area. Notice that the width and height you specify here also determines the maximum dimensions of the rooms you create in the game. The game area must be below the text area.
*   gui(x, y, image-filename): this defines the position of the gui. You have to specify the x, y coordinates (in tiles), and then the dimensions are determined by the image you specify.

Again, notice that each tile is 8 pixels wide in Amstrad, but 16 pixels wide in MSX (to compensate for hte 2x1 pixel aspect ratio in Amstrad, and make tiles the same size in all platforms). The maximum width of text/game/gui determine the screen width. The advantage of having a screen width lower than 16, is that in some platforms, e.g. in Amstrad, making the screen narrower frees up video memory that can be used for other things. The coordinates and dimensions you specify above must satisfy certain constraints, that you can read about in the engine documentation. But for now, let's move on!  
  
And that's it, we have everything we need to create our first "game"! Time to compile it!  
  

Step 4: Compiling your Game.
============================

The final step is to compile your game. For this, you will actually need the PAKET compiler as a jar file. If you do not have it, you can run the `build.sh` file in the root directory of this repository. After a few seconds, you should see a directory called `target` being created, with a file called `PAKET.jar` in it. If you got that, you have the PAKET compiler ready to use!

Now, assuming that you have the PAKET.jar built, and that you are going to compile the tutorial from the files we provide in this repository. Open a command line terminal, navigate to the `examples/tutorials/tutorial1-hello-world` folder in this repo, and type this for compiling for CPC:

`java -jar ../../../target/PAKET.jar cpc/game.pak cpc en cpc/built`
  
Or this for compiling for MSX:  

`java -jar ../../../target/PAKET.jar msx/game.pak msx en msx/built`

The commands above are also already there in the tutorial files (see the `build-cpc.sh` and `build-msx.sh` scripts we provide). If you created the tutorial files from scratch in your own folder, you will have to just adjust the commands above to refer to the files in the folders where you placed them.

In any case, after compiling, you will see that the PAKET compiler spits out a lot of things (that you can ignore for now, and if you don't want to see them, you can add the -quiet flag to the call, or if you want to see less, you can add -diggest). Also, as a result, the game will have been built in the "tutorial1-hello-world/cpc/build" or "tutorial1-hello-world/msx/build" folders, where you will find .cdt/.dsk files for CPC and .rom for MSX. You will also find lots of other things, such as symbol files and an .html of the resulting game assembler code, in case you want to inspect it, and a full "src" folder with the source code and data files that the compiler generated to build your game. Basically, the PAKET compiler works by first instantiating a set of assembler file patterns based on the .pak files and data, and then compiling them as if they were a regular game programmed in assembler. The result is then packaged as a .cdt/.dsk/.rom file that can be loaded in an emulator or real hardware, but all the intermediate steps are saved in the built folder for inspection. We will explore more of those files in later tutorials.  

For now, feel free to launch your game in an emulator or real hardware and enjoy your first PAKET Engine "game"!
