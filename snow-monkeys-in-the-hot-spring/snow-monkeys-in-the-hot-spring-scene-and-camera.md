# Snow monkeys in the hot spring: scene and camera

A troop of six stitched yarn Japanese macaques sits in a steaming hot spring in deep snow. They have thick beige fur, bare pink faces and snow on their heads. One dozes against a round rock with its eyes shut. One combs through another's fur, one looks around, one sits at the back, and a baby paddles between them. Round slate rocks ring the dark teal water, which mirrors the sky and the trees. Steam rises in soft puffs and wool curls past bare, snow-lined trees, and snow keeps falling. The moon hangs low in a sky of slate blue, plum and warm peach brush strokes.

![Preview](snow-monkeys-in-the-hot-spring-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Snow monkeys | Five grown ones in the water: a sleeper, a pair that grooms, a watcher and one at the back. Each has snow on its head |
| Baby snow monkey | One, swimming a loop through the pool |
| Pool | Round, about 8 wide, dark blue gray water with a mirror image |
| Rocks | 29, 25 of them in a ring round the water |
| Bare trees | Fourteen, 6 to 15 from the pool |
| Steam | 420 curls and 300 soft fibre blobs over twelve vents |
| Falling snow | 900 flakes in a box that moves with the camera |
| Moon | At -7, 14.5, -62, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 7.3 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| beige | `#c9bca4` `#b8a98d` `#d8cdb8` `#a99a80` `#c2b399` |
| pale | `#ebe3d4` `#e2d8c4` `#f2ecdf` |
| pink | `#fbc9c0` `#f6bab2` `#ffd6cb` `#f2aca8` `#fac3bb` |
| blush | `#ec9a9c` `#e58b90` `#f0a8a6` |
| palm | `#a8767a` `#98686e` `#b5868a` |
| snowy | `#ffffff` `#f1f7ff` `#e6effa` `#fbf5f4` |
| soot | `#120c0e` |
| slate | `#6f7785` `#5d6574` `#838b98` `#4f5765` `#78808c` |
| warm | `#8a8088` `#756c78` |
| bark | `#5b4650` `#4a3a45` `#6d5560` `#3f313c` |
| Sky, horizon to top | `#ffc9a0` `#f0a48c` `#b5748c` `#79607f` `#50657f` `#374d68` |
| Sky near the moon | `#ffd9b4` `#f7b596` |
| Accent strokes | `#ffdcc0` `#6b7f9c` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffdcc0`, intensity 2.9, from (-6,7,6), 2048 px soft shadows |
| Fill light | `#a9c4e6`, intensity 1.5, from (7,4,5), no shadow |
| Sky and ground light | `#c4c3dc` above, `#a08a94` below, intensity 1.75 |
| Fog | `#a58c9c`, from 11 to 58 units. The moon ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Grooming:** one hand holds the fur aside and the other draws through it, over and over; twice a pinch goes to the mouth.
- **Sleeper:** its head sinks and jerks up every eleven seconds.
- **Baby:** paddles once round the pool in 66 seconds.
- **The splash:** at 49.6 seconds the baby hits the water and the sleeper opens one eye.
- **Steam:** rises, turns, swells and drifts off.
- **Water:** a ripple round every monkey, and a wake behind the baby.
- **Sky:** strokes circle the moon and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. It opens over the whole pool, then drops low and skims over the water through the steam. It meets the baby paddling toward the camera at 14 seconds, watches the grooming from 21 to 36, with a pinch going to the groomer's mouth at 31, then glides to the sleepiest face at 45. At 50 the baby splashes, and the sleeper opens one eye and shuts it again. The camera rises back through the steam to the start.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 2.6, 1.56, 7.39 | The pool | Sleeping monkey | 40° |
| 8 s | 1.02, 0.5, 3.89 | The troop | Baby monkey | 40° |
| 14.5 s | 0.34, 0.3, 2.6 | Baby monkey | Baby monkey | 34° |
| 21 s | -1.37, 0.42, 1.92 | The grooming pair | Groomed monkey | 34° |
| 27 s | -1.52, 0.51, 1.45 | The grooming pair | Combing hand | 30° |
| 33 s | -1.36, 0.51, 1.29 | The grooming pair | Grooming monkey | 27° |
| 38 s | -0.21, 0.29, 2.89 | Sleeping monkey | Sleeping monkey | 36° |
| 45 s | 0.8, 0.35, 1.74 | Sleeping monkey | Its closed eyes | 28° |
| 50 s | 0.71, 0.43, 1.44 | Its closed eyes | Its closed eyes | 25° |
| 55 s | 0.86, 0.41, 1.54 | Sleeping monkey | Its closed eyes | 26° |
| 60 s | 1.6, 1, 4.58 | The troop | Sleeping monkey | 38° |
| 66 s | Back to the start | The pool | Sleeping monkey | 40° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the moon (3.2 s), watching monkey (11 s), sleeping monkey (17.5 s), grooming monkey (30.2 s), steam (41 s), baby monkey (45.8 s), bare trees (57.4 s). The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
