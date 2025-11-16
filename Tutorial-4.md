# PAKET Engine Tutorial 4: Multiple Rooms


This fourth tutorial will start looking into how to create games that have **multiple rooms**, and the details of maintaining the game state when changing rooms and managing color palettes across rooms. We will also take this chance to cover how to **save games**, how organize your codebase via **include** statements, and turning on **player zoom** for rooms that require it. You can find the full documentation of the PAKET engine [here](https://github.com/santiontanon/paket/wiki).
  
You can do this tutorial from scratch without any additional file, other than the PAKET engine jar file. But we have prepared data files ready for you so that you can just download them and compile the resulting game. You can find the files in the examples/tutorials folder.
  

Step 1: Adding a Second Room
============================

For doing this tutorial, we will take Tutorial 3 as a starting point. So, copy over all the files from Tutorial 3 and we will start modifying from there. For this tutorial we will use graphics/coordinates from the CPC version, but the MSX one would be equivalent (just multiply all x coordinates and widths by 2).  
  
**Step 1.1: graphics.** We will add two new objects to the set of objects we had. So, let's start by taking the objects.png file and adding them. Specifically, we will add a small 8x8 pixel item to pick up (for example a ruby), and a new type of door to add to the bottom of the screen, so that the player can exit rooms downwards). The final objects.png file would look like this:  
  
<img width="192" alt="objects" src="https://github.com/user-attachments/assets/0d6428a6-83a3-44a4-9269-a8d98793bb3c" />
  
Let us also add the ruby to the items.png file. The items.png file will look like this now:  

<img width="64" alt="items" src="https://github.com/user-attachments/assets/1c407abe-1a12-41bc-818c-86f216767f85" />


**Step 1.2: object definitions.** Let us add an item definition for our new ruby by adding this to the section where we defined items:  

    
    item(item-ruby, "ruby", "Wow! Look at this ruby!"):
        image("items.png", 8, 0, 16, 12)
    

  
We will now modify the definition of the door object we had in Tutorial 3, to have the door in the "exit" state insted of the "open" state when it is open. This is because objects that are in the "exit" state, make the pointer automatically switch to the "exit through" verb, which we can use to move to another room (notice that we could move to another room with any verb, as all we need to do is define an appropriate rule, but it is visually intuitive that the pointer turns into the "exit through" verb in the objects that we can use to change rooms). So, the new version would look like this:  

    
    object("door", "door", "A wooden door."):
        state("closed", "down"):
            image("objects.png", 0, 16, 12, 40)
        state("exit", "down"):
            image("objects.png", 16, 16, 28, 40)
    

  
Then we will add a new door object for the new door type we drew above (we could add this as a new state of the "door" object above, too, up to you)):  

    
    object("door-bottom", "door", "A wooden door."):
        state("exit", "up"):
            image("objects.png", 32, 36, 44, 40)
    

  
And finally, we create an object for the ruby (recall the difference between objects and items, check Tutorial 2 if you need a refresher on that):  

    
    object("ruby", "ruby", "Wow! Look at this ruby!"):
        state("idle", "down"):
            image("objects.png", 32, 16, 40, 24)
    

  
