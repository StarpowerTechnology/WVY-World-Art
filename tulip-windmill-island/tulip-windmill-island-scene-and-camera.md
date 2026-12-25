# Tulip Windmill Isle: scene and camera

A bright day with a cobalt sea. White storks fly past an island with poplars, all crocheted from yarn.

![Preview](tulip-windmill-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 1.8. 23,659 stitches for sand, lawn and shoreline |
| Poplar 1 | At 2.9, -1 in x and z. Set height 3, crown radius about 1.7. 2,977 stitches |
| Poplar 2 | At 4.3, 0 in x and z. Set height 1.8, crown radius about 1.1 |
| Poplar 3 | At -3.9, -1.2 in x and z. Set height 2.5, crown radius about 1.45 |
| Poplar 4 | At 1.6, -2.7 in x and z. Set height 2.4, crown radius about 1.35 |
| Windmill | At -0.75, -1.1 in x and z. An eight-sided tower with a door, two windows and a rounded cap. Four striped cloth sails on wooden frames turn slowly. |
| Basket | At -0.85, 2.05. A woven basket in two browns with a thick rim and an arched handle, full of small wool balls. |
| Tulip | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Six broad petals that close into a cup. |
| White stork | A flock of 6. 1,640 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#fff4e0` `#d0e8f8` `#80c0f4` `#3c8ce4` `#1c5cc0` |
| Glow | `#fff8d0` `#ffffec` |
| Sea, deep to crest | `#0c3488` `#1c60c0` `#6cb4f8` |
| Foam | `#dddddb` |
| Clouds | `#ffffff` `#fff0e0` `#b0c8e8` |
| Sand | `#f0dcb0` `#d4b47c` `#fff4d8` `#a08858` |
| Lawn | `#4c9c38` `#74c048` `#acdc68` `#387c30` |
| Lawn edge | `#e04030` `#ffc83c` |
| Poplar | `#4c9438` `#80bc4c` `#347430` |
| Tulip | `#f02c3c` `#ffd040` `#ffc820` `#fff080` `#f880b8` `#fff0f0` `#ff7820` `#ffe060` `#8c3cc0` `#f0c0ff` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| White stork | `#ffffff` `#f4f0ec` |
| Accents | `#f04030` `#fffaec` `#2c68c8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#a8cdf5` above and `#6a7a48` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 9 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.9, 17, reached at 6 s | Near water, then the basket | 30 to 33 mm |
| 9 s | White stork | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Tulip | Slides past the close-up flower | Flower, then the basket, then the flower | 33 mm |
| 23 s | Poplar | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Windmill, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the basket, then the windmill | 29 mm |
| 37 s | Windmill | Moves in an arc around it and rises | Basket, then the windmill | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 0, 4.9, 17 | Shore, then the basket | 28 to 33 mm |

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
