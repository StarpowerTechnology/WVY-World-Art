# Cotton Candy Isle: scene and camera

A pastel sky in pink, lilac and periwinkle. Cockatoos fly past an island with cotton candy trees, all crocheted from yarn.

![Preview](cotton-candy-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 24,206 stitches for sand, lawn and shoreline |
| Cotton candy tree 1 | At -0.35, -1 in x and z. Set height 4.35, crown radius about 2.45. 6,500 stitches |
| Cotton candy tree 2 | At 2.55, -0.8 in x and z. Set height 2.95, crown radius about 1.95 |
| Cotton candy tree 3 | At 1.95, -3 in x and z. Set height 2.2, crown radius about 1.4 |
| Cotton candy tree 4 | At -3.95, -1.3 in x and z. Set height 2.05, crown radius about 1.4 |
| Giant ice cream | At -1.95, 1.05 in x and z. A waffle cone taller than a person, three scoops, coloured sprinkles, a wafer stick and a cherry on top. |
| Beach ball | At -0.85, 2.05. A beach ball with ten panels in two colours and a small cap on top. |
| Daisy | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Fourteen narrow petals around a round wool centre. |
| Cockatoo | A flock of 5. 1,562 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#fff0f8` `#ffd4ec` `#e0c0fc` `#b0b8fc` `#8ca4f0` |
| Glow | `#fffce0` `#ffffff` |
| Sea, deep to crest | `#6c7ce4` `#90b0f8` `#e0d0ff` |
| Foam | `#dddddb` |
| Clouds | `#ffe0f0` `#fff0d8` `#c8c0f8` |
| Sand | `#fff0dc` `#f8d0c8` `#fffcf4` `#d8a0b0` |
| Lawn | `#90dcc4` `#b0f0d4` `#d8fce8` `#74c4b8` |
| Lawn edge | `#ff80b4` `#fff0f8` |
| Cotton candy tree | `#ffa8d0` `#ffd0e8` `#f888c0` |
| Daisy | `#ff80b8` `#fff08c` `#90b8ff` `#fff0a0` `#c898ff` `#ffd0e8` |
| Leaves | `#70d0b8` `#a0ecd0` `#e8fff0` |
| Cockatoo | `#fffcfa` `#ffe8ee` `#ffffff` `#fffafa` |
| Accents | `#ff88b8` `#fffcf0` `#98d0ff` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#f0d0fc` above and `#c0a8b8` below, intensity 0.7, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 10 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the beach ball | 30 to 33 mm |
| 9 s | Cockatoo | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Daisy | Slides past the close-up flower | Flower, then the beach ball, then the flower | 33 mm |
| 23 s | Cotton candy tree | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Giant ice cream, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the beach ball, then the giant ice cream | 29 mm |
| 37 s | Giant ice cream | Moves in an arc around it and rises | Beach ball, then the giant ice cream | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the beach ball | 28 to 33 mm |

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
