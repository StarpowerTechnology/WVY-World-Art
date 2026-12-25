# Citrus Grove Isle: scene and camera

A lemon yellow sky over a mint green sea. Toucans fly past an island with orange trees, all crocheted from yarn.

![Preview](citrus-grove-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,576 stitches for sand, lawn and shoreline |
| Orange tree 1 | At -2.2, -1 in x and z. Set height 4.3, crown radius about 2.35. 6,464 stitches |
| Orange tree 2 | At 0.5, -2.1 in x and z. Set height 3.3, crown radius about 1.85 |
| Orange tree 3 | At 3.8, -1.2 in x and z. Set height 2.6, crown radius about 1.6 |
| Orange tree 4 | At -4.3, 0.1 in x and z. Set height 1.7, crown radius about 1.05 |
| Beach umbrella | At 1.95, 1.05 in x and z. A round canopy with 12 panels in two colours, a coloured cord along the rim, thin ribs, a wooden pole and a small wooden knob on top. It tilts gently in the wind. |
| Beach ball | At 0.85, 2.05. A beach ball with ten panels in two colours and a small cap on top. |
| Beach towel | On the lawn in front of the umbrella, with stripes and a fringe |
| Daisy | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Fourteen narrow petals around a round wool centre. |
| Toucan | A flock of 4. 1,801 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#fffad8` `#fff0a0` `#ffdc64` `#ffb848` `#f88c40` |
| Glow | `#ffffe0` `#ffffff` |
| Sea, deep to crest | `#007484` `#10a8a8` `#7cf0d8` |
| Foam | `#dddddb` |
| Clouds | `#fffcf0` `#fff0c0` `#f8c890` |
| Sand | `#f4e4b0` `#e0bc70` `#fff8dc` `#b08c50` |
| Lawn | `#6ca428` `#94c838` `#c8e858` `#508020` |
| Lawn edge | `#f07818` `#ffcc40` |
| Orange tree | `#3c8c30` `#70b83c` `#24682c` |
| Daisy | `#fffcf4` `#ffc020` `#ffd438` `#f08018` `#ffb070` `#fff0a0` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| Toucan | `#202026` `#2a2a30` `#fff4c8` `#ffd84c` |
| Accents | `#ff8418` `#fffce8` `#ffd43c` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#ffe8a8` above and `#90a040` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 13 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 1, 4.8, 17, reached at 6 s | Near water, then the beach ball | 30 to 33 mm |
| 9 s | Toucan | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Daisy | Slides past the close-up flower | Flower, then the beach ball, then the flower | 33 mm |
| 23 s | Orange tree | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Beach umbrella, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the beach ball, then the beach umbrella | 29 mm |
| 37 s | Beach umbrella | Moves in an arc around it and rises | Beach ball, then the beach umbrella | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 1, 4.8, 17 | Shore, then the beach ball | 28 to 33 mm |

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
