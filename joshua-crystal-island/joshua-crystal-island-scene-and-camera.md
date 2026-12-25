# Joshua Crystal Isle: scene and camera

A hot magenta sunset over a violet sea. Lilac-breasted rollers fly past an island with joshua trees, all crocheted from yarn.

![Preview](joshua-crystal-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 1.9. 23,773 stitches for sand, lawn and shoreline |
| Joshua tree 1 | At -0.35, -1 in x and z. Set height 4.35, crown radius about 2.45. 294 stitches |
| Joshua tree 2 | At 2.55, -0.8 in x and z. Set height 2.95, crown radius about 1.95 |
| Joshua tree 3 | At 1.95, -3 in x and z. Set height 2.2, crown radius about 1.4 |
| Joshua tree 4 | At -3.95, -1.3 in x and z. Set height 2.05, crown radius about 1.4 |
| Crystals | At -1.95, 1.05 in x and z. Seven six-sided crystals lean out from one spot. The tallest stands in the middle, and each one blends from one colour into another. |
| Campfire | At -0.85, 2.05. Leaning logs inside a ring of stones, with a flame made of tapered cords that change from yellow to red. The flame stretches and flickers. |
| Poppy | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Six very wide ruffled petals around a small round centre. |
| Lilac-breasted roller | A flock of 4. 1,587 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second, with small wool stars |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffc870` `#ff8878` `#f04c90` `#a82c94` `#50207c` |
| Glow | `#ffe898` `#fff4c0` |
| Sea, deep to crest | `#1c1c70` `#3c38b0` `#f078c0` |
| Foam | `#dddddb` |
| Clouds | `#ffc8d0` `#ff9c90` `#b04ca0` |
| Sand | `#f0b0a0` `#d07c88` `#ffd8c0` `#8c4c70` |
| Lawn | `#c86c70` `#e08c7c` `#f8b490` `#a04c68` |
| Lawn edge | `#5830b0` `#b890ff` |
| Joshua tree | `#3c8078` `#74b498` `#c8e0a0` |
| Poppy | `#ffd028` `#f07018` `#ff7038` `#ffe060` `#fff0e0` `#ffb030` |
| Leaves | `#408480` `#80bca0` `#e8a0b8` |
| Lilac-breasted roller | `#b07850` `#50e0e0` `#c878d8` `#a0e0b8` |
| Accents | `#6038c0` `#ff90c0` `#50d0e0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#f080c0` above and `#705060` below, intensity 0.75, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 6 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the campfire | 30 to 33 mm |
| 9 s | Lilac-breasted roller | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Poppy | Slides past the close-up flower | Flower, then the campfire, then the flower | 33 mm |
| 23 s | Joshua tree | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Crystals, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the campfire, then the crystals | 29 mm |
| 37 s | Crystals | Moves in an arc around it and rises | Campfire, then the crystals | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the campfire | 28 to 33 mm |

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
