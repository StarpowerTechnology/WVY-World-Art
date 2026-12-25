# Ivory Noir Isle: scene and camera

A black and white world with red as the only colour. Magpies fly past an island with white birches, all crocheted from yarn.

![Preview](ivory-noir-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,860 stitches for sand, lawn and shoreline |
| White birch 1 | At 0.6, -1.5 in x and z. Set height 4.5, crown radius about 2.1. 4,977 stitches |
| White birch 2 | At -1.5, -1.7 in x and z. Set height 3.6, crown radius about 1.75 |
| White birch 3 | At -3.2, -0.6 in x and z. Set height 2.6, crown radius about 1.4 |
| White birch 4 | At 2.6, -2 in x and z. Set height 3.2, crown radius about 1.55 |
| White birch 5 | At 4.3, -0.9 in x and z. Set height 2.1, crown radius about 1.15 |
| Chess pieces | At 1.95, 1.05 in x and z. A white king with a cross, a black queen with a ring of beads, and two pawns, one red and one white, stand on the lawn like statues. |
| Red pawn | At 0.85, 2.05. One red chess pawn with a round head, a collar and a wide foot. |
| Poppy | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Six very wide ruffled petals around a small round centre. |
| Magpie | A flock of 4. 1,513 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#f4f2ee` `#d8d6d4` `#a4a4a8` `#6c6c74` `#3c3c44` |
| Glow | `#ffffff` `#ffffff` |
| Sea, deep to crest | `#0c0c10` `#2c2c34` `#90909c` |
| Foam | `#f0f0ee` |
| Clouds | `#ffffff` `#eae8e4` `#8c8c98` |
| Sand | `#dcd8d0` `#aca8a4` `#f8f6f0` `#545050` |
| Lawn | `#24242a` `#3c3c44` `#606068` `#141418` |
| Lawn edge | `#e8e4dc` `#ffffff` |
| White birch | `#ecebe8` `#ffffff` `#b8b8bc` |
| Poppy | `#e01420` `#101014` `#f0f0ee` `#101014` `#c00c1c` `#18181c` |
| Leaves | `#2c2c32` `#5c5c64` `#b0b0b8` |
| Magpie | `#18181c` `#fcfaf6` `#1a1a1e` |
| Accents | `#141418` `#f8f6f0` `#e01420` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fffaf2`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffffff`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#d0d0e0`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#c8c8d0` above and `#606060` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 9 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the red pawn | 30 to 33 mm |
| 9 s | Magpie | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Poppy | Slides past the close-up flower | Flower, then the red pawn, then the flower | 33 mm |
| 23 s | White birch | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Chess pieces, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the red pawn, then the chess pieces | 29 mm |
| 37 s | Chess pieces | Moves in an arc around it and rises | Red pawn, then the chess pieces | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the red pawn | 28 to 33 mm |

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
