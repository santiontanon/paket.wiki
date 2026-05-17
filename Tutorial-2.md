# PAKET Engine Tutorial 2: Objects


This second tutorial will teach you how to add objects that you can interact with. You can find the full documentation of the PAKET engine [here](https://github.com/santiontanon/paket/wiki).  
  
You can do this tutorial from scratch without any additional file, other than the PAKET engine jar file. But we have prepared data files ready for you so that you can just download them and compile the resulting game. You can find the files in the examples/tutorials folder.


Step 1: Item and Object Graphics.
=================================

We will reuse the font, GUI and tile graphics from Tutorial 1, but we will need to draw item and object graphics for this one. Let us start by explaining the difference between some different concepts we will use in this tutorial:

*   **Tiles**: as you might have seen in Tutorial 1, the background of a room was made of "tiles": blocks of 8x8 pixels Amstrad CPC or 16x8 pixels in MSX. Those can then be composed in TILED to make the background of a room. Tiles are used for room backgrounds, and cannot be interacted with. So, use them for any decorations that do not affect the gameplay.
*   **Objects**: most rooms in your game will have objects that you can interact with (examine them, pick them up, use them, etc.). These are "objects". Object graphics are drawn separately, and, different from tiles, can be of an arbitrary size.
*   **Items**: items are the things you can pick up. For example, a key that you pick up to then open a door. The difference between an "object" and an "item" is that "objects" are drawn in the room area, and "items" are drawn in the inventory area. If you want to add a key to your game that you can pick up. You will have to define an object to represent that key in the room, and then an item to represent that key in your inventory.

Let's then start by drawing the items. For this tutorial, we will have 3 items: two "half-keys" that then you can combine into a "full key" to open a door. Let's draw those 3 items, for example like this (example for Amstrad CPC):

<img width="192" alt="items" src="https://github.com/user-attachments/assets/f3bde146-f55e-402a-9e79-ad7281a3c207" style="image-rendering: pixelated"/>
  
When drawing items for Amstrad CPC, each item must be 8x12 pixels in size, and in MSX, they will be 16x16 pixels in size.  
  
Let's now draw the object graphics. We will use 3 objects in this tutorial: the two half-keys, that you will pick up (we don't need an object for the full-key, as that one will never appear in the room, as you will see), and then a door. Each object can be in multiple states (e.g., the door can be open or closed), and in each state we can assign a different graphic (or even an animation). So, let's draw the following graphics:

*   Half key 1: objects can be of an arbitrary size, but let's draw the keys in a small size. For example, we can draw one like this (example for Amstrad CPC):
    
<img width="32" alt="half-key1" src="https://github.com/user-attachments/assets/30c1341d-d1e7-4086-8925-507beadba8c2" style="image-rendering: pixelated"/>
      
    One thing to have in mind is that, since objects will be drawn in the room on top of other things, you might want to use transparent pixels around the object, whereas that does not matter for items, since they are drawn on their own in the inventory.
*   Half key 2: let's draw it to look different from the first half key:
    
<img width="32" alt="half-key2" src="https://github.com/user-attachments/assets/bfe7a2e7-903d-4bff-9ac1-b4545927e914" style="image-rendering: pixelated"/>
    
*   Closed door: For the door, let's make it a bit bigger, like this:
    
<img width="48" alt="door-closed" src="https://github.com/user-attachments/assets/ab3e3bc6-079f-4f62-8a86-3d18cc01aa6a" style="image-rendering: pixelated"/>
    
*   Open door: For the open door, just as an example, let's create an animation. So, we will draw two frames, one with the door half open, and one with the door completely open:
    
<img width="48" alt="door-midway" src="https://github.com/user-attachments/assets/b2c610fe-01f4-44ea-80fc-999a49e68b99" />, 
<img width="48" alt="door-open" src="https://github.com/user-attachments/assets/76817893-7cd1-462f-8aaf-babfd03447ae" />


Step 2: Adding Objects to the Room.
===================================

Let's start from the room we created in Tutorial 1. Make a copy of that room, and open it in TILED. Now create an object layer, and call it "objects". Add 3 objects to this layer, two for the two half keys, and one for the door. Just make sure of the following things:

*   Objects are rectangular.
*   Each object should match the size of the graphic you created, e.g. half-keys will be 8x8 pixels in Amstrad CPC if you use the graphic examples above.
*   Pay special attention to the object names: name the objects "half-key1", "half-key2" and "door". These will correspond to "object types" that we will define below.
*   Add a custom property to the door object. Call it "state", and set it's value to "closed".
*   Also, pay close attention to the IDs that TILED assigns to your objects. If you define a custom property called "ID", the PAKET compiler will use this property instead. But if it does not exist, it will default to the IDs assigned by TILED itself.

  
Step 3: Creating the Game Script.
=================================

**Step 3.1**. This time the .pak file will look a bit more complex than in Tutorial 1. Create an empty text file, call it something like "game.pak" (although you can call it whatever you want), and write this into it:  

    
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
    inventory(10, 1)
    pointers("pointers.png")
    

**Step 3.2**. So far, so good. We have just added some of the basic things we saw form Tutorial 1. Let us now start to add some of the new content. We will start with the "items". Add the following code to your file:  

    
    # Items: ----------------
    item(item-half-key1, "half key", "The top half of a key."):
      image("items.png", 0, 0, 16, 16)
    
    item(item-half-key2, "half key", "The bottom half of a key."):
      image("items.png", 16, 0, 32, 16)
    
    item(item-full-key, "key", "A key."):
      image("items.png", 32, 0, 48, 16)
    

The code above defines the 3 items we will use in this Tutorial. As you can see, for each item, we define a few things:

*   First, we define the item identifier, name and description with item(identifier, name, description). The identifier is the way you will refer to this item in the game code. The name is the text that the game will render when your pointer hovers over the item, and the description is the text that will be displayed if the player examines the item.
*   Then, the line image(file, x1, y1, x2, y2) defines the graphic by specifying a graphic file, and a box where the graphic will be found. The x1, y1, x2 and y2 coordinates are optional, and if the file contains a single item of the correct size, they can be dropped.

**Step 3.3**. Once we have the items defined, let's define their behavior. Add the following code to your file:

    
    use-item-with-item-symmetric(true)
    itemRules:
        rule use-item-with-item(item-half-key1, item-half-key2):
            message("Both halves of the key make for a whole key!")
            lose-item(item-half-key1)
            lose-item(item-half-key2)
            gain-item(item-full-key)
    

The first line defines the item interactions as symmetric. When we set this flag to true, it does not matter if the player uses item1 with item2, or item2 with item1, the rule will have the same ffect. The default is for this to be false though.  
After that, the "itemRules:" tag indicates that the set of rules to follow are rules between items. In this case, we define a single rule. Each rule has 3 parts:

*   The type of rule, in this case "rule" (see the engine reference to learn about the 4 types of rules: "rule", "repeating-rule", "on-room-load-rule", "on-room-start-rule", and when can they be used).
*   The trigger: this is a condition that when satisfied will make this rule execute. In the case of itemRules, the trigger must always start with a "use-item-with-item(item1, item2)" or an "examine-item(item)" condition, but can have additional conditions, although we will not cover those in this tutorial.
*   The body of the rule: this is a small script that will be executed when the condition in the trigger is satisfied. In this case, we defined a rule that is triggered when using one half-key with the other, and the effect is that the two half-keys will disappear from the inventory ("lose-item"), and the player will gain the full key ("gain-item"). Also, we added a text message with "message" go with this action, for clarity. Rule bodies can be quite complex, and include conditionals, calls to other scripts, etc. But for this tutorial, we will keep things simple.

**Step 3.4**. The next thing will be to define our objects with the following code:

    
    # Objects: ----------------
    object("half-key1", "half key", "The top half of a key."):
      state("idle", "front"):
        image("objects/half-key1.png")
        selection(box)
    
    object("half-key2", "half key", "The bottom half of a key."):
      state("idle", "front"):
        image("objects/half-key2.png")
        selection(box)
    
    object("door", "door", "A wooden door."):
      state("open", "front"):
        animation(10,  0,0,1,2,2,1):
          image("objects/door-closed.png")
          image("objects/door-midway.png")
          image("objects/door-open.png")
    
      state("closed", "front"):
       image("objects/door-closed.png")
    

The code above defines three "object types". Once we create an object type, we can add objects of that type to our TILED rooms (as we already did above). If you remember, we created three objects with names: half-key1, half-key2, and door. So, now we need to define the corresponding objects types. An object type definition can be quite complex, including rules and other elements. But for this tutorial, we will just define very simple objects. Let us explain what the definitions above do:

*   The "object(type-identifier, name, description)" defines an object type with a given "type-identifier" (the name we need to use in TILED), a "name" (the text that the engine will display when the pointer hovers over this object) and a "description" (the text that the engine will display when the player examines this object).
*   Followed an object-type definition tag, the engine expects you to define a set of states the the object can be in. In this case, the half-keys only have one state, "idle" (which is the default state). A state is defined by the command "state(state, direction)", where the "state" can be idle, open, closed, and a few others (see the engine reference for a full liss), and direction is "left", "right", "front" or "back", since objects might turn different directions, e.g. the player character.
*   Below each state definition we need to define either an image or an animation, and then the selection type. The seleciton type has to be "pixel" (the default if you don't specify this), "box" or "none". "pixel" means that you need to put the pointer over a non-transparent pixel of thie object to select it. "box" means that it is enough to make th epointer hover over the whole bounding box of the object to select it, and "none" means that this object cannot be interacted with.
*   If there is no animation, it is enough with specifying the image with "image(path)".
*   If we want to specify an animation, we specify it with the command "animation(tempo, frame1, frame2, ..., framen)", where "tempo" is the amount of time (in game frames) in between each frame in the animation, and after that you specify the sequence of frames of the animation. After the animation tag, the engine expects you to define as many "image(path)" commands as different frames you have specified in the animation. In the example above, we created an animation that constantly opens and closes the door, making the closed frame (0), and the open frame (1), last double the amount of time as the intermediate frame.

**Step 3.5**. And finally, we will create the room. Ths time, the room will have a set of rules, unlike in Tutorial 1. Use the following code:

    
    # Rooms: ----------------
    room("tutorial", "room12.tmx", 1, 0):
        rule pickup-object(32):
            gain-item(item-half-key1)
            remove-object(32)
    
        rule pickup-object(33):
            gain-item(item-half-key2)
            remove-object(33)
    
        rule use-item-with-object(item-full-key,34):
            lose-item(item-full-key)
            change-object-state(34, "open")
            message("The key opened the door!")  
    

This defines a single room called "tutorial" using the .tmx file you created above (assuming we called it "room12.tmx"), and that will be rendered at tile coordinates 1, 0.  
After that, it defines 3 rules:

*   A first rule that is triggered when the player issues the pick-up action over object with ID 32 (replace that ID with the ID you gave to the first half key in TILED). The result of this rule is to gain the item "item-hald-key1" in the inventory, and also to make the object 32 disappear from the room. So, the effect is that it'll look like if the player picked that item up.
*   The second rule is the same, but for the second half-key.
*   Finally, the last rule specifies that if the player uses the full key with the door (object with ID 34), the full-key will disappear from th einventory, the door will change to the state "open", and a text message will be shown to the player.

  
And that's it. Check Tutorial 1 for how to compile your game, and try it out! Also, this time we hadded a bit more code, but hopefully it's not too much. If there is anything that you did not undestand, please check the engine reference documentation to learn more.