# Thorny devil after the rain: scene and camera

A yarn thorny devil stands in a shallow puddle in the Australian outback after rain. It is covered in cone spikes, each one wound from yarn, big ones with small ones between them, two tall horns over the eyes and a spiky knob on its neck, in patches of orange, cream and brown. The puddle is a real mirror: the lizard, the sky and the sun are drawn a second time in it, and rings spread from its lips as it drinks. It dips its head, sips, then lifts it and its throat moves as it swallows. Then it walks off with the jerky, rocking step these lizards have, goes round in a ring over the red sand and comes back to the water. Two files of black ants hurry past the edge. Spinifex grass with raindrops on it, pebbles and wet red sand surround the puddle. The sky is bronze, rose and slate blue.

![Preview](thorny-devil-after-the-rain-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Thorny devil | Drinking at the edge of the puddle, near 0, 0. About .8 long and .3 high with its spikes. 9,525 stitches, 434 wound spikes in all sizes, about 540 grains between them, 20 joints |
| Puddle | 1.8 by 1.1 units, .055 deep. A flat surface that mirrors the whole scene |
| Red sand | 129,645 stitches, dark and smooth near the water, rippled further out |
| Spinifex | 65 round hummocks, 21,555 needles, and 9,180 seed bristles |
| Rain drops | Small glass beads on the needles |
| Pebbles | About 320 |
| Black ants | 74, in two files |
| Sun | At -58, 22, -46, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Orange patches | `#d8722c` `#e5853a` `#cc6524` `#ee9648` |
| Cream patches | `#f6dfb0` `#efd29a` `#fbeac6` |
| Brown patches | `#6e3a1c` `#7d4523` `#5d2f16` |
| Lines between patches | `#2f1810` `#3a2014` |
| Belly | `#f3dcb8` `#e9cda2` |
| Eyes | `#4a2410` |
| Nostrils | `#120a08` |
| Claws | `#4a3428` |
| Red sand | `#c4552c` `#d0623a` `#b94a26` `#d97048` |
| Wet sand | `#8a3a22` `#7c331e` `#984328` |
| Bottom of the puddle | `#6b3222` `#5c2a1c` |
| Pale ripples | `#e58a5c` `#ee9c6c` |
| Spinifex | `#b8b466` `#c9c47c` `#a3a254` `#d8d08e` `#8f9a52` |
| Old spinifex | `#d9c07c` `#c4a766` |
| Seed heads | `#f0dda4` `#e2c987` |
| Pebbles | `#9c4a30` `#b8603e` `#d98a62` `#7f3a28` |
| Ants | `#0f0b0c` `#1b1314` |
| Sky, horizon to overhead | `#d79a4e` `#cf8550` `#d57f86` `#8f86a8` `#58718f` |
| Round the sun | `#fff0c4` `#f2bf7a` |
| Odd strokes | `#f0a8a0` `#6f88a8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe2b4`, intensity 4.3, from (-3.4, 4.2, -1.6), 2048 px soft shadows in a 5.2 unit box |
| Fill | Directional, `#ffdcd0`, intensity 1.35, from (3, 2.6, 4), no shadow |
| Sky and ground light | Hemisphere, `#b9bcd8` above and `#b0583a` below, intensity 1.45 |
| Fog | `#c9917a`, from 9 to 58 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Drinking:** the first 28 seconds and the last ones. It lowers its mouth to the water, sips for two seconds, lifts its head and swallows, every 5.2 seconds.
- **Walking:** from 30.5 to 67.5 seconds, 40 jerks round a ring .92 wide. Each jerk goes forward, rocks back and stops, like a leaf in the wind.
- **Water:** rings spread from the lips and from the feet, and the reflection bends with them.
- **Ants:** run past in two files, round the edge of the water.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.12, 0.2, 0.5 | Its reflection | Surface of the water | 30° |
| 7 s | 1.05, 0.18, 0.48 | Its reflection | Surface of the water | 30° |
| 12.5 s | 1, 0.16, 0.46 | Face | Face | 34° |
| 19 s | 0.92, 0.2, 0.42 | Face | Face | 30° |
| 25.5 s | 0.62, 0.2, 0.98 | Whole lizard | Face | 40° |
| 31.5 s | -0.1, 0.13, 1.32 | Ants | Ants | 40° |
| 37.5 s | 0.95, 0.34, 0.35 | Whole lizard | Whole lizard | 40° |
| 45 s | 0.1, 0.3, -0.55 | Whole lizard | Whole lizard | 44° |
| 52 s | -1.55, 0.16, -0.95 | Face | Face | 42° |
| 59 s | -0.62, 0.13, 0.42 | Whole lizard | Face | 40° |
| 65 s | 0.75, 0.22, 0.72 | Whole lizard | Whole lizard | 42° |
| 72 s | 1.12, 0.2, 0.5 | Its reflection | Surface of the water | 30° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances (Puddle, Sun, Whole lizard, Spinifex, Ants). The head turns first and focus follows about a third of a second later.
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
