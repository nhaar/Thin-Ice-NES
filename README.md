A port / demake of Thin Ice from Club Penguin for the NES.

# Playing

Downloads aren't available at the moment, you will have to build the game to get the ROM.

# Project Overview

This project is written in [NESFab](https://pubby.games/nesfab.html), a very useful compiler that makes it easy to setup a NES project without dealing with too much bothersome low level aspects.

There are also multiple different configurations, that tackle the NES limitations in different ways, as it's not possible to make a 1 to 1 version of Thin Ice.

Besides the vanilla functionalities, a timer is also included.

## Limitations

The NES has the following main limitations:

### Screen size

The NES screen is made of a 30x32 background, while the Thin Ice levels are a grid of 19x15 tiles. The levels do fit on that, however, the NES colors are only applied to a 2x2 tile area, which means that you would not be able to have all the tiles have their correct color if you were to do that. Furthermore, the tiles would be very tiny and have a very small resolution, while leaving most of the screen empty.

If you make each game tile take up 2x2 of space, then we have a slight issue: the width of 32 tiles is not enough for all the 38 tiles needed to draw the level. There are two ways to circumvent this, the first being to add scrolling and the second being to shrink the levels.

The NES supports multiple screens in its VRAM, with scrolling transporting between them for the player. This allows the levels to be ported perfectly, with the caveat that the player is not able to see all of it. Although this isn't a gameplay issue, it does hurt the game design on a "fundamental" level, Thin Ice is a puzzle game, and not being able to see all of the puzzle is counterintuitive to players seeing it for the first time. Therefore, had Thin Ice been developed to the NES, it would probably just have had smaller levels.

Because both these two offer different qualities to a NES port of Thin Ice, and neither is necessarily superior to the other, the project includes both approaches. It has a version with all levels ported 1 to 1, with scrolling implemented, and it has a version with custom designed alternatives that fit the narrower NES screen and that keep the overall rhythm of the game.

Another alternative would be to have a monochrome verion of the game, in which the original levels are ported with the reduced design to fit the screen. This is potentially something to be implemented later (this is how the first drafts of this project were, but it was discarded fairly early).


### Animations
Thin Ice also has too many animations. The way to implement an animation would be to either modify the background, or to use a sprite overlayed on top of the background. Most of the animations in the game can be handled through one of those ways, however, there is one specific type of animation that far exceeds what the NES can do: the water animation.

Each water tile is supposed to have an animation that shows the water wobbling around. This is however not possible to implement in the NES, as there would have to be over 800 tiles changing each frame. The maximum amount of sprites visible at a given time is 64, which allows fitting most other animations (the puffle, teleporters). Updating the background for that many tiles is also out of reach, in fact the game can only update a few tiles at once without having to stop rendering. As such, the water animation is dropped.

### Level Transition
In the original game, level transitions happen instantly, as the Flash Player is capable of redrawing the entire screen in the span of a frame. However, the NES is not quite capable of doing this. Since we have to use the background tiles to draw the level, we are limited in the sense that if we update too many tiles in a single frame, the game will glitch out. We can turn off rendering, so that the game won't glitch out, and then draw as many tiles as desired, but this will make the game freeze for the amount of time it takes to draw the tiles, meaning the video feed will drop and the music will stop.

The project implements two different approaches to the level transition. The first one is the simple freeze the game approach. The game only freezes for a very brief moment, and the transition is not that jarring. However, it does feel less responsive compared to the original one, specially for speedrunners, and the constant music breaking is undesirable.

The alternative approach is to slowly redraw the levels over many frames, having an animation that smoothly carries that out. This has the advantage of not having any lag, but some people might find the visual animation slightly jarring or trippy.

At the end of the day, the tradeoff comes between what feels better gameplay-wise, visually and audio-wise. It is not possible to satisfy all the needs at once, and so the project implements both approaches.

### Graphics
This falls somewhat under screen size, but of course the NES graphics aren't vector like Flash, so the art is all drawn as pixel art. While a lot of the original art is made to look like pixel art, some of the original art featured smooth curves. The art that had unpixel art features look specially more rough, and the art that was pixel-ish, although not looking the same, does look quite similar for the most part.

The colors are another added limitation: The color palette the NES has is limited, and each tile can only have so many colors. This makes a few sprites look quite different due to reduced colors available.

### Music
The Thin Ice music was not made having the NES hardware limitations in mind. Chris Hendricks, the music composer, actually adressed this and made a stream attempting to recreate it given its limitations. That version isn't what's used by this project, as it wasn't completed, but the music is much more limited and sounds much more like an "8-bit" track.

### Menus
Analysis of how feasible the menus are have not yet been done. It may require using bigger cartridges, however, so in the future alternatives might be included. Currently, the menus are extremely simple.

On screen menus with score are possible if overlayed on top of the walls. No levels actually use the top and bottom edges, so this should be doable, but has not been attempted.

## Timer

Although not a vanilla functionality, this is planned to be added in the versions to support speedrunning. Perhaps pure timerless alternatives might be added, but the games deviate enough from the original that this addition doesn't feel wrong in any way.

# Building

Please check out the NESFab tutorials, the process is the same as building any other NESFab game. There are a few different `.cfg` files available, which build to different versions:

| File                | Level Layout          | Transition |
|---------------------|-----------------------|------------|
| `thinice.cfg`       | NORMAL WITH SCROLLING | SUDDEN     |
| `thinice-trans.cfg` | NORMAL WITH SCROLLING | ANIMATED   |
| `thinice-alt.cfg`   | SHRUNK                | ANIMATED   |

# Development

For testing, you simply build the ROM and use it on an emulator. NESFab does offer some debugging options in their documentation for some emulators.

## Tileset
The tileset used by the code is `tiles.png`, but you should not modify that directly. Instead `yychr.chr` is included which is the source .`chr` file used to make `tiles.png`. To edit it, download [YYCHR](https://www.romhacking.net/utilities/958/).

Once you open the .chr file, make sure that Format is set to `2BPP NES` and pattern to `FC/NES x8`. After any modifications, save the `.chr` file, and then in YYCHR export the bitmap as a png, overriding `tiles.png`.

## Music

The music is made using [FamiTracker](http://famitracker.com/). The project file is included in `thinice.ftm`, which must be exported as text into `thinice.txt`, which is loaded into the ROM.

# Todo

These things still need doing
- Improve menus
- Add missing animations (key animation, death animation)
- Fix various bugs
- Add Sound Effects
- (Potentially) improve the music
- Test on a real NES
- (Potentially) timerless versions to reflect vanilla (only if the menus are improved)
- (Potentially) Implementing the monochrome tiny version which has original levels with no scrolling

# Contributing

This project is mostly a fun solo idea. Nevertheless, as it still has things to do, I might accept pull requests.

Gen AI is not to be used for any of the art, and LLMs are not to make any decision or big code writes.