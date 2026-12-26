# Roadrunner on the red road: scene and camera

A yarn roadrunner sprints down a red dirt road past tall saguaros. It has streaky brown and white feathers, each one stitched as a dark strand with pale edges, a patch of blue, white and orange skin behind a yellow eye, a strong grey bill, blue-grey legs with two toes forward and two back, and a tail nearly as long as its body with white tips. It runs flat and low, then digs its feet in and stops dead. The long tail tips up, the shaggy crest rises, and it darts looks left and right and calls twice before it crouches and sprints off again. Dust puffs up behind it. Ribbed saguaros with white flowers, prickly pears with pink fruit, dry grass and pebbles line the road, and banded, flat-topped red hills stand far off. The sky is orange, coral and turquoise.

![Preview](roadrunner-on-the-red-road-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Roadrunner | At 0, 0, 0 facing right, about .65 high and 1.3 long. 4,182 stitches, 8,350 feather strands, 20 joints |
| Road | A belt 96 long with two wheel ruts, 70,497 stitches |
| Saguaros | 14 near the road, 3.4 to 6.8 high, and 44 further away |
| Prickly pears | 16 plants with pink fruit |
| Red flat-topped hills | Five, 72 to 92 units away, 5,585 large stitches |
| Dry grass | About 12,800 blades |
| Pebbles | 300, most along the edges of the road |
| Dust | 44 soft puffs |
| Sun | At -24, 19, -74, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Brown feathers | `#5b3f2c` `#6d4c35` `#4a3324` `#7b583d` |
| Pale edges | `#f1e4cc` `#e8d6b8` `#f8efdd` |
| Crest | `#2a2830` `#34303a` `#23212b` |
| Wing and tail feathers | `#3f3a34` `#4a4338` `#332f2d` |
| Bill | `#6b6a72` `#7a7880` `#5c5b63` |
| Legs | `#9fa5b4` `#b2b6c2` `#8d93a4` |
| Blue skin by the eye | `#4f8fd8` `#6aa6e6` |
| Red skin by the eye | `#f0582c` `#ff6f3a` |
| White tips | `#fffaf0` |
| Eyes and flower hearts | `#ffcf3f` `#f9c02c` |
| Lines and claws | `#1a1416` |
| Road | `#c9553a` `#d4634a` `#bd4a32` `#dc7154` |
| Wheel ruts | `#a63d2a` `#b24730` |
| Red earth | `#cf6c48` `#da7b54` `#c25f3e` `#e08a62` |
| Sage grass | `#9fae86` `#8a9c78` `#b3bf9a` |
| Dry grass | `#ecc987` `#dcb36e` `#f3d9a0` |
| Cactus ribs | `#5f9a5c` `#6ca868` `#548c55` `#79b372` |
| Cactus grooves | `#3f7348` `#376940` |
| Spines | `#fff3d2` `#f4e2b4` |
| Prickly pear pads | `#74ad78` `#82b985` `#67a06d` `#8fc492` |
| Pink fruit | `#f0408c` `#ff5fa2` `#dd2f7c` |
| Cactus flowers | `#fff6dc` `#ffeec0` |
| Pebbles | `#e8b08c` `#d99a74` `#f1c4a2` |
| Sky, horizon to overhead | `#ffc06a` `#ff9a5c` `#f7826e` `#7fcfc6` `#1fa3b4` |
| Round the sun | `#fff0bd` `#ffd07e` |
| Odd strokes | `#ffd9b0` `#48c0c0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe6bd`, intensity 3.7, from (-5, 7, 2.2), 2048 px soft shadows in a 10 unit box |
| Fill | Directional, `#fff0e2`, intensity 1.5, from (4, 3, 7), no shadow |
| Sky and ground light | Hemisphere, `#a8e0e0` above and `#c8683f` below, intensity 1.5 |
| Fog | `#f6b48c`, from 30 to 175 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Run and stop:** a 12 second round. It runs at 4.6 units a second, brakes in .7 seconds, stands for four, crouches and is off again.
- **Tail:** tips up as it brakes, pumps twice and settles.
- **Crest:** rises after the stop and lies flat before the start.
- **Look around:** quick head turns with short holds, and two clacks of the bill.
- **Camera:** overshoots when the bird stops and falls behind when it starts, like a person with a camera.
- **Road:** streams past with motion blur that stops when the bird stops.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.42, 0.36, 1.75 (rides with the animal) | Whole bird | Face | 38° |
| 8 s | 0.15, 0.34, 1.5 (rides with the animal) | Whole bird | Face | 38° |
| 13.5 s | 1.15, 0.4, 1.35 (rides with the animal) | Body | Face | 36° |
| 20 s | 0.55, 0.5, 0.95 (rides with the animal) | Face | Face | 30° |
| 25.5 s | -0.1, 0.13, 1.25 (rides with the animal) | Feet | Feet | 40° |
| 30.6 s | 0.35, 0.24, 1.35 (rides with the animal) | Whole bird | Face | 40° |
| 36.5 s | -1.5, 0.45, 1.15 (rides with the animal) | Whole bird | Tail | 40° |
| 43 s | -0.75, 0.5, 1.5 (rides with the animal) | Whole bird | Face | 36° |
| 48.5 s | 1.7, 0.5, 2.7 (rides with the animal) | Whole bird | Body | 38° |
| 55 s | 0.95, 0.52, 0.75 (rides with the animal) | Face | Face | 30° |
| 61 s | 0.8, 0.3, 1.6 (rides with the animal) | Whole bird | Face | 40° |
| 66.5 s | 0.1, 0.75, 3.3 (rides with the animal) | Whole bird | Body | 38° |
| 72 s | 0.42, 0.36, 1.75 (rides with the animal) | Whole bird | Face | 38° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (The road ahead, Crest, Red hill, Sun, Tail, Saguaro). The head turns first and focus follows about a third of a second later.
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
