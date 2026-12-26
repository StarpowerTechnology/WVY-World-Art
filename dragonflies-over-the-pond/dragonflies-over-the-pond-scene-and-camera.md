# Dragonflies over the pond: scene and camera

Six stitched yarn dragonflies fly over a summer pond: two blue, two green and two red, with metallic bodies, huge glossy eyes and four clear veined wings. They hover, zip sideways and stop. Some land on reed tips, which dip under their weight. A red one touches the water with its tail and leaves small rings. Large round lily pads, pink water lilies and cattails fill the pond, with green banks and trees behind. The sun stands in a sky of bright azure, lemon and white brush strokes.

![Preview](dragonflies-over-the-pond-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Blue dragonflies | Two. One is the main character |
| Green dragonflies | Two. One rests on a reed from 13.6 to 27 seconds |
| Red dragonflies | Two. One dips its tail at 56.6, 58.1 and 59.6, one rests from 35.5 to 49.5 |
| Bending reeds | Three, with five joints each |
| Pink water lilies | Up to 28 flowers |
| Lily pads | About 60, from 0.45 to 1.1 in radius |
| Cattails | 50 clumps, most of them round the edge |
| Pond | Knitted water, about 12.5 in radius |
| Banks and trees | Green slopes with 32 round trees |
| Sun | At 9, 14.5, -58, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.9 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| jet | `#15171c` `#20232a` |
| vein | `#59606b` `#6b727c` `#4a505a` |
| fine | `#a9b6c2` `#c2ced8` `#95a3b0` |
| reedC | `#7fae4a` `#94c05a` `#6b9a3f` `#a8cc6c` |
| padC | `#5fb04e` `#74c25c` `#4f9d46` `#8fd06a` |
| rimC | `#c8d86a` `#e0a06a` `#a9cf62` |
| yolk | `#ffd23a` `#ffbf2a` `#ffe066` |
| turf | `#9ccc5a` `#b2d86c` `#86bb4c` `#cfe27a` |
| Sky, horizon to top | `#ffffff` `#fdf4a6` `#d6f0f6` `#86d0f6` `#3fabec` `#1f86dc` |
| Sky near the sun | `#fffef0` `#fff29a` |
| Accent strokes | `#ffffff` `#f7ec8e` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#fff4d6`, intensity 3.1, from (4,9,4), 2048 px soft shadows |
| Fill light | `#cfe9ff`, intensity 1.4, from (-6,4,3), no shadow |
| Sky and ground light | `#e2f2ff` above, `#8fae78` below, intensity 1.75 |
| Fog | `#d5ebf0`, from 16 to 62 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Flight:** each dragonfly has its own list of places to hover. It hangs still, then covers the way to the next one in 0.42 seconds.
- **Landing:** the blue one settles at 33 seconds, and the reed tip sinks and swings. At 52.5 it leaves and the reed springs up.
- **Dipping:** the red one taps the water with its tail three times and leaves rings.
- **Wings:** front and hind pairs beat out of step.
- **Heads:** snap from one direction to the next.
- **Fluff:** seeds drift across the pond.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera starts over the lilies, then flies along with a blue dragonfly from 10 to 32 seconds as it zips from place to place. The dragonfly lands on a reed at 33 and the camera rests beside it, close to its eyes at 40. At 52 it takes off, and the camera drops to the red one dipping its tail at 57.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.9, 1.51, 3.49 | Pond | Blue dragonfly | 46° |
| 6 s | 1.36, 1.03, 2.32 | Blue dragonfly | Blue dragonfly | 42° |
| 10.5 s | 0.45, 1.96, 1.85 | Blue dragonfly | Blue dragonfly | 44° |
| 17 s | 1.87, 1.5, -1.87 | Blue dragonfly | Blue dragonfly | 42° |
| 23 s | -1.29, 1.51, -1.19 | Blue dragonfly | Blue dragonfly | 44° |
| 29.5 s | -0.09, 1.99, 3.48 | Blue dragonfly | Blue dragonfly | 40° |
| 34.5 s | 1.4, 2.59, 2.23 | Blue dragonfly | Its eye | 38° |
| 40 s | 1.22, 2.58, 1.73 | Its eye | Its eye | 30° |
| 46 s | 0.39, 2.92, 2.02 | Blue dragonfly | Blue dragonfly | 36° |
| 51.6 s | 0.96, 2.38, 2.35 | Blue dragonfly | Blue dragonfly | 40° |
| 56 s | 1.03, 0.74, 2.99 | Red dragonfly | Red dragonfly | 38° |
| 60 s | 0.75, 0.42, 2.63 | Red dragonfly | Tip of the red tail | 34° |
| 66 s | Back to the start | Pond | Blue dragonfly | 46° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun (3.2 s), pink lily (8 s), green dragonfly (20 s), the sun (42.4 s), second lily (48.6 s), green dragonfly (63 s). The head turns first and focus follows about a third of a second later.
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
