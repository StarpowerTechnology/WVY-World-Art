# Sunflower Balloon Isle: scene and camera

A clear blue summer day. Goldfinchs fly past an island with apple trees, all crocheted from yarn.

![Preview](sunflower-balloon-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 1.9. 24,218 stitches for sand, lawn and shoreline |
| Apple tree 1 | At 2.7, -0.9 in x and z. Set height 3.3, crown radius about 1.95. 4,844 stitches |
| Apple tree 2 | At 0.4, -2.4 in x and z. Set height 2.7, crown radius about 1.6 |
| Apple tree 3 | At -3.9, -1.2 in x and z. Set height 2.5, crown radius about 1.5 |
| Apple tree 4 | At 4.4, 0.1 in x and z. Set height 1.6, crown radius about 1 |
| Hot-air balloon | At -1.3, -1 in x and z. A striped balloon in four colours with a pale band around its widest part, a woven basket with sandbags, a small flame and a long tether. |
| Basket | At -0.85, 2.05. A woven basket in two browns with a thick rim and an arched handle, full of small wool balls. |
| Sunflower | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Two rings of pointed petals, 35 in all, around a wide dark centre with small knots. |
| Goldfinch | A flock of 5. 1,496 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffecc8` `#c0e4f0` `#68c4ec` `#289cdc` `#1470b8` |
| Glow | `#fff8c0` `#ffffe0` |
| Sea, deep to crest | `#044c70` `#0c80a0` `#50d0d8` |
| Foam | `#dddddb` |
| Clouds | `#ffffff` `#fff0d0` `#a8c8e0` |
| Sand | `#f0c880` `#d49c4c` `#fce4b0` `#986c38` |
| Lawn | `#5c8c1c` `#88b42c` `#c0dc4c` `#406c18` |
| Lawn edge | `#c8781c` `#ffd850` |
| Apple tree | `#4c9834` `#80c044` `#347428` |
| Sunflower | `#ffc814` `#5c3414` `#ffa810` `#4c2810` `#ffdc3c` `#6c4018` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| Goldfinch | `#ffd41c` `#ffe84c` `#ffdc28` `#ffdc20` `#1c1a1c` |
| Accents | `#f04c30` `#fff8e0` `#ffc428` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#a8cdf5` above and `#6a7a48` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 9.5 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4, 17, reached at 6 s | Near water, then the basket | 30 to 33 mm |
| 9 s | Goldfinch | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Sunflower | Slides past the close-up flower | Flower, then the basket, then the flower | 33 mm |
| 23 s | Apple tree | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Hot-air balloon, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the basket, then the hot-air balloon | 29 mm |
| 37 s | Hot-air balloon | Moves in an arc around it and rises | Basket, then the hot-air balloon | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 0, 4, 17 | Shore, then the basket | 28 to 33 mm |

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
