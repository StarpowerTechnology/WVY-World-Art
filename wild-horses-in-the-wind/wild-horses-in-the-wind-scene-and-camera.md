# Wild horses in the wind: scene and camera

Three wild yarn horses gallop over a green hill: a black one, a chestnut with a white blaze and socks, and a dappled gray. Their legs follow a real gallop: hind, hind, fore, fore, then a moment with every foot off the ground. Backs rock, heads reach with each stride, and the long manes and tails are tresses of three or four strands tied end to end, so they stream and curl in the wind. The hillside is covered in waving grass and small white daisies, and the ground rises and falls under them. The sky is stormy teal with a bright gold break near the sun.

![Preview](wild-horses-in-the-wind-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Three horses | Black ahead at 1.5, -1.35, chestnut nearest at -.25, .45, gray behind at -2.3, -.55. About 2.1 to the ears. 12,678 stitches, 5,522 hairs and 33 joints each |
| Green hill | A belt 110 long that rolls 1.4 up and down and wraps round, 25,411 stitches |
| Grass | 52,000 blades near the horses and 11,000 larger ones behind, about a sixth of them bright |
| White daisies | 1,150 flowers with 9 petals each |
| Sun | At 20, 17, -76, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Black coat | `#3d383a` `#48423f` `#332f31` `#524a47` |
| Black points | `#1f1b1c` `#292424` |
| Chestnut coat | `#9a4f28` `#a85a2f` `#8a4422` `#b0643a` |
| Dark chestnut | `#6b3018` `#7a391e` |
| Chestnut mane | `#c98a4e` `#d69a5c` `#b87a42` |
| Blaze and socks | `#f2ede4` `#e8e2d6` |
| Gray coat | `#b9bcc2` `#c6c9ce` `#adb1b8` |
| Gray points | `#7c8089` `#8a8e97` `#6e727b` |
| Dapples | `#e2e3e6` `#d6d8dc` |
| Gray mane | `#4a4b54` `#565862` |
| Hooves | `#3a3230` `#4a403c` |
| Eyes | `#3b2013` |
| Inside ears | `#b98a80` `#a87a70` |
| Ground | `#5f8f45` `#6d9c4d` `#558240` `#79a556` `#4c7639` |
| Grass | `#74a84b` `#88ba58` `#639642` `#9cc966` `#578a3c` |
| Bright grass | `#c4dc7a` `#b2d06a` |
| Daisy petals | `#ffffff` `#f6f3ec` |
| Daisy hearts | `#f4b92c` `#e8a41e` |
| Sky, horizon to overhead | `#f2d389` `#8fc0ad` `#3f9a98` `#1f6d78` `#123f52` |
| Round the sun | `#fff0ae` `#ffcf57` |
| Odd strokes | `#cfe6d2` `#2b5566` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe7a8`, intensity 3.6, from (6, 8, -4), 2048 px soft shadows in a 16 unit box |
| Fill | Directional, `#e8f4f0`, intensity 1.9, from (-3, 4, 9), no shadow |
| Sky and ground light | Hemisphere, `#9fd6d8` above and `#8a9a50` below, intensity 1.7 |
| Fog | `#a9c3a8`, from 16 to 92 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Gallop:** 1.72 strides a second at 11.5 units a second. Hind, hind, fore, fore, then all four feet are in the air.
- **Hill:** each horse follows the height and slope of the ground under it.
- **Hair:** manes and tails run in long waves over joints of their own.
- **Group:** the three drift slowly forward and back past one another.
- **Grass:** waves in rows; everything on the land streams past with motion blur.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.2, 1.55, 6.6 (rides with the animal) | All three | Chestnut horse | 38° |
| 8 s | 2.6, 1.5, 4.6 (rides with the animal) | Chestnut horse | Chestnut horse | 34° |
| 15 s | 2.3, 1.85, 2.5 (rides with the animal) | Chestnut horse | Chestnut horse | 32° |
| 21 s | 0.4, 2.35, 2.4 (rides with the animal) | Chestnut mane | Chestnut mane | 34° |
| 28 s | 0.9, 0.5, 4.1 (rides with the animal) | Legs | Legs | 42° |
| 35 s | 9.8, 1.25, 2.6 (rides with the animal) | Black horse | Black horse | 32° |
| 41 s | 4.6, 1.35, 1.9 (rides with the animal) | Black horse | Black horse | 34° |
| 45.5 s | 2.4, 1.45, 3.2 (rides with the animal) | Chestnut horse | Chestnut horse | 36° |
| 50 s | -1.4, 1.5, 3.5 (rides with the animal) | Gray horse | Gray horse | 36° |
| 55 s | -6.6, 1.35, 2.8 (rides with the animal) | All three | Gray tail | 38° |
| 63 s | -3.4, 2.3, 8.6 (rides with the animal) | All three | All three | 40° |
| 72 s | 1.2, 1.55, 6.6 (rides with the animal) | All three | Chestnut horse | 38° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances (Sun, Gray horse, Black horse, Daisies, The hill ahead). The head turns first and focus follows about a third of a second later.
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
