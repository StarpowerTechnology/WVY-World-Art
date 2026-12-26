# Rattlesnake on warm stone: scene and camera

A yarn western diamondback lies coiled on a flat red rock at sunset. Its body is one long knitted tube with brown diamonds edged in white down the back, a pale belly, and a tail banded black and white. The rattle is a stack of nine horn-coloured beads that shakes hard. The head rises above the coil in an S and sways, with golden eyes, narrow upright pupils, a dark band edged in white behind each eye, and a thin forked tongue that flicks in quick bursts. Then it settles, pours out of the coil and slides away over the sand in smooth curves. Every part of the body follows exactly where the head went, and it leaves its wave pressed in the sand. It loops round and coils up on the rock again. Barrel cacti with yellow flowers, dry grass and stones stand around it. The sky is scarlet, gold and purple.

![Preview](rattlesnake-on-warm-stone-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Rattlesnake | Coiled at 0, 0 on the rock, about 6.5 units long and .25 thick. 12,395 stitches and 48 joints, 44 of them along the body |
| Flat rock | .3 high and about 3 wide, brick red with dark seams and warm patches |
| Sand | Rippled, rising to low dunes. Rock and sand together have 58,942 stitches |
| Barrel cacti | 14, from .27 to 1.2 in radius, 12,236 stitches and 16,100 spines, each with a crown of 13 yellow flowers |
| Dry grass | 4,488 blades in tufts |
| Stones | 190 |
| Track in the sand | 420 dents and 840 small banks along the path of the snake |
| Sun | At -15, 15, -75, scaled 8 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Snake, tan | `#c9a077` `#bd946a` `#d4ad84` `#b58a60` |
| Diamonds | `#6b4227` `#5c3820` `#794d2f` |
| Diamond borders | `#2e1c14` `#392319` |
| White edges | `#fff3dc` `#f6e4c6` |
| Belly | `#f0dcb8` `#e6cea6` |
| White tail bands | `#f7f0e4` `#efe6d6` |
| Black tail bands | `#17131a` `#201b22` |
| Rattle | `#d9b680` `#c9a36c` `#e4c592` |
| Eyes | `#f2b52c` `#e8a31c` `#ffca4a` |
| Pupils and tongue tips | `#140d0c` |
| Tongue | `#3a201a` |
| Rock | `#b8452e` `#c65238` `#a83c28` `#cd5f42` |
| Rock seams | `#7c2a20` `#8a3126` |
| Warm patches on the rock | `#e58a5a` `#ef9c66` |
| Sand | `#eaa066` `#e09258` `#f2b077` `#d9874e` |
| Light ripples | `#f8c48c` `#ffd09a` |
| Dark ripples | `#c87248` `#bd6840` |
| Cactus grooves | `#3f6b3c` `#48763f` `#365f38` |
| Cactus ribs | `#6f9c4c` `#7dab55` `#648f46` |
| Spines | `#f0a24a` `#e2703c` `#ffcf86` |
| Cactus flowers | `#ffd021` `#ffc200` `#ffe04c` |
| Flower hearts | `#ff9a1c` |
| Dry grass | `#edca82` `#dfb56a` `#f6dc9e` |
| Stones | `#c9684a` `#b95a40` `#dc8462` `#e8a884` |
| Sky, horizon to overhead | `#ffd45e` `#ff9e36` `#f0482c` `#b52c62` `#512a80` |
| Round the sun | `#fff0a4` `#ffc648` |
| Odd strokes | `#ffc04a` `#8a3a9a` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd9a0`, intensity 4.6, from (-5, 5.2, -2.4), 2048 px soft shadows in a 8.4 unit box |
| Fill | Directional, `#ffdcc8`, intensity 1.75, from (2.5, 3.4, 6), no shadow |
| Sky and ground light | Hemisphere, `#c99ad0` above and `#c25a38` below, intensity 1.35 |
| Fog | `#ee8f5c`, from 20 to 110 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Warning:** for 31 seconds it stays coiled, sways its raised neck and buzzes its rattle, stronger at the start and again at 20 seconds.
- **Tongue:** out for half a second every 2.7 seconds, with the two tips waving fast.
- **Leaving:** from 35.5 seconds it pours out of the coil, down the rock and in curves over the sand.
- **The loop:** the path leads round and back into the same coil, so the film closes.
- **Track:** a groove with banks stays behind it and slowly fills in.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.02, 0.78, 1.75 | Rattle | Rattle | 34° |
| 7.5 s | -0.98, 0.82, 1.65 | Rattle | Rattle | 34° |
| 10.5 s | -0.62, 0.9, 1.5 | Eyes | Eyes | 28° |
| 17 s | -0.12, 1, 1.2 | Eyes | Eyes | 26° |
| 24 s | 1.25, 0.85, 2.1 | Head and coil | Eyes | 44° |
| 31 s | 0.9, 0.75, 2.6 | Head and coil | Eyes | 44° |
| 37.5 s | 2.3, 0.5, 2.2 | Just behind the head | Just behind the head | 40° |
| 42.5 s | 4.9, 0.5, 1.2 | Just behind the head | Just behind the head | 40° |
| 46.5 s | 4.4, 0.8, -1.5 | Just behind the head | Just behind the head | 42° |
| 50.5 s | 1.4, 0.85, -1.95 | Just behind the head | Just behind the head | 42° |
| 54 s | -0.5, 1.3, -1.7 | Just behind the head | Just behind the head | 42° |
| 57.5 s | -1.5, 1.05, 3.7 | Just behind the head | Just behind the head | 42° |
| 62 s | -0.7, 0.62, 3.5 | Just behind the head | Just behind the head | 40° |
| 66.5 s | -1.6, 0.85, 2.9 | Head and coil | Eyes | 42° |
| 72 s | -1.02, 0.78, 1.75 | Rattle | Rattle | 34° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances (Eyes, Rattle, Sun, Barrel cactus, Tail, Middle of the body). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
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
