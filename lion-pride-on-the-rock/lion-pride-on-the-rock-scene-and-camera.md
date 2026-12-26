# Lion pride on the rock: scene and camera

A yarn lion lies on a granite outcrop at sunset with his lioness beside him. One cub creeps up, wiggles, leaps on his swinging tail, hangs on, tumbles off and trots back for another go. The second cub sits by the lioness, looks about and yawns. The mane is 8,200 loose strands of gold and dark brown yarn that move in the breeze. Dry grass and three acacias fill the plain below. The sky is burnt orange, crimson and violet.

![Preview](lion-pride-on-the-rock-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Lion | At .35, .35 on top of the rock, turned a little toward the camera. 11,287 stitches, 8,200 mane strands, 240 more in the tail tuft, 12 joints |
| Lioness | At .55, -.85, beside him, at nine tenths of his size. 7,459 stitches |
| Two cubs | 5,023 stitches and about 1,700 tufts of fluff each, 26 joints. One pounces, one sits at 1.72, -.5 |
| Granite outcrop | Eight rounded masses joined into one, about 2.6 units high. 6,243 large stitches, with moss low down and thin cracks of thread |
| Plain | 10,254 stitches of earth and 14,952 blades of dry grass, which get larger with distance |
| Acacias | Three flat-topped trees at 28, 36 and 46 units |
| Sun | At -52, 21, -56, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Lion coat | `#cf9a55` `#c48d49` `#d8a866` `#ba8242` |
| Cream fur | `#f0dcb4` `#e8cf9f` `#f6e6c6` |
| Mane, gold | `#c98a3a` `#d79b48` `#b9772e` `#e0ab5c` |
| Mane, brown | `#5a3218` `#6a3c1d` `#4a2812` `#7a4a25` |
| Mane, dark | `#2c170c` `#3a2012` `#24120a` |
| Noses | `#5d3a35` `#50322e` |
| Eyes | `#d99a2b` |
| Paw pads | `#6a4038` |
| Granite | `#b7a59c` `#a8968e` `#c4b3a8` `#978781` |
| Granite flecks | `#5f524f` `#e6d5c8` `#c99a86` |
| Moss | `#8b8a4a` `#9a9350` |
| Ground | `#b87a42` `#a96c38` `#c68a4e` `#9c6233` |
| Dry grass | `#dcb06a` `#cc9a50` `#ecc988` `#b98a45` `#f3dba6` |
| Acacia bark | `#5f4133` `#6d4b3a` `#523629` |
| Acacia leaves | `#55602a` `#636d30` `#465224` `#747a3a` |
| Sky, horizon to overhead | `#ff8a3a` `#f26a34` `#cf3f4e` `#87397f` `#4b3590` |
| Round the sun | `#ffd27a` `#ff9a3c` |
| Odd strokes | `#ffb06a` `#b0489a` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffc083`, intensity 3.6, from (-9, 7, -6), 2048 px soft shadows in a 12 unit box |
| Fill | Directional, `#ffe2d0`, intensity 1.9, from (4, 4, 9), no shadow |
| Sky and ground light | Hemisphere, `#c9a0e0` above and `#c4744a` below, intensity 1.6 |
| Fog | `#e58a55`, from 16 to 100 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Tail:** a slow wave runs down five joints. It stops while the cub hangs on.
- **Pounce:** a 12 second story. The cub creeps and wiggles, leaps at 4 seconds, wrestles the tail, tumbles over, and trots back.
- **The lion:** looks round at the cub just after the leap, then settles again.
- **Second cub:** sits by the lioness, looks about and yawns once in each story.
- **Mane:** every strand bends from its root in the breeze.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 6.2, 1.5, 9.2 | The whole pride | The lion's face | 34° |
| 8 s | -4.4, 3.1, 7.4 | The whole pride | Pouncing cub | 32° |
| 15.8 s | -4.3, 3.5, 3.6 | Pouncing cub | Pouncing cub | 30° |
| 20 s | -3.9, 3.4, 3.1 | Pouncing cub | Pouncing cub | 30° |
| 27 s | -6.2, 4.1, -2.2 | The whole pride | His tail | 36° |
| 34 s | 1.8, 4.1, -6.6 | The whole pride | Lioness | 36° |
| 41 s | 5.2, 3.2, -1.6 | Sitting cub | Sitting cub | 30° |
| 47 s | 4.3, 3.25, 1.6 | The lion's face | The lion's face | 28° |
| 56 s | 2.95, 3.42, 1.02 | The lion's face | The lion's face | 25° |
| 62 s | 3.1, 3.4, 1.2 | The lion's face | The lion's face | 26° |
| 72 s | 6.2, 1.5, 9.2 | The whole pride | The lion's face | 34° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances (Sun, The lion's face, Pouncing cub, Lioness, Sitting cub). The head turns first and focus follows about a third of a second later.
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
