# Sea otters in the kelp: scene and camera

Three yarn sea otters float on their backs in a kelp bay. They have dark brown fur, pale fuzzy faces, white whiskers, small ears and webbed back feet that stick up out of the water. The mother has a round fluffy pup on her chest that looks around and blinks, and she holds paws with the otter beside her, who has two kelp leaves across its belly. The third otter knocks a clam on a stone on its belly, three quick knocks and a rest, until it opens at about 34 seconds, then brings it to its mouth and chews. Golden kelp leaves on long cords ride the same swell as the knitted water. Low headlands fade into a pearl, coral and light blue sky.

![Preview](sea-otters-in-the-kelp-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Mother | 1.7 units long, on her back, head to the right, pale face. One paw rests on the pup and one reaches to her neighbour |
| Pup | About 0.7 units long, cocoa and cream fluff, face down on her chest |
| Neighbour | Silver face, one paw in the mother's, two kelp leaves across its belly |
| Shell-cracking otter | Ginger face, turned toward the camera, with a flat stone and a clam that opens |
| Fur | About 8,500 single hairs on each adult and 7,600 on the pup |
| Kelp | 64 cords with leaves and small round floats |
| Far shore | Five low headlands with trees in the haze |
| Sea | Knitted rows with four small waves |
| Sun | At 9, 14.5, -71, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.5 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Brown | `#5a3823` `#4e2f1d` `#66412a` `#472a1a` |
| Umber | `#7c5234` `#704829` |
| Pale face | `#dcc6a4` `#d1b992` `#e6d4b6` `#c8ae88` |
| Silver face | `#cdbfae` `#bfae9c` `#dacdbd` |
| Ginger face | `#8a5a35` `#7c4f2d` `#96643d` |
| Black | `#15100e` `#1e1714` |
| Fingers | `#5b3a2c` `#654234` `#523327` |
| Nose | `#1d1614` `#261d1a` `#2e2320` |
| Paw pads | `#2a1b16` `#33221b` |
| White | `#ffffff` `#f6f2ea` |
| Pup fur | `#8a5f3e` `#7d5537` `#98704c` |
| Pup face | `#ecd9b8` `#e2cca6` `#f3e4ca` |
| Stone | `#8d93a0` `#7e8593` `#9ba1ad` |
| Clam shell | `#e9d8c2` `#d9c2a6` `#f3e6d4` `#c9ab8c` |
| Inside of the clam | `#f7a27a` `#f08e66` |
| Kelp leaves | `#ad7820` `#9c6a1a` `#c08b2e` `#8c5e17` |
| Kelp floats | `#cf9f42` `#bf8f36` |
| Kelp cords | `#7a6a1e` `#6c5d1a` `#8a7826` |
| Far trees | `#5d7a72` `#547068` `#688780` |
| Far rock | `#a48f8c` `#97827f` `#b39f9a` |

The colours of the sky are set as one formula from the bottom to the top of the view. It is coral at the horizon, then a soft pearl, then pale blue, and a clear light blue overhead. Pink and lavender blue accent strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe6cf`, intensity 3.1, from -3, 7, -3.8, with soft 2048 px shadows |
| Fill light | Directional, `#fff0ea`, intensity 1.9, from 2.5, 3.5, 7, no shadow |
| Sky and ground light | Hemisphere, `#cfe0f6` above and `#8a8a68` below, intensity 1.7 |
| Fog | Fades into the painted colours behind it, from 12 to 75 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Otters:** ride the swell with the water, tip with its slope, blink, and wiggle their feet
- **Pup:** turns its head to look around, blinks and rises with each breath of its mother
- **Shell-cracking otter:** knocks three times, rests, and starts again until the clam opens at 34 seconds. Then it folds its arms to its mouth and chews
- **Kelp:** lifts and sinks with the same waves, and the leaves slide a little past each other
- **Camera:** rises and falls on the same swell
- **Sky:** strokes circle the sun and run sideways further away

## Film

It floats at the water's surface and bobs with the swell. It starts with the whole raft, comes in on the mother and then the pup, moves between the two bodies to the held paws, waits with the otter that is cracking the shell, drifts past the webbed feet, and swings wide again. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.35, 0.72, 3.1 | The whole raft | The mother's face | 38° |
| 7 s | -0.45, 0.78, 1.55 | The mother's face | The mother's face | 34° |
| 13.5 s | 0.95, 0.72, 1 | The pup's face | The pup's face | 30° |
| 20 s | -0.95, 0.72, -0.42 | The held paws | The held paws | 34° |
| 26.5 s | 0.95, 0.85, 2.5 | The stone and the clam | The stone and the clam | 34° |
| 33 s | 1.15, 0.72, 1.95 | The stone and the clam | The stone and the clam | 28° |
| 39 s | 1.2, 0.62, 1.8 | The face of the shell-cracking otter | The face of the shell-cracking otter | 27° |
| 45 s | -1.75, 0.42, 1.75 | The mother's feet | The mother's feet | 38° |
| 52 s | -1.6, 0.75, 1.5 | The two faces | The mother's face | 36° |
| 60 s | -1.35, 0.72, 3.1 | The whole raft | The mother's face | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun, the face of the otter beside her, the mother's face, the face of the shell-cracking otter, the kelp. The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, and small eye movements that jump and then rest.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
