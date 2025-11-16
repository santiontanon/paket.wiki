# PAKET Engine Tutorial 3: The Player

This third tutorial will teach you how to add a player object to your game, that you can move around. You can find the full documentation of the PAKET engine [here](https://github.com/santiontanon/paket/wiki).
  
You can do this tutorial from scratch without any additional file, other than the PAKET engine jar file. But we have prepared data files ready for you so that you can just download them and compile the resulting game. You can find the files in the examples/tutorials folder.
  

Step 1: Preparing Graphics.
===========================

We will reuse the font, and GUI graphics from Tutorial 1 (although we will make the gui a bit wider, to use the whole width of the screen this time, just because), and draw the rest from scratch for this tutorial. In the last tutorial, we used the graphics from the CPC version for the tutorial, and this time we will use the graphics from the MSX version as examples, but we'll explain the differences in case you want to play with the CPC ones.  
  
**Step 1.1: Background tiles**: This time we want to draw a simple looking room. So, let's prepare a few tiles for it. We want the room background to look something like this (for example). Although, notice that there is no need to have any depth perspective in the room, that's up to your visual style.  

<img width="512" alt="room-example" src="https://github.com/user-attachments/assets/931b987f-8484-4834-91b8-08362e356586" />
  
In order to get a room like that, we could author a set of tiles like this, assuming an MSX target:  
  
<img width="512" alt="bg-tiles" src="https://github.com/user-attachments/assets/0e20b8e6-f833-4f8a-bce7-004adfe26a10" />
  
Again, remember that the tiles used by the PAKET engine for MSX are of 16x8 pixels in size, to match those used in the CPC version (which are 8x8, but with an aspect ratio of 2x1 since we used the Amstrad Mode 0).  
  
**Step 1.2: Objects**: For this tutorial, we will add some chairs, a desk (which will have a drawer that we can open), and a door. So, let's author all those object graphics. This time we will just put them all in the same png file for convenience. But that's up to you.  
  
<img width="320" alt="objects" src="https://github.com/user-attachments/assets/88b9be71-aef7-405f-a8c4-4e4d53e70178" />

When authoring graphics for a CPC target, we do not need to worry about color clash, as the Amstrad CPC mode 0 used by the game, allows setting each pixel to an arbitrary color (using a 16 color palette), but when authoring MSX graphics, we must have color-clash in mind. Objects in the MSX platform are drawn using MSX VDP tiles, and have the constraint that you can only use 2 colors in each block of 8x1 pixels (since we use MSX Screen 2). Moreover, when you place the objects in the room, the **final result** of drawing all the objects on the room together with the background tiles must satisfy this color clash restrictions. So, be very careful about this. It might be tricky to use color in MSX. In the objects above, notice that we worked around that by making the door a suare object of 24x24 pixels, and hence it will use whole tiles (and we don't need to worry about the room background tiles). And for the furniture, we used only transparent + 1 color in each row, or black + 1 color. Since the background tiles we authored have only 1 color per line (except the edges of the room), if we place objects away from those edges, we should be fine.  
  
**Step 1.3: Items**: We will just use one item for this tutorial (a key), and we can reuse the key graphic from tutorial 2.  
  
<img width="64" alt="items" src="https://github.com/user-attachments/assets/83877acb-23d9-4f5b-9e55-4bcfbc9468e8" />

**Step 1.4: Player**: Let's draw the player. For the player, we will want to author some walking animations. We need to draw animations for walking left, right, up and down. And also, we need some idle frames, for when the character is not moving (a couple more details on this below). For the player, we do not need to worry that much about colors even in MSX, as we use sprites for the player, which do not have color clash. Just be mindful and do not use too many colors, as each different color requires a different sprite, and too many sprites might make the game slow (or might even be impossible to display, as the MSX has a limitation of at most 4 sprites per line). Also, have in mind that the game pointer is a sprite as well (some times using up to 2 colors). So, do not use too many colors in the player. The engine tries to be a bit smart placing the sprites (e.g., notice that the hair color used in our player is only used in the top part, and the white and purple in the bottom, and hence the engine can offset the sprites, so that they are not all in the same line, but still do not push this too far).  
  
<img width="256" alt="player-16x16" src="https://github.com/user-attachments/assets/b88ad329-9bf6-4111-9685-cd103cb1029c" />
  
For this example we used 2 animation frames for the up/down animations, and 4 frames for the left/right animations (reusing one of the idle frames). While there is no limit on the number of frames you can use for other types of objects in the game, walking animations can only have 1, 2 or 4 frames (since they need to be synced with the walking speed).  


Step 2: Preparing a Room.
=========================

As we saw in tutorials 1 and 2, we author rooms using Tiled. This time, we will use all 3 layers for the room that the PAKET engine supports. But let's start step by step:  

*   First, create a layer called "background" of size 16x11 tiles, and create a background that looks like the one shown above using the tileset we created.
*   Now, add an object layer called "objects", and add some objects. Specifically, let's add these:
    
    *   A player object of size 16x16, place it around the floor (make it's y coordinate = 64 for now).. Set it's name to "player", and add 3 custom properties: depth=80, direction=left and state=idle. You can set any y coordinate you want, but just make sure that "depth = y + player height" (more on "depth" below).
    *   Add an object of size 24x24, place it in the back wall, and call it "door". Set depth=64, direction=down, and state=closed.
    *   Add an object of size 32x12, call it "desk", set it at y=56, for example, and set depth = 68, direction=down, state=closed. Again depth = y + object height.
    *   Create one or more objects of size 16x16, and call them "chair", setting their depth accordingly, and direction=left, state=idle.
    
    The result should look something like this in Tiled:  
    
<img width="516" alt="room-example2" src="https://github.com/user-attachments/assets/717a1ae6-1f84-48ac-8d1b-41999d02d2c7" />

    
*   Finally, since we have a player now, we want to set which areas of the room are walkable, and which are collisions. To do that, let's create a new tile layer called "collision". Open your graphics authoring tool again, and create a small tile set of tiles that are black and white and that will be used to define the collision shape. White will mean collision and black will mean walkable. Collision is not at pixel-level precision but at 4x4 pixel blocks in MSX and at 2x4 pixel blocks in Amstrad. So, no need to draw your tiles with more precision than that. For example, your collision layer could look like this:
  
<img width="511" alt="room-example3" src="https://github.com/user-attachments/assets/356e80bb-bc77-4b09-be12-8335d2e81515" />

Save your room in tiled as .tmx format and it's now almost ready to be used in the game! Just one more detail. In TILED (at lest the version available when creating this tutorial), it's a bit hard to edit the objet IDs once created, but IDs are very important for the PAKET engine, as that's the way to identify them in your game scripts. So, I suggest closing TILED now and opening the .tmx file in a text editor to change the object IDs. The player should always have ID = 63 (whatever object you set with ID = 63 in a room will be considered as the player object). Then set the other objects to have IDs lower than that (IDs must be between 1 - 62 for non-player objects). For the code we will show below, we will assume the door has ID = 1, and the desk ID = 4.  
  
A few more details on "depth": "depth" is the value that is used to "sort" the objects when drawn on the screen. Objects with a larger depth are drawn on top of objects with a lower depth. The easiest way to use "depth" is just to set "depth=y + object\_height", which results in objects sorted by their lowest coordinate. However, sometimes you might want to sort objects differently in a room, which is why the PAKET engine lets you freely set depths for each object. When the player character moves, it's depth changes accordingly adding +1/-1 to its depth as its y coordinate changes. Also, "depth" is used as the target "y" coordinate to walk to when you request the player to go to an object to perform an action.  


Step 3: Writing the Game Script.
================================

This time the game script is a bit longer (we will learn how to make this more manageable in future tutorials), but let's just see the whole script in one go, and we will explain the new elements below:  

    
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
    
    text-area(0, 0, 16, 5)
    game-area(0, 6, 16, 11)
    gui(0, 18, "gui-16.png")
    inventory(10, 1)
    pointers("pointers.png")
    
    
    # Items: ----------------
    item(item-key, "key", "A key."):
      image("items.png", 0, 0, 16, 16)
    
    
    # Objects: ----------------
    object("player", "me", "Look at me!"):
        state("idle", "down"):
            image("player-16x16.png", 0, 0, 16, 16)
        state("idle", "up"):
            image("player-16x16.png", 0, 16, 16, 32)
        state("idle", "left"):
            image("player-16x16.png", 0, 32, 16, 48)
        state("idle", "right"):
            image("player-16x16.png", 0, 48, 16, 64)
        state("walking-1", "down"):
            image("player-16x16.png", 16, 0, 32, 16)
        state("walking-2", "down"):
            image("player-16x16.png", 32, 0, 48, 16)
        state("walking-1", "up"):
            image("player-16x16.png", 16, 16, 32, 32)
        state("walking-2", "up"):
            image("player-16x16.png", 32, 16, 48, 32)
        state("walking-1", "left"):
            image("player-16x16.png", 0, 32, 16, 48)
        state("walking-2", "left"):
            image("player-16x16.png", 16, 32, 32, 48)
        state("walking-3", "left"):
            image("player-16x16.png", 32, 32, 48, 48)
        state("walking-4", "left"):
            image("player-16x16.png", 48, 32, 64, 48)
        state("walking-1", "right"):
            image("player-16x16.png", 0, 48, 16, 64)
        state("walking-2", "right"):
            image("player-16x16.png", 16, 48, 32, 64)
        state("walking-3", "right"):
            image("player-16x16.png", 32, 48, 48, 64)
        state("walking-4", "right"):
            image("player-16x16.png", 48, 48, 64, 64)
    
    object("door", "door", "A wooden door."):
        state("closed", "down"):
            image("objects.png", 0, 16, 24, 40)
        state("open", "down"):
            image("objects.png", 32, 16, 56, 40)
    
    object("desk", "desk", "A wooden desk with a drawer."):
        state("closed", "down"):
            image("objects.png", 16, 0, 48, 12)
            collisionmask("00000000", 
                          "00000000",
                          "11111111")
        state("open", "down"):
            image("objects.png", 48, 0, 80, 12)
            collisionmask("00000000",
                          "00000000",
                          "11111111")
    
    object("chair", "chair", "A nice-looking chair."):
        state("idle", "left"):
            image("objects.png", 0, 0, 16, 16)
            collisionmask("0000",
                          "0000",
                          "0000",
                          "1111")
    
    
    # Rooms: ----------------
    room("tutorial", "room16.tmx", 0, 0):
        repeating-rule use-object(4) && variable-eq(desk-state, 0):
            change-object-state(4, "open")
            message("You open the drawer.")
            set-variable(desk-state, 1)
    
        repeating-rule use-object(4) && variable-eq(desk-state, 1):
            change-object-state(4, "closed")
            message("You close the drawer.")
            set-variable(desk-state, 0)
    
        rule examine-object(4) && variable-eq(desk-state, 1) && variable-eq(key-found, 0):
            gain-item(item-key)
            message("You found a key!")
            set-variable(key-found, 1)
    
        rule use-item-with-object(item-key, 1):
            change-object-state(1, "open")
            message("The key opened the door!")
            lose-item(item-key)
    

  
Let us explain this code step by step, starting by the player object, which is the first new thing (see the previous tutorials for explanations on the code before that):  

*   The player is a regular object, so we will define it in the same way as any other object. In this case like: "object("player", "me", "Look at me!"):", which means that we have an object type called "player" (the name we will use in TILED), "me" is the text that will be shown when the pointer goes over it, and "Look at me!" is the text that will be shown if you examine this object.
*   The only special thing about the player is that you need to define the walking animations. For this, instead of defining regular animations, like we did before, you will create single frame animations for states called "walking-1", "walking-2", "walking-3" and "walking-4" (if the animation has 4 frames, the first 2 if it has 2 frames, and just the first if your player does not animate when walking).
*   A few more details about the player:
    *   By default, when not walking, the player will change to the state "idle" in the facing direction it last walked. But you can override this behavior. If you add this line of code anywhere in your .pak file: "player-stop-state("idle", "left")", that defines the state/direction your player will jump when not walking. So, you can make it always face the same direction when still (and avoid having to define still graphics for all directions, and also saving memory).
    *   In some games, being able to "select" the player is annoying, as the player usually gets in the way of selecting the objects that are right behind it. So, if you don't want your player to be selectable with the pointr (like if it was "transparent"), you can set "selection(none)" in all of the player states (you will have to set this for every state), and then you don't even need strings for the text to be used when examining the player, as it cannot happen, so you can define your player as object("player", "", ""):".
*   In the "desk" and "chair" object definitions, notice that there is a new thing called "collisionmask". You could ignore this and just set the collision mask for your room using the "background" layer you created in TILED, but if you want, you can use that to just set the collision mask for the background, and then define collision masks for each object (which will be added on top of the collision layer you define in TILED). The meaning of the "collisionmask" command is as follows. Take the dimensions of the graphic of an object in a given state: width \* height. "collisionmask" expects height/4 strings, and each string will be of length width/4 in MSX and with/2 in CPC. Each element in the string is a 0 (walkable) or a 1 (collision), and defines the collision mask of the object.
*   There is also a new scripting element we have used in this tutorial: variables!:
    *   The command "set-variable(variable-name, value)" changes the value of a variable (all variables are 8bit numerical variables, initialized to 0 unless otherwise initialized). You can initialize a variable to a different value with the "init-variable(variable-name, value)" command anywhere in your .pak file.
    *   The condition "variable-eq(variable-name, value)" checks if a variable has a given value or not.
*   Notice that we have used "&&" connectives in our rules to chain multiple conditions too. You can use "&&" and "||", but you cannot mix them (remember this runs on an 8bit computer, so the scripting language must compile to something simple).
*   Also, notice that some rules are "repeating-rule" and some are "rule". Those defined as "rule" will only trigger once (they can be re-triggered if you leave a room and come back to it), and those defined as "repeating-rule" can be triggered multiple times.

And that's it. Remember you can check Tutorial 1 for how to compile your game and try it out!  
  
**Step 3.1: Pathfinding**: the little game looks ok, but notice that there is one annmyuing thing: Move your character to the to-left part of the screen and then from there ask it to examine the door. You will see that it gets stuck in the desk, since it only moves in a straight line. To solve this problem, we can add "pathfinding". Let us see how.  
  
The easiest way to turn pathfinding on is adding this line anywherw in your script (for example in the code above you could add it after the "pointers("pointers.png")" command):

    
    pathfinding(on-click)
          

This will turn on pathfinding (add it, and try it out). You will see that the player does not get stuck now.  
  
There are several things you can configure in the pathfinding command, specifically, you can pass several options:  

*   off: deactivates pathfinding (default).
*   on-click: activates pathfinding, and calls it each time the player clicks something, and the player needs to move.
*   on-collision: activates pathfinding, but calls it only when the player collides with an object before reaching the goal.
*   stop-early: stops 1 tile early in the X axis when moving in the game. This is useful in some games to prevent the player from blocking the object you want to interact with after going to the object for examining it.
*   do-not-stop-early: the player will just go to the destination without stoping early (default).
*   max-path-length:NUMBER: sets the maximum length of paths. By default, this is 32. But if your rooms might result in very windy paths, you might want to set this to a higher number. The buffer necessary for the path uses 2 \* NUMBER bytes. So, do not make this too large. You will know that 32 is too low for your game if you notice that no path is found when there should be one.

Of course, off/on-click/on-collision are mutually exclusive, and stop-early/do-not-stop-early are also mutually exclusive. But you could configure it something like this, for example:

    
    pathfinding(on-collision, stop-early, max-path-length:40)
          

Play around with the different options until you get the feel that you want! Perhaps "on-click" might feel the most intuitive, however, remember that pathfinding running on an 8bit computer might be a bit slow, so, "on-click" might introduce a perceptible "pause" in the player movement every time you click that might not feel nice. So, often "on-collision" feels better. But experiment with the different settings and choose what works best for your game.  
  
**Step 3.2: Player Scaling (CPC-only feature)**: if your room as perspective, sometimes you want objects to be further to be drawn smaller than those in the foreground. Hence, when the player moves further, it should be displayed smaller. The CPC version of the PAKET engine supports automatic player scaling (up to some degree), via the "player-scaling-thresholds" statement. For example, if you add this to your game.pak file:  

    
    player-scaling-thresholds(66, 75, 84)
    

This defines three thresholds: when the player's bottom y coordinate is smaller than 66, the player will be drawn at 75% scale, if it's between 66 and 75, it'll be drawn at 87.5%, between 75 and 84 at 100%, and above 84 it'll be drawn at 112.5%. This setting affets ALL the rooms in the game, so, it's quite limited currently, but it can be useful if it fits your game.  
  
**Step 3.3: Item Messages**: let us take the chance to explain one more thing about items. By default, if you use an item with another item/object and there is no rule for that event, by default, the engine will display a default message (which we defined above as "I can't use that!") . However, we might want to have special messages for specific items. We can define a "default-use-message" for each item like this:

    
    # Items: ----------------
    item(item-key, "key", "A key."):
      image("items.png", 0, 0, 16, 16)
      default-use-message("It does not fit here.")
    

  
Now, if you try to use the key with an object that is not the door, it'll say "It does not fit here".  
  
That's it for this tutorial. If there is anything that you did not undestand, please check previous tutorials, or the engine reference documentation.