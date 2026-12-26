# Salmon leaping the falls: scene and camera

A group of stitched yarn sockeye salmon jumps up a rocky waterfall. They have bright red bodies with dark spots, green heads, gold eyes and hooked jaws. They shoot out of the white water with their tails beating. Most fall back, and one makes it over the top and swims away up the river. The falls are thousands of loose white threads that pour over the lip. Wet mossy rocks and dark spruces frame them. The sun stands above the falls in a sky of steel blue, pink and gold brush strokes.

![Preview](salmon-leaping-the-falls-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Sockeye salmon | Eleven, scaled 0.9 to 1.12. Five of them leap |
| Waterfall | 5.1 wide and 2.6 high, 8,200 sliding threads |
| River above | A sheet of flat stitches that runs back 19 units and bends |
| Pool | Clear knitted water about 5.6 in radius, two units deep |
| Rocks | More than a hundred, wet near the water and mossy above |
| Spruces | 35, on both sides and up the valley |
| Froth and spray | 1,100 drops at the foot of the falls and 70 soft patches of mist |
| Mountains | A blue gray ridge 48 away with snow on top |
| Sun | At -8, 25, -58, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 9.5 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| red1 | `#d92f26` `#e8412f` `#c4231f` `#f0553c` `#b81d1c` |
| moss1 | `#4f7d46` `#5f8f52` `#41693c` `#73a05e` |
| ivory | `#fff4dc` `#f0e0bf` |
| finC | `#8f2a22` `#a8392b` `#742019` |
| finG | `#4c6a44` `#5d7c50` |
| dark1 | `#3d1d1a` `#2c1715` |
| flowC | `#5f98a6` `#79b0b8` `#477f90` `#94c4c8` |
| slate | `#7b8892` `#68757f` `#8d99a1` `#5c6872` `#9ba6ac` |
| wetC | `#55626d` `#49555f` `#65727c` |
| mossC | `#6f9152` `#84a663` `#5d7d47` |
| gravel | `#6f7f82` `#8c9896` `#566669` `#a39f8e` |
| needle | `#2f4f46` `#3a5d50` `#27433d` `#456b58` |
| far | `#7f93a8` `#8c9fb2` `#73879d` `#a3a8ba` |
| Sky, horizon to top | `#ffd98a` `#fbc58c` `#f0a9ae` `#c3a3bd` `#7f9cbc` `#557fa8` |
| Sky near the sun | `#fff0bc` `#ffd27a` |
| Accent strokes | `#ffe0a8` `#e7a3b6` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe6c0`, intensity 3.1, from (-4,9,5), 2048 px soft shadows |
| Fill light | `#c4d8f5`, intensity 1.6, from (6,4,4), no shadow |
| Sky and ground light | `#cfdcf0` above, `#5d6670` below, intensity 1.7 |
| Fog | `#c5cbd6`, from 13 to 52 units. The sun ignores it |
| Under water | Everything sinks into `#3f8d99` with distance, 0.1 per unit |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Leaps:** fifteen in 66 seconds. Each fish swims up from the pool, clears the water after 0.6 seconds, hits the falls and drops back with a splash.
- **The one that makes it:** jumps at 37.6, clears the lip and swims away up the river.
- **In the pool:** the others hold their place against the current and open and close their mouths.
- **Falls:** every thread slides down its curve and starts again at the top.
- **Drops:** fall from each fish while it is in the air.
- **Bubbles:** rise under water.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. It begins under the pool, face to face with the fish, and bursts out with a jump at 9.5 seconds. From the water line it watches one leap after another. At 37.6 it follows the salmon that clears the top, looks up the river after it, then looks down from the lip at the others, and dives back into the pool.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1, -0.99, -0.76 | Salmon in the pool | A red salmon | 50° |
| 3.6 s | 1.71, -0.94, 1.56 | A red salmon | A red salmon | 42° |
| 6.6 s | 1.49, -0.99, 2.08 | A red salmon | A red salmon | 36° |
| 9.3 s | 1.29, -1.59, 3.06 | Main salmon | Main salmon | 48° |
| 11.6 s | 1.54, 1.63, -0.47 | Main salmon | Main salmon | 46° |
| 14 s | 0.9, 0.4, 3.41 | The falls | The leaping fish | 50° |
| 20 s | -1.6, 0.53, 2.4 | Foot of the falls | The leaping fish | 46° |
| 26 s | -2.5, 1.01, 0.89 | Foot of the falls | The leaping fish | 44° |
| 32 s | -0.41, 0.36, 3.02 | The falls | The leaping fish | 50° |
| 37 s | 1.2, 0.39, 2.29 | Main salmon | Main salmon | 44° |
| 38.4 s | 1.69, -0.21, 1.95 | Main salmon | Main salmon | 42° |
| 41.2 s | 1.37, 3.2, -2.61 | Main salmon | Main salmon | 42° |
| 45 s | 1.55, 3.46, -1.71 | Main salmon | Main salmon | 46° |
| 49 s | 0.88, 3.7, -3.02 | Pool | The leaping fish | 52° |
| 55 s | 0.35, 3.29, -2.6 | Pool | The leaping fish | 52° |
| 59.3 s | 2.2, 1, 1.59 | Foot of the falls | The falls | 50° |
| 62.9 s | 1.51, -0.59, -0.61 | Salmon in the pool | A red salmon | 50° |
| 66 s | Back to the start | Salmon in the pool | A red salmon | 50° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 4 quick glances, at the sun (17 s), spruces (24.6 s), the sun (34.6 s), the sun (60.4 s). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
- **Phones:** tall screens get a wider lens by themselves.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves smoothly to whatever is under the pointer, even while the film plays |
| Scroll, or pinch on a trackpad | Zoom from 17 mm to 340 mm telephoto; the camera stays where it is |
| Shift + scroll | Aperture from f/1.2 to f/22 |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, two fingers to move |

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
