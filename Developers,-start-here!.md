# TASmod
I'm sure you already know what TASmod does, but I'll explain it from a more programmers perspective.

TASmod OG is a project that emulates the Keyboard and Mouse from LWJGL. To make playback work consistently, is also 
patches all aspects of Randomness in Minecraft. (`Math.random()` and `new Random()` have been redirected). All the inputs are being recorded in Minecrafts reliable "runTick()" method and then stored in a .tas file.

## Virtual Keyboard and Virtual Mouse
The original [Keyboard and Mouse](http://legacy.lwjgl.org/javadoc.html) classes have the following methods:
- getEventCharacter()
- getEventKey()
- getEventKeyState()
- isKeyDown() / isButtonDown()
- next()

I'll go through them in detail, but first of all you have to know how the Keyboard works. Whenever something happens it gets stored as a [Key Event](https://github.com/MCPfannkuchenYT/TASmod-1.0-OG/blob/e4dc79ebec178a28a585936df0c833f1d0ce92c0/TASmod%20OG%20Light/src/main/java/net/tasmod/virtual/VirtualKeyboard.java#L22) and then appended to a list of key events.

So whenever I run `next()` it picks the next event of that list. Then you can access the data of that packet by using the first three getEvent.. methods.
The Recording process works like this: Every time next() is being called, it creates a new empty Key Event that gets filled up, whenever the Minecraft Code needs a variable from it. We catch the event from (aka listen) LWJGL and store it in the Key Event. Once that is done and the next next() gets called, we append it to our tick. Then after every tick we clear the File and store it in a File.
## Hacked Randomness
The Minecraft Code uses 2 different randomness sources, that we effectively re-seed with a new seed, that refreshes every tick.
#### 1) `Math.random()`
Math is a class from java itself, which uses a single random instance from an inner class. Using [Reflection](https://github.com/MCPfannkuchenYT/TASmod-1.0-OG/blob/e4dc79ebec178a28a585936df0c833f1d0ce92c0/TASmod%20OG%20Light/src/main/java/net/tasmod/Utils.java#L82) and all java versions below 16, we can redirect that to our Random Modification.
#### 2) `new Random`
Every Random instance uses it's own seed, if one is not seeded, it gets a *random* one (aka. current time). We can just redirect every single one, that does not get seeded. [Documented here](https://docs.google.com/spreadsheets/d/1yIft6wuO5vw1kPnZ0aMmZanYvXIUqSDzZnE7UQTeXNE/edit#gid=0).

## Applying the 2 things above - ASM
*Disclaimer: I have never used ASM before, so if anything was done wrong, please PR it*.
Using a small list of classes with all the `new Random` or `Keyboard/Mouse` calls, I just redirect them to a perfect recreation (VirtualKeyboard, VirtualMouse, SimpleRandomMod)

## TASmod Full vs TASmod Light
The TASmod Full contains all tools to create TASes, such as Tickrate Changer, the recorder and savestates. To have a version with the least changes I split it into Full and Light. The Light project contains the barebones to replay a TAS File. 

## A word about Frames and Ticks
One of the biggest desyncs were the two different game loops. One runs variable at every frame and one runs every tick. This causes huuuge problems like the world generating differently every time, more on that later.
#### Camera
The First big problem is that the camera movement is frame based, which was easily fixable, by just moving the Code 1:1 over to the tick() method. This would essentially just be the same as capping the framerate at 20. For the Full versions I have implemented a seperate Camera, to make TASing easier. *This is just a Tool though*. 
#### Chunkloading
Whenever a Chunk is being rendered that doesn't exist yet, it will get generated from the render-loop. This causes some trees to appear at different locations, because non-generated chunks are treated empty, which then again makes it possible for a tree to spawn. It's a race which chunk is being rendered first. To fix this, we check from where a chunk generation was called, and then for the render cycle disable the generation and just return an empty chunk. This causes some chunks to appear empty and invisible, no change on gameplay so far found though.
#### RNG Madness
There is a single instance of Random available for the whole world drops. The Generation of the world is unaffected by that. *EXCEPT* for a single case, where a method called "setRandomSeed" which takes 3 integers, most likely X, Z and a UUID reseeds the World Instance making it impossible to have a "Random" seed. Since this method is used once, and for generating villages, we instead create a new local instance, for that one method. This might be a typo from Notch himself, who knows.
#### RNG Madness pt.2
The current random mod uses the current tick as seed (or a custom one). This causes a deadlock in 3 different places, where a loop loops as long as X - X != 0 (simplified). We can only fix this, by using the amount of calls as seed, which has been replaced in those 3 places. One of them is not accessable using ASM, listed in the patch file. This unfortunately can cause a desync when enchanting an item. OOF.

# if anyone reads this, pancake has either not finished or forgotten to update the wiki.