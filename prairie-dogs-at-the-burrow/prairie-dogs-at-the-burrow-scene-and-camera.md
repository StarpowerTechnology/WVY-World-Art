# Prairie dogs at the burrow: scene and camera

A small yarn prairie dog town: five round burrow mounds in short grass, with eight plump tan animals. Three nibble stems held in both paws. Two lean in over their mound and touch noses to say hello. One keeps popping out of its hole. Every nine seconds one throws its head back, stretches tall and calls with its arms up, and the others copy it one after another in a wave. Blue and yellow wildflowers grow between the mounds. The sky is bright sky blue and white.

![Preview](prairie-dogs-at-the-burrow-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Eight prairie dogs | On and round four mounds, .85 to 1.06 in size, about one unit tall. 7,416 stitches, 2,300 to 3,600 hairs and 15 joints each |
| Five burrow mounds | At x -5.2, -1.7, 1.9, 5.4 and one behind at z -5.2. Rings of sand .44 high round holes .62 wide |
| Ground | 25,520 stitches; 3,752 more line the holes |
| Grass | About 22,000 short blades |
| Wildflowers | 749 flowers: blue ones with 5 petals, yellow ones with 8 |
| Crumbs of sand | 150 on the mounds |
| Sun | At -22, 21, -72, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#c79a62` `#d1a66e` `#bb8d56` `#d9b07a` |
| Darker coat | `#a8733f` `#b27d48` `#9c6836` |
| Belly and mouth | `#f3e4c6` `#ebd8b4` `#f8ecd4` |
| Face marks | `#5b3a22` `#6a4629` |
| Nose and tail tip | `#1d1512` `#28201b` |
| Eyes | `#3a2114` |
| Inside ears | `#c99a84` |
| Claws | `#2b221d` |
| Teeth | `#fdf8e8` |
| Grass stems in the paws | `#d9c06a` `#a9b85a` |
| Mound sand | `#c9a573` `#d3b182` `#bd9864` `#dcbd90` |
| Damp sand | `#93714c` `#84643f` `#a07f58` |
| Inside the holes | `#2a1c14` `#1f140e` |
| Ground | `#8fa855` `#9cb562` `#82994b` `#a7bd70` |
| Grass | `#9dbf58` `#86ab49` `#b3cf70` `#74993f` |
| Dry blades | `#dccb82` `#cdb969` `#e9dba0` |
| Blue flowers | `#4f74d8` `#6a8ce6` `#3f60c4` `#86a2ee` |
| Yellow flowers | `#ffd23c` `#ffc21e` `#ffe069` |
| Yellow flower hearts | `#8a5a1c` `#a56d22` |
| Blue flower hearts | `#fff2b0` |
| Sky, horizon to overhead | `#f4fafb` `#d3ebf7` `#93d0f2` `#4cabe9` `#2486d6` |
| Round the sun | `#ffffff` `#fff3c4` |
| Odd strokes | `#ffffff` `#ffffff` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff3d6`, intensity 3.3, from (-5, 8, 3), 2048 px soft shadows in a 14 unit box |
| Fill | Directional, `#fff6ea`, intensity 1.7, from (5, 3, 7), no shadow |
| Sky and ground light | Hemisphere, `#cbe8ff` above and `#a8a463` below, intensity 1.8 |
| Fog | `#dcecf0`, from 12 to 74 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Nibbling:** three hold a bundle of stems in both paws and gnaw it at about three bites a second.
- **Greeting:** two lean toward each other until their noses touch, and rub from side to side.
- **The call:** at 5.6 seconds of every 9 the caller hops, throws its head back and calls. The others copy it, one after another, over about a second and a half.
- **Doorway:** one rises out of its hole at 1.2 seconds and drops back at 8.
- **Tails:** flick, faster during the call.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3.1, 0.62, 2.9 | First nibbler | First nibbler | 34° |
| 7 s | -3.35, 0.78, 1.7 | First nibbler | First nibbler | 30° |
| 13 s | -2.8, 0.42, 2.9 | The two noses | The two noses | 34° |
| 19 s | -1.9, 0.8, 2.55 | The two noses | The two noses | 28° |
| 27 s | -0.3, 0.45, 3.2 | The caller | The caller | 38° |
| 35 s | 1.4, 0.62, 2.8 | The caller | The caller | 38° |
| 43 s | 3.1, 0.45, 2.7 | Second nibbler | Second nibbler | 34° |
| 50 s | 6.5, 0.8, 2.5 | The one in the doorway | The one in the doorway | 30° |
| 57 s | 2.9, 0.5, 4.6 | The town | The caller | 42° |
| 64 s | -1.2, 0.42, 5.8 | The town | The two noses | 44° |
| 72 s | -3.1, 0.62, 2.9 | First nibbler | First nibbler | 34° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 10 quick glances (Lookout, Flowers, Sun, The caller, Third nibbler, The one in the doorway, Left greeter). The head turns first and focus follows about a third of a second later.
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