**Step 1.3: TILED rooms.** Let us reuse the room that we created for Tutorial 3, but rename the file from room16.tmx (called like that since it was 16 tiles in width) to room1.tmx (so that we can create a second one and call it room2.tmx). Room filenames can be arbitrary, and it's up to you to organize those names however makes sense to you.  
Let's then start a second room room2.tmx, and similarly as with the first room, add a "background" and "collision" tile layers, and an "objects" object layer. Add the player object (remember it must have ID 63), and add the new door at the bottom and the ruby. You must add the player object to all the rooms where there will be a player (it does not matter where you place the player in any but the very first room, as long as there is a player there).  
For all objects make sure you add the "depth" field (remember that as a rule of thumb it should have the value "object y + object height"), and also "state" and "direction", with the corresponding values. For the ruby, we will have state "idle" and direction "down" (as that's the only state we defined above), and for the door, we will have it in state "exit" and direcion "up". The room should look like this (the screenshot below had the collision layer hidden):  
  
<img width="384" alt="room2-example" src="https://github.com/user-attachments/assets/9bc0099f-ceae-40e8-897f-5cf628970cad" />
  
In the example above, we made the room of 12 by 9 tiles in dimensions (just to show that rooms can have different sizes). Check Tutorial 3 if you need a reminder of how to create a room, how to define the collision layer, etc.  
  
**Step 1.4: room definitions.** Let us now update the room definitions, since we renamed the first room tmx file, and since we change the door object a bit. The new definition of the first room should look like this now:  

    
    room("bigroom", "room1.tmx", 0, 0):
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
    
        rule use-item-with-object(item-key, 5):
            change-object-state(5, "exit")
            message("The key opened the door!")
            lose-item(item-key)
    
        rule exit-through-object(5):
            go-to-room("smallroom", 44, 68)
          

  
Notice that we have changed the rule that opens the door, to make the door change the to the "exit" state, and we have added a final new rule to change rooms using the "exit-through-object(object-id)" condition. To change rooms, we have used the "go-to-room(room, x, y)" script, where you need to specify the target room we will go to, and the target x, y coordinates that the player should spawn on (the "y" coordinate you specify here corresponds to where the feet of the player will be).  
  
Finally, let's define the second room:

    
    room("smallroom", "room2.tmx", 2, 1):
        rule exit-through-object(1):
            go-to-room("bigroom", 68, 68)
    
        rule pickup-object(2):
            gain-item(item-ruby)
            remove-object(2)    
    

  
Notice that since the second room was a bit smaller, we have made it render at coordinates "2, 1" (to center it), but that's up to you, as it's a design choice. Then, we just added two rules: one for going back to the first room via the door (which we assigned ID 1 in TILED), and one for picking up the ruby (which we assigned ID 2 in TILED).  
  
And that's it, we should have a second room now! Build and try the game now. You will see that you can now move between the rooms, and pick up the ruby. However, you will notice a few problems: when you go back to the first room, the door is closed again, and we cannot go back again! And since the key was consumed when opening the door, we are stuck. Also, even if you could go to the other room, you will notice that the ruby would reappear on the floor even if we had taken it! Another detail is that the state of the desk drawer would not be maintained when changing rooms (if you leave the room with the drawer open, and come back, it'll be closed again!). Let us solve that!


Step 2: Maintaining State Across Rooms
======================================

There are several ways that the PAKET engine allows you to maintain state across different rooms. The simplest one is the use of game variables. For example, if you recall, we used a variable called "desk-state" that would have a 0 if the desk was closed and a 1 if the desk was open. Those variables are not reset when changing rooms, so, we can use that variable to ensure that the drawer shows open when entering the room if "desk-state == 1". To do so, we will make use of a type of rule called "on-room-load-rule". An "on-room-load-rule" is checked immediately after a room is loaded, and before the room is drawn for the first time. For the case of the desk, we can add this rule to our first room:  

    
        on-room-load-rule variable-eq(desk-state, 1):
            change-object-state(4, "open")
    

  
And that would do it for the desk! There is another type of rule called "on-room-start-rule" which are checked after a room is drawn for the first time, and is useful for events that must happen when you enter a room (e.g., make your character walk somewhere automatically, say something, etc.).  
  
