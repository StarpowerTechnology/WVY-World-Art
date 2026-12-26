# Camel caravan on the dunes: scene and camera

Four yarn dromedaries walk in a line along the crest of a tall sand dune. Each has its own shade of tan wool, one hump that sways, a long curved neck with a shaggy beard down the front, heavy lashes and wide soft two-toed feet. Both legs of one side swing together, as real camels walk, and every step leaves a small round dent in the sand. The low sun throws their long shadows down the slope toward you. Thin streams of sand blow off the crest in gusts. More dunes roll away behind. The sky is tangerine and pink, turning dusty purple.

![Preview](camel-caravan-on-the-dunes-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Four dromedaries | At x 4.7, 1.15, -2.35 and -5.8 along the crest, about 2.45 to the ears. Honey, cream, brown and sand coloured. 11,116 stitches, 5,348 hairs and 28 joints each |
| Dune | A belt 100 long that wraps round, 45,323 stitches. The crest wanders from side to side and rises and falls; the slope toward the camera is long and even |
| Far dunes | Part of the same land, up to 12 units high |
| Footprints | 88 prints, each a soft ring with a dark dent |
| Blowing sand | 3,000 bright grains in 20 streams that leave the crest |
| Sun | At -15, 23, -73, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Sand wool | `#cf9a5f` `#d9a86d` `#c48d52` `#e0b47c` |
| Lashes and mouth | `#2a1a12` `#36231a` |
| Eyes | `#3a2012` |
| Inside ears | `#b98472` `#a87464` |
| Toenails | `#7d5a3c` `#6c4c32` |
| Dune, light | `#e0995a` `#d98e50` `#e8a668` `#cf8347` `#eeb27a` |
| Dune, ripples | `#c97c46` `#bd7040` `#d1874f` |
| Sky, horizon to overhead | `#ffa24a` `#ff8a5c` `#f2809a` `#a878b4` `#6b5a9a` |
| Round the sun | `#ffe6a8` `#ffc070` |
| Odd strokes | `#ffd0a8` `#c79ad0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd59c`, intensity 9.5, from (-3, 5.9, -9.5), 2048 px soft shadows in a 23 unit box |
| Fill | Directional, `#ffd8cc`, intensity 0.95, from (3, 4, 9), no shadow |
| Sky and ground light | Hemisphere, `#c9a4dc` above and `#d98a58` below, intensity 0.95 |
| Fog | `#eea27c`, from 22 to 96 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** both feet of one side swing together, as in real camels. One stride covers 1.9 units at 1.25 units a second.
- **Necks:** nod forward and back with each step. The head stays level.
- **Humps:** sway a moment after the hips.
- **Footprints:** each foot leaves its print, which travels back with the sand and fades behind the last camel.
- **Sand:** streams lift off the crest, run down the air and flutter.
- **Chewing:** jaws move sideways now and then.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 73 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.2, 2.5, 10 | Shadows on the slope | Shadows on the slope | 36° |
| 7.5 s | 2.6, 2.2, 9.7 | Shadow of the first camel | Shadow of the first camel | 36° |
| 16 s | 0.6, -0.6, 10.6 | The whole line | The whole line | 40° |
| 23 s | 6.3, 0.75, 6.2 | First camel | First camel's face | 38° |
| 30 s | 8.4, 2.15, 2.5 | First camel's face | First camel's face | 30° |
| 37 s | 6.6, 0.5, 3.3 | Feet | Feet | 36° |
| 45 s | 3.9, 1.95, 3.6 | Second camel's face | Second camel's face | 32° |
| 53 s | -8.9, 1.1, 4.1 | The whole line | Last camel's face | 42° |
| 61 s | -3.4, -1.9, 14.5 | The whole line | The whole line | 42° |
| 66 s | 0.4, 0.6, 12 | The whole line | The whole line | 40° |
| 73 s | 1.2, 2.5, 10 | Shadows on the slope | Shadows on the slope | 36° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (The whole line, Sun, Second camel's face, The way ahead, First camel's face, Footprints). The head turns first and focus follows about a third of a second later.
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
