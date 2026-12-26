# Desert tortoise in bloom season: scene and camera

A yarn desert tortoise plods through a desert in full bloom. Its high domed shell is knitted in separate plates with rings inside each one and a scalloped edge. The front legs are thick shovels covered in overlapping scales, with stubby claws, and the face is old and calm, with folded skin round the neck, wrinkles at the eyes and a long line of a mouth. It walks slowly, stops, stretches its neck all the way out, opens its mouth and bites a yellow marigold off its stem. Then it chews, with crumbs of petal falling, and looks around before it goes on. Purple verbena, orange poppies, white primroses and yellow marigolds grow on both sides and run off to lavender hills. The sky is powder blue, peach and lemon.

![Preview](desert-tortoise-in-bloom-season-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Desert tortoise | At 0, 0, 0 facing right, about 1.2 long and .65 high. The shell has 6,269 stitches, head and legs 11,354, with 365 scales and 23 joints |
| Shell | 13 large plates and 22 along the rim, each with growth rings |
| Sand | A belt that wraps round, 109,687 very small stitches |
| Flowers near the path | 3,500 plants of four kinds: purple verbena, orange poppies, white primroses and yellow marigolds. About 42,100 petals |
| Flowers further away | 9,000 single petals of colour |
| Stones | 260 |
| Lavender hills | Seven at the horizon, 1,685 large stitches |
| Sun | At -66, 15.5, -45, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Shell plates | `#8a5f38` `#7a5230` `#976b42` |
| Shell rings | `#4c3221` `#573a26` |
| Shell seams | `#2a1b14` `#332219` |
| Plate centres and beak | `#c79a5a` `#d3a868` `#ba8c4e` |
| Skin | `#a18563` `#ae9270` `#937856` |
| Dark skin | `#5d4a38` `#6a5542` |
| Underside | `#cbb28c` `#d6bf9b` |
| Scales | `#7f6446` `#8f724f` `#6f573d` `#b0936a` |
| Claws | `#4b3d32` `#5a4a3c` |
| Mouth and pupils | `#1b1310` |
| Eyes | `#8f8a34` `#7d7a2c` `#a39b3e` |
| Tongue | `#c98a80` |
| Sand | `#e2bd8c` `#d8b07c` `#eccb9d` `#d0a672` |
| Light sand | `#eed3a6` `#f4deb8` |
| New plants | `#b9b47a` `#a9ab6c` |
| Far purple flowers | `#b48ac8` `#c59bd4` `#a57abd` |
| Far orange flowers | `#f2a25a` `#eb9450` |
| Stones | `#f0dcbc` `#d9bd96` `#c4a57e` |
| Verbena | `#9a4fd0` `#b066e2` `#8641bd` `#c07ff0` |
| Poppies | `#ff8a1f` `#ff7414` `#ffa03a` |
| Primroses | `#fffdf6` `#fff6ea` |
| Marigolds | `#ffd91e` `#ffe64a` `#ffcb0a` |
| Yellow hearts | `#ffe45c` `#f6cf2e` |
| Stems and leaves | `#86a860` `#74984f` `#98b872` |
| Poppy hearts | `#8a3b14` `#c05a1a` |
| Verbena hearts | `#fff3c8` |
| Far hills | `#b59bc4` `#a88eb9` `#c2abd0` `#9d86b2` |
| Sky, horizon to overhead | `#fff0a0` `#ffd99a` `#ffc3a0` `#b9d8ee` `#86bfe8` |
| Round the sun | `#fffbd6` `#fff0a0` |
| Odd strokes | `#fff6d0` `#ffc9b0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0cc`, intensity 3.7, from (1.5, 7, 4.5), 2048 px soft shadows in a 7.2 unit box |
| Fill | Directional, `#fff1e0`, intensity 1.7, from (6, 3, -2), no shadow |
| Sky and ground light | Hemisphere, `#cfe6f8` above and `#caa06c` below, intensity 1.7 |
| Fog | `#f6dcb8`, from 16 to 86 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** .17 units a second, three feet on the ground at a time. The shell rolls a little.
- **The meal:** at 10.4 seconds of every 24 it stops, stretches its neck, opens its mouth and bites a marigold at 15.3.
- **Chewing:** the flower gets smaller in its mouth, crumbs of petal fall, and it looks round while it chews.
- **Next flower:** another marigold is already waiting on the path.
- **Flowers:** pass by slowly, sharp near the path and soft further off.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.75, 0.4, 0.55 | Whole tortoise | Face | 34° |
| 8 s | 1.5, 0.34, 0.42 | Whole tortoise | Face | 34° |
| 12.4 s | 1.3, 0.3, 0.4 | Mouth and flower | The marigold | 30° |
| 16.5 s | 1.22, 0.3, 0.46 | Mouth and flower | Face | 30° |
| 22.5 s | 1.12, 0.42, 0.7 | Face | Face | 30° |
| 29 s | 0.9, 0.62, 1.25 | Shell | Shell | 36° |
| 35.4 s | 1.15, 0.24, 0.8 | Mouth and flower | Face | 34° |
| 40.8 s | 1.2, 0.26, 0.72 | Mouth and flower | Face | 34° |
| 47 s | 1.9, 0.5, -0.7 | Whole tortoise | Face | 36° |
| 54 s | 1.55, 0.16, 0.5 | Front feet | Front feet | 38° |
| 59.4 s | 1.45, 0.32, 0.22 | Face | Face | 30° |
| 64.5 s | 1.3, 0.36, 0.12 | Face | Face | 28° |
| 72 s | 1.75, 0.4, 0.55 | Whole tortoise | Face | 34° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (Field of flowers, Sun, Shell, Far hills, Face). The head turns first and focus follows about a third of a second later.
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