We could also use variables for maintaining the door and ruby state, but for those two cases, the PAKET engine offers a bit of sintactic sugar to make this easier. For those two cases, we will use "persistent-rules". A "persistent-rule" is a rule that has part of its effect that has a "permanent effect", i.e., an effect that does not change even of you leave or re-enter the room (underneath the hood, the engine is actually creating a variable and an on-room-load-rule, exactly the same as we did with the desk, but it does it automatically, and we don't need to worry about it). We will change the rule to open the door to this:  

    
        persistent-rule use-item-with-object(item-key, 5):
            message("The key opened the door!")
            lose-item(item-key)
        persistent-rule-effect:
            change-object-state(5, "exit")
    
  
And the rule to pick up the ruby to this:  

    
        persistent-rule pickup-object(2):
            gain-item(item-ruby)
        persistent-rule-effect:
            remove-object(2)
    

All the scripts we write before "persistent-rule-effect:" will be executed just once, and everything that is written after "persistent-rule-effect:" will be permanent. You can recompile your game again and try it, you will see that now everything works as expected!  
  

Step 3: Final Touches
=====================

Let us now discuss a few details and improvements of your game that can come in handy.  
  
**Step 3.1: include statements**: the first one is that you might have noticed that the source code int he game.pak file is starting to grow, and can quickly get out of hand when the number the rooms grows. To address that, you can split your source file into multiple files, and then include the different parts in your main file via "include" statements. For example, you could copy all of your item definitions in a file called "items.pak", all your object definitions in "objects.pak" and all your room definitions in "rooms.pak", and then your main game.pak file would look like this:

    
    # Tutorial 4: multiple rooms!
    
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
    pathfinding(on-click, stop-early)
    
    
    include("items.pak")
    include("objects.pak")
    include("rooms.pak")
    

You can also get all of those global definitions (language, font, built-in texts, etc.) into a "globals.pak" file, and keep your main "game.pak" very small. That's up to you.  
  
**Step 3.2: double click to exit**: If you recall classic point and click adventure games, many times you get stuck and spend a lot of time just wandering the game rooms trying things here and there, and 80% of the time is spent waiting for the player character to traverse a room going from place to place. This can get frustrating. So, the PAKET engine allows you to directly go to the next room by double clicking on an exit (if there is a path), which might make the game experience smoother. If you want to activate it, add this line to your "game.pak" file:  

    
    double-click-on-exit(true)
    

One detail to have in mind though, is that if you are using "on-click" pathfinding, this feature might be affected. The problem is that pathfinding takes a fraction of a second to execute, and if you "double click" too fast, and the second click comes before pathfinding has finished executing, it will not be registered. Hence, if you want to activate this feature, we recommend "on-collision" pathfinding. But play around with the options to see what feels best for your game.  
  
**Step 3.3: color palettes (Amstrad CPC-specific)**: even if the Amstrad CPC has a color palette of 27 colors, only 16 can be displayed at the same time. The PAKET engine uses one of those as "transparent", so, you only have 15 available to use for your game. When designing rooms, objects and items, be mindful that the set of colors you use for the items and GUI will have to be available in ALL the rooms of the game. The easiest solution is to select a palette of 15 colors, and stick to it throughout your game. But another option is to select a subset of colors for the GUI and items (and stick to ONLY those colors for ALL items of the game), and then allow each room to freely use the remaining colors. The PAKET engine will try to automatically, but it sometimes fails. So, you can always set the palette for each room manually. For example, when defining a room, you could do something like this:  

    
    room("myroom", "rooms/myroom.tmx", 0, 0, false):
        palette(0, 1, 3, 6, 13, 16, 26, 2, 11, 12, 15, 4, 25, 19, 23)
        rule exit-through-object(1):
            go-to-room("anotherroom", 64, 64)
    

**Step 3.4: Saving/restoring gmaes**: the PAKET engine allows the game state to be saved to disk, so that it can be restored later which is useful for long cames that cannot be completed in one sitting. By default, this feature is turned off (to save space), but it can be activated in the following way: First, define a script of what do you want to happen when the load/save game icon in the GUI is clicked, for example, it can look like this:  

    
    script("my-save-game-script"):
        start-dialogue("load-save-game")
    
    dialogue("load-save-game"):
        state 1:
            add-dialogue-option(exit, "- Cancel")
            add-dialogue-option(2, "- Save game")
            add-dialogue-option(3, "- Load game")
        state 2:
            scrolling-message-pause("Insert a non-write protected disk, and press space.")
            clear-text-area()
            save-game()
            if variable-eq(io-error,0):
                scrolling-message-pause("Game saved.")
            else:
                scrolling-message-pause("IO error.")
            endif
            goto-dialogue-state(exit)
        state 3:
            scrolling-message-pause("Insert save game disk, and press space.")
            clear-text-area()
            load-game()
            # If we are here, is that there was an error:
            scrolling-message-pause("IO error.")
            goto-dialogue-state(exit)
    

Then, assign this script to be what happens when you click that button like this:  

    
    load-save-game-script("my-save-game-script")
    

And that's it. Your game should support loading/saving! Depending on the platform you used. This might happen in different ways: saving to tape, disk or via a password system (see the documentation for which platforms support which savegame modes). If you want to use a password system (only supported in MSX for now), you will have to configure the messages you want displayed, with this command:


    load-save-game-mode(password,
          "Please note down this code:",
          "Enter a valid code to restore a previous game:",
          "Restore game", "Cancel", "Incorrect code!",
          # We deliverately leave "I", and "0" out to avoid confusions:
          "abcdefghijklmnopqrstuvwxyzABCDEFGHJKLMNOPQRSTUVWXYZ123456789,.-(")


Where we specify the different messages, and also the alphabet that can be used for the passwords (of length 16, 32 or 64 characters). Also, notice that with a password system, you might want to simplify the "load-save-game" script (see the example source code for an example).