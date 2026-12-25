# Maple Harvest Isle: scene and camera

An amber autumn evening. Cardinals fly past an island with maple trees, all crocheted from yarn.

![Preview](maple-harvest-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,877 stitches for sand, lawn and shoreline |
| Maple tree 1 | At -2.2, -1 in x and z. Set height 4.3, crown radius about 2.35. 6,261 stitches |
| Maple tree 2 | At 0.5, -2.1 in x and z. Set height 3.3, crown radius about 1.85 |
| Maple tree 3 | At 3.8, -1.2 in x and z. Set height 2.6, crown radius about 1.6 |
| Maple tree 4 | At -4.3, 0.1 in x and z. Set height 1.7, crown radius about 1.05 |
| Scarecrow | At 1.95, 1.05 in x and z. A checked red shirt, blue trousers, straw hands and feet, a smiling pumpkin head and a straw hat, on a wooden pole. Three pumpkins lie around it. |
| Pumpkins | At 0.85, 2.05. Two ribbed pumpkins with curled green stems, a large orange one and a small yellow one. |
| Chrysanthemum | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. One hundred and ten curved petals packed into a half ball. |
| Cardinal | A flock of 4. 1,380 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffe0a8` `#ffc27c` `#e89a68` `#a8788a` `#5f5a88` |
| Glow | `#ffe8a8` `#fff0b8` |
| Sea, deep to crest | `#1c3a4c` `#2c6470` `#74a898` |
| Foam | `#dddddb` |
| Clouds | `#ffe8d0` `#f8c090` `#b090a0` |
| Sand | `#d9b07c` `#b08050` `#ecd0a0` `#7c5434` |
| Lawn | `#8a7a24` `#b89a30` `#dcb84a` `#6c5a20` |
| Lawn edge | `#8a3a1c` `#e07a30` |
| Maple tree | `#e05a1c` `#f8a02c` `#b8281c` |
| Chrysanthemum | `#c83020` `#f8a030` `#f8b42c` `#d87018` `#8c2c48` `#e06a70` |
| Leaves | `#a8541c` `#d88a2c` `#f0c04c` |
| Cardinal | `#d42028` `#f04038` `#e82830` `#f02c30` |
| Accents | `#e83a78` `#f8e6c8` `#f79ab8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#d8b0a0` above and `#7a5a30` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 6 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 0, 3.6, 17, reached at 6 s | Near water, then the pumpkins | 30 to 33 mm |
| 9 s | Cardinal | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Chrysanthemum | Slides past the close-up flower | Flower, then the pumpkins, then the flower | 33 mm |
| 23 s | Maple tree | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Scarecrow, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the pumpkins, then the scarecrow | 29 mm |
| 37 s | Scarecrow | Moves in an arc around it and rises | Pumpkins, then the scarecrow | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 0, 3.6, 17 | Shore, then the pumpkins | 28 to 33 mm |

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
