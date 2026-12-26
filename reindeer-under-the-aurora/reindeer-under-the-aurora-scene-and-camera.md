# Reindeer under the aurora: scene and camera

Five reindeer with gray-brown coats, shaggy white throats, white socks and curved antlers dusted with frost walk through deep snow in a glade of snow-loaded spruces at night. Their breath puffs out as curls of white yarn. Two of them stop, paw through the snow with a front hoof until green moss shows, and eat it, while the others look around. The moon hangs over the trees. The dark blue sky carries flowing ribbons of green and purple brush strokes, and their light slowly changes the color of the snow.

![Preview](reindeer-under-the-aurora-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Reindeer | Five in a loose line: three bulls and two cows, 0.9 to 1.04 in scale |
| Spruces | 58 trees: 13 detailed ones 5.6 to 7 from the path, the rest further back |
| Moss holes | Two, where the cows dig |
| Far ridge | A knitted wooded ridge 58 to 64 away, all the way round |
| Falling snow | 1,000 flakes in a box that moves with the camera |
| Hoof prints | Up to 460, left behind the herd |
| Moon | At 60, 31, -34, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.9 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| tawny | `#a8937f` `#b39d86` `#9a8572` `#c0ab95` |
| deep | `#7d6858` `#8a7463` `#6f5c4e` |
| wool0 | `#f3ece0` `#e9dfd0` `#fbf6ec` |
| horn | `#d0b088` `#c09d74` `#dcc09c` |
| frost | `#f4faff` `#dff0ff` `#ffffff` |
| hoof | `#231d1c` `#2e2725` |
| soot | `#1b1716` |
| drift | `#f4f8ff` `#e2ebff` `#d2def8` `#e9eefc` |
| shade | `#93a6e2` `#a3b5ea` |
| pine | `#2f6f63` `#3b8070` `#286058` `#4a8f74` |
| bark | `#4a3c3a` `#5a4843` |
| moss | `#8fae5a` `#a7c06c` `#7a9a4c` `#c4cf8c` |
| Sky, horizon to top | `#2a5a86` `#1d3f78` `#152a60` `#0c1440` |
| Sky near the moon | `#7fa6d8` `#4f7fc0` |
| Accent strokes | `#31589a` `#2b2f78` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#dbe6ff`, intensity 3.2, from (8,8,-4), 2048 px soft shadows |
| Fill light | `#7fe8c4`, intensity 1.3, from (-4,8,8), no shadow |
| Sky and ground light | `#7fc9d6` above, `#5c62b8` below, intensity 1.9 |
| Fog | `#24457c`, from 10 to 62 units. The moon ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** the herd covers 0.72 units a second, each animal in its own step, with heads nodding in time.
- **Rest:** at 17 seconds they slow down. The cows paw and eat, and the bulls look round or lower their heads.
- **Snow from the hooves:** each scrape throws 34 pieces backward.
- **Northern lights:** curtains move slowly across the sky, and the green light on the snow turns toward violet and back.
- **Breath:** curls of white yarn leave every nose.
- **Sky:** strokes circle the moon and run sideways further away. New strokes always cover older ones.

## Film

A 64 second loop. It comes down from the lights, walks behind the herd at eye level from 6 seconds, moves round to the digging reindeer from 17 to 34 seconds, passes the lead stag's face at 38, falls in behind again, then rises above the treetops toward the lights.

The film is 64 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -20.6, 4.21, 0.59 | Northern lights | The moon | 38° |
| 6 s | -16.46, 1.73, 0.53 | Middle of the herd | Last reindeer | 36° |
| 15 s | -8.81, 1.34, 0.87 | Middle of the herd | Last reindeer | 34° |
| 21 s | 1.29, 1.1, 4.32 | Digging cow | Digging cow | 32° |
| 26 s | 0.92, 0.51, 3.48 | Digging hoof | Digging hoof | 26° |
| 32 s | 0.85, 0.81, 3.23 | Digging cow | Digging cow | 20° |
| 38.5 s | 5.37, 1.24, 2.52 | First reindeer | First reindeer | 30° |
| 45 s | 8.36, 1.51, 3.69 | Middle of the herd | Middle of the herd | 38° |
| 50.5 s | 3.51, 2.6, 0.71 | Middle of the herd | Middle of the herd | 38° |
| 58 s | 11.14, 9.62, 0.22 | Ahead | Ahead | 44° |
| 64 s | Back to the start | Northern lights | The moon | 38° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the moon (8.5 s), second cow (12.6 s), spruces (17.6 s), second cow (22.8 s), second bull (41 s). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
- **Phones:** tall screens get a wider lens by themselves.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves smoothly to whatever is under the pointer, even while the film plays |
| Scroll, or pinch on a trackpad | Zoom from 17 mm to 340 mm telephoto; the camera stays where it is |
| Shift + scroll | Aperture from f/1.2 to f/22 |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, two fingers to move |

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. While the animals travel, the free camera travels with them. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
