# Peacock Palace Isle: scene and camera

A teal and gold evening. Peacocks fly past an island with jacarandas, all crocheted from yarn.

![Preview](peacock-palace-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,734 stitches for sand, lawn and shoreline |
| Jacaranda 1 | At -2.9, -1.1 in x and z. Set height 3.7, crown radius about 2. 5,378 stitches |
| Jacaranda 2 | At 4, -1.5 in x and z. Set height 2.9, crown radius about 1.65 |
| Jacaranda 3 | At -4.5, 0.1 in x and z. Set height 1.7, crown radius about 1.05 |
| Domed pavilion | At 0.75, -1.1 in x and z. An eight-sided stepped floor, eight patterned columns with gold ends, a gold and coloured ring beam and a striped onion dome with a gold spire. A gold ball stands inside. |
| Teapot | At 0.85, 2.05. A round teapot with a contrasting band, lid knob, spout and handle, and two small cups of green tea beside it. |
| Water lily | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Three rings of pointed petals, 23 in all, that rise towards the middle. |
| Peacock | A flock of 4. 1,413 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffe4a0` `#f0cc90` `#80b8b0` `#288090` `#104868` |
| Glow | `#fff0a8` `#fff8cc` |
| Sea, deep to crest | `#04304c` `#0c5c78` `#34b8b0` |
| Foam | `#f0e4c0` |
| Clouds | `#fff4dc` `#f8d898` `#88a8b8` |
| Sand | `#ecc878` `#cc9c44` `#fce8ac` `#946c30` |
| Lawn | `#1c6c5c` `#2c8c70` `#5cb888` `#145048` |
| Lawn edge | `#d8a028` `#ffe07c` |
| Jacaranda | `#7060d8` `#a898f8` `#5040a8` |
| Water lily | `#ffc030` `#fff4b0` `#3090e8` `#ffd850` `#f4f0ff` `#ffd040` |
| Leaves | `#187060` `#40a080` `#c8d868` |
| Peacock | `#1c8880` `#1c40a0` `#1c50e0` `#2060e8` `#f4f8ff` |
| Accents | `#107888` `#ffd860` `#5040a8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#90c8c8` above and `#787038` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 7 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the teapot | 30 to 33 mm |
| 9 s | Peacock | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Water lily | Slides past the close-up flower | Flower, then the teapot, then the flower | 33 mm |
| 23 s | Jacaranda | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Domed pavilion, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the teapot, then the domed pavilion | 29 mm |
| 37 s | Domed pavilion | Moves in an arc around it and rises | Teapot, then the domed pavilion | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the teapot | 28 to 33 mm |

- **Focus shifts** take about one second and move the way a real lens does.
- **Handheld feel:** slow sway and a slight roll in every shot.
- **Depth of field** comes from true depth, with a clear zone around the subject.
- **Phones:** on tall screens the wide shots step back so the whole island fits.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves to whatever is under the pointer |
| Scroll | Zoom, up to a long telephoto |
| Shift + scroll | Aperture |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, on-screen stick to fly |
| Follow bird | The camera stays with the nearest bird |

After 3 seconds without input, or when the mouse leaves the window, the camera walks around by itself. It behaves like a person with a camera on their head: it notices things, goes closer, focuses, looks at what passes and moves on.
