# Bison on the prairie: scene and camera

A huge yarn bison stands in tall prairie grass on a cold morning. About 14,000 loose strands make the coat: long and shaggy over the head, hump and front legs, short and tan behind the ribs. Its breath leaves the nostrils in small white puffs that slow down and drift up. It paws the ground, and every 14 seconds it shakes its head, with the beard swinging a beat behind. Two more bison graze on a low hill among purple coneflowers with drooping petals and bristly orange cones. Thin mist lies far off. The sky is lavender, pink and pale gold.

![Preview](bison-on-the-prairie-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| The big bison | At 0, 0, 0 facing right, about 1.9 high at the hump. 14,643 stitches, 13,977 locks and hairs, 27 joints |
| Two more bison | On a low hill at -8.6, -14.2 and -4.6, -16.8, with 4,700 locks each |
| Prairie grass | About 18,500 blades, a third to almost a unit high |
| Purple coneflowers | 429 flowers with 11 petals each, 3,664 spikes on the cones |
| Ground | 12,430 stitches, rising to a hill 1.35 high |
| Breath | 66 soft puffs, 22 for each animal |
| Mist | 44 large faint puffs far behind |
| Sun | At 28, 14, -74, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Dark wool | `#4b3326` `#583d2c` `#3f2b20` `#634634` |
| Lighter wool | `#7d5a3e` `#8c6848` `#6d4e36` |
| Coat behind | `#a87b4c` `#b78a58` `#966b40` `#c09a68` |
| Belly | `#8d6239` `#9c7146` |
| Horns | `#6f655c` `#5f564e` `#7d7268` |
| Nose | `#2c2422` `#382e2a` |
| Hooves | `#241d1a` `#2f2622` |
| Eyes | `#6b3a1e` |
| Lashes | `#1b100a` |
| Ground | `#8d7a4e` `#9a8658` `#7f6d45` `#a69263` |
| Green grass | `#8fa35c` `#7c9350` `#a5b46e` `#6f8748` |
| Dry grass | `#d9c07c` `#c9ad66` `#e8d49a` `#b89a57` |
| Petals | `#b65fb0` `#a24fa3` `#c878bd` `#9850a8` |
| Flower cones | `#b4531f` `#c86a28` `#8f3d1a` |
| Far haze | `#9fa6a0` `#aab1a4` |
| Sky, horizon to overhead | `#fbe3ac` `#f9cdb4` `#eeb0c6` `#b9a3dc` `#8a86cf` |
| Round the sun | `#fff4cc` `#ffe0a0` |
| Odd strokes | `#ffe9d6` `#c9a9e6` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe2b4`, intensity 3.5, from (7, 6, -5), 2048 px soft shadows in a 11 unit box |
| Fill | Directional, `#fff0ee`, intensity 2.5, from (5, 3, 8), no shadow |
| Sky and ground light | Hemisphere, `#cdbdf0` above and `#a98f6a` below, intensity 1.7 |
| Fog | `#e9d3cf`, from 12 to 82 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Breath:** one cloud every 2.9 seconds, thrown forward, slowed by the cold air, then rising.
- **Hoof:** the front hoof paws the ground twice in each round of 14 seconds.
- **Shake:** at 8 seconds the head swings from side to side, and the beard follows late on two joints.
- **Hill:** the two others graze, take a step, and lift their heads now and then.
- **Grass:** bends in slow waves.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.75, 0.4, 1.75 | Front hoof | Front hoof | 30° |
| 6 s | 1.85, 0.55, 1.75 | Front hoof | Front hoof | 30° |
| 13 s | 2.35, 0.95, 1.75 | Eye | Eye | 28° |
| 20 s | 2.3, 1.12, 1.45 | Eye | Eye | 25° |
| 27 s | 2.95, 1.05, 1.75 | Face | Beard | 32° |
| 35 s | 3.6, 1.1, 3.6 | Whole bison | Face | 38° |
| 43 s | 4.4, 1.35, 6.8 | Bison and prairie | Face | 40° |
| 51 s | 1.2, 1.7, 8.6 | Bison and prairie | The two on the hill | 40° |
| 59 s | -3.2, 1.2, 5.2 | Whole bison | Whole bison | 38° |
| 66 s | -0.2, 0.7, 3.4 | Whole bison | Face | 36° |
| 72 s | 1.75, 0.4, 1.75 | Front hoof | Front hoof | 30° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (Coneflowers, Nose, Sun, Eye, The two on the hill, Beard). The head turns first and focus follows about a third of a second later.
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
