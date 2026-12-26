# Kangaroo and joey: scene and camera

A red yarn kangaroo hops through Australian grassland with her joey peeking from the pouch. Her long feet land flat, thighs and shins fold and spring, the thick tail swings against them, and the joey's ears bob on every landing. Spiky spinifex and white gum trees stream past.

![Preview](kangaroo-and-joey-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Kangaroo | At 0, 0, 0, facing right, about 1.6 tall. 15,423 stitches, 7,652 hairs, 35 joints |
| Joey | In the pouch, with its own neck, head and ear joints. Its head is the mother's head pattern at 66 percent, with bigger ears |
| Red ground | A belt 90 wide that wraps round. 28,261 stitches, finest near the path, rising to low hills |
| Spinifex | 30 mounds of 230 blades near the path and 78 smaller ones out to 31 units |
| White gums | Four trees 9.5 to 15 units behind the path, 6 to 8 tall, with 1,260 leaves each |
| Small things | 420 pebbles and 2,240 dry grass blades |
| Red dust | 36 soft wool puffs, six thrown up at each landing |
| Sun | At -26, 16, -73, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#b8653a` `#c4734a` `#a9582f` `#b06038` |
| Dark coat | `#8f4826` `#9c5230` |
| Belly and pouch | `#f3e3cd` `#ead6bb` `#f8ecda` |
| Muzzle | `#8d7a70` `#9c897e` |
| Black marks | `#241814` `#2e201a` |
| Eyes | `#3a2014` |
| Inside ears | `#d9a48c` `#cf967e` |
| Claws | `#2c2420` |
| Red ground | `#b9522f` `#c4603a` `#a94727` `#cc6c44` `#b45a36` |
| Spinifex | `#8fa04a` `#a3b25a` `#7c8f40` `#b7bf6c` `#6d8038` |
| Spinifex, dry | `#d9cf8a` `#e6dc9c` |
| Gum bark | `#f2ece0` `#e6dfd2` `#faf6ee` `#d8cfc0` |
| Peeling bark | `#b79a84` `#9c8272` `#c9a993` |
| Gum leaves | `#6f8a68` `#829c78` `#5d7758` `#93a884` |
| Pebbles | `#9a4a30` `#c98a6a` `#7d3a26` |
| Dry grass | `#e0c07c` `#d2ae66` |
| Sky, horizon to overhead | `#ff9a3d` `#ff8b4a` `#e98a6a` `#4f7fc4` `#1f479e` |
| Round the sun | `#ffe29a` `#ffb85c` |
| Odd strokes | `#ffc27a` `#6f8fd0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd9a4`, intensity 3.6, from (-5, 7, 4), 2048 px soft shadows in a 9.2 unit box |
| Fill | Directional, `#ffe9d6`, intensity 1.7, from (5, 3, 7), no shadow |
| Sky and ground light | Hemisphere, `#a9c0f0` above and `#c8623a` below, intensity 1.7 |
| Fog | `#eda267`, from 14 to 80 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Hop:** one hop takes 0.66 seconds and covers 3.4 units. The feet are on the ground for 29 percent of it, and stay planted while the ground passes.
- **Tail:** four joints swing one after the other against the legs.
- **Joey:** looks about, dips on each landing, and its ears fly up a moment later.
- **Slow motion:** between 41 and 60 seconds time runs at a quarter speed for the joey, then picks up again.
- **Ground:** everything on the land moves past at 5.2 units a second and wraps round.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.6, 0.95, 4.7 | Whole animal | Body | 36° |
| 8 s | 1.3, 0.85, 4.1 | Whole animal | Her face | 36° |
| 15 s | 2.3, 1.35, 2.6 | Her face | Her face | 33° |
| 22 s | 1.5, 0.32, 2.7 | Feet | Feet | 40° |
| 29 s | -2.5, 0.7, 2.9 | Whole animal | Tail | 38° |
| 36 s | 0.6, 1.05, 3.6 | Body | Her face | 36° |
| 43 s | 1.45, 0.98, 1.1 | Joey | Joey | 32° |
| 50 s | 1.3, 0.95, 0.85 | Joey | Joey | 30° |
| 56 s | 1.55, 1.05, 0.95 | Both faces | Joey | 34° |
| 63 s | 3, 1, 3.7 | Whole animal | Her face | 38° |
| 72 s | 0.6, 0.95, 4.7 | Whole animal | Body | 36° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances (Sun, The way ahead, Joey, Her face, Gum trees). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
- **Motion blur:** everything that streams past smears along its path; the animal stays sharp.
- **Phones:** tall screens get a wider lens by themselves.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves smoothly to whatever is under the pointer, even while the film plays. Open sky focuses far away |
| Scroll, or pinch on a trackpad | Zoom from 17 mm to 340 mm telephoto; the camera stays where it is |
| Shift + scroll | Aperture from f/1.2 to f/22 |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, two fingers to move |

After 3 seconds without input, or when the mouse leaves the window, the film takes over again from its nearest shot with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
