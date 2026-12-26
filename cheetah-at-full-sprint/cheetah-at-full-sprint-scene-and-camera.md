# Cheetah at full sprint: scene and camera

A yarn cheetah sprints across a dry plain for ever. The golden coat has solid black spots, black tear lines run from the eyes to the mouth, and the tail is ringed with a white tip. The back curls and stretches with every stride, so all four feet leave the ground twice: once stretched, once folded. The body weaves left and right and the long tail swings the other way to balance it. Combed-wool dust rises behind the hind feet. Grass, stones and thorn bushes smear past while the cheetah stays sharp. The sky is hot yellow and orange.

![Preview](cheetah-at-full-sprint-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Cheetah | Runs at 0, 0, 0 facing right, weaving up to 1.5 units to each side. Scaled 1.3. 14,192 stitches at size .0175, 900 loose hairs, 29 joints |
| Ground | A belt 120 long that wraps round, 28,055 stitches |
| Dry grass | 9,000 blades in 620 tufts near the path and 9,000 larger ones behind |
| Thorn bushes | 34 bushes of 60 twigs |
| Thorn trees | Nine flat-topped trees 15 to 43 units away |
| Stones | About 140 small stones |
| Dust | 72 soft wool puffs, thrown up twice in each stride |
| Sun | At -24, 13.5, -74, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#dda552` `#d49a45` `#e4b163` `#cf9340` |
| Cream fur | `#f7ead0` `#efdfbf` `#fbf1dc` |
| Spots and tear lines | `#17110e` `#201712` `#120d0b` |
| Eyes | `#e0a02c` |
| Eyelids | `#5a3a1c` |
| Nose | `#3a2522` |
| Ground | `#d9a55c` `#cf9850` `#e3b56e` `#c48b45` `#dcae6a` |
| Dry grass | `#e3bb62` `#d3a548` `#f0d083` `#c4933c` `#f6dfa2` |
| Thorn bushes | `#8a7a3a` `#9b8a45` `#746632` |
| Tree bark | `#6f5138` `#7d5d42` |
| Tree leaves | `#7c8038` `#8c8f42` `#696d30` |
| Stones | `#b99c80` `#a88b70` `#cbb096` |
| Dusty yarn | `#f3d8a4` `#ecca90` `#f8e2b8` `#e6c084` |
| Sky, horizon to overhead | `#ffcf5a` `#ffb02e` `#ff8a1f` `#f0621f` `#c9431f` |
| Round the sun | `#fff2a0` `#ffd94a` |
| Odd strokes | `#fff0a8` `#ff7a45` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffdf9e`, intensity 3.5, from (-5, 8, -4), 2048 px soft shadows in a 9 unit box |
| Fill | Directional, `#ffe6c4`, intensity 1.9, from (2, 3, 9), no shadow |
| Sky and ground light | Hemisphere, `#ffd9a0` above and `#c98a4a` below, intensity 1.7 |
| Fog | `#f2b45c`, from 12 to 85 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Sprint:** 2.05 strides a second at 14.5 units a second. Each foot touches the ground for only 15 percent of a stride.
- **Two flights:** all four feet are off the ground twice in each stride, once stretched long and once folded under.
- **Back:** hips and chest bend against each other by more than 40 degrees.
- **Turns:** the path weaves, the body leans in, and the tail swings the other way.
- **Ground:** everything on the land streams past with motion blur; the cheetah stays sharp.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 63 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.5, 1.16, 3.5 (rides with the animal) | Body | Face | 36° |
| 7 s | 2.2, 1.2, 2.9 (rides with the animal) | Body | Face | 34° |
| 13 s | 2.45, 1.24, 1.05 (rides with the animal) | Face | Face | 30° |
| 20 s | 2.15, 1.26, 0.75 (rides with the animal) | Face | Face | 30° |
| 27 s | 0.9, 0.34, 2.5 (rides with the animal) | Paws | Paws | 42° |
| 34 s | -2.9, 0.55, 1.7 (rides with the animal) | Body | Tail | 38° |
| 41 s | -3.3, 1.2, 0.9 (rides with the animal) | Face | Tail | 36° |
| 49 s | -0.6, 1.15, 5.6 (rides with the animal) | Body | Body | 38° |
| 56 s | 3.6, 1.1, 4.6 (rides with the animal) | Body | Face | 36° |
| 63 s | 1.5, 1.16, 3.5 (rides with the animal) | Body | Face | 36° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances (Sun, The way ahead, Face, Tail). The head turns first and focus follows about a third of a second later.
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
