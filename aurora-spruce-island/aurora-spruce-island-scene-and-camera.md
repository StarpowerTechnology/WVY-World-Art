# Aurora Spruce Isle: scene and camera

A cold night with green and violet curtains of aurora. Snowy owls fly past an island with snowy spruces, all crocheted from yarn.

![Preview](aurora-spruce-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,530 stitches for sand, lawn and shoreline |
| Snowy spruce 1 | At 0.6, -1.5 in x and z. Set height 4.5, crown radius about 2.1. 734 stitches |
| Snowy spruce 2 | At -1.5, -1.7 in x and z. Set height 3.6, crown radius about 1.75 |
| Snowy spruce 3 | At -3.2, -0.6 in x and z. Set height 2.6, crown radius about 1.4 |
| Snowy spruce 4 | At 2.6, -2 in x and z. Set height 3.2, crown radius about 1.55 |
| Snowy spruce 5 | At 4.3, -0.9 in x and z. Set height 2.1, crown radius about 1.15 |
| Snowman | At 1.95, 1.05 in x and z. Three stitched snowballs, a carrot nose, coal eyes, smile and buttons, a red and white scarf, a black top hat and two twig arms. |
| Gift box | At 0.85, 2.05. A square red box with a gold ribbon on each side and a double bow on the lid. |
| Crocus | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Six pointed petals that stand up in a narrow cup. |
| Snowy owl | A flock of 5. 2,264 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second, with small wool stars and moving aurora curtains |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#2f8a8c` `#1f5c7c` `#1c3a70` `#182456` `#0f1438` |
| Glow | `#5cb0a0` `#9adac0` |
| Sea, deep to crest | `#06243c` `#0e4a63` `#3fb0a8` |
| Foam | `#c4dce8` |
| Clouds | `#9ab8cc` `#7ec0b8` `#4a5f90` |
| Sand | `#b9cbdc` `#8fa8c4` `#e2ecf4` `#5f7c9c` |
| Lawn | `#dbe6f0` `#f6fafc` `#ffffff` `#b2c8dc` |
| Lawn edge | `#5a86b0` `#a8d4e8` |
| Snowy spruce | `#1f5a58` `#2f7c70` `#eef6fa` |
| Crocus | `#8a5ce0` `#ffb42e` `#c8a4ff` `#ffb42e` `#f4f0ff` `#ff9a2a` |
| Leaves | `#2c6e78` `#5aa0a0` `#d8f0f0` |
| Snowy owl | `#f8fafc` `#ffffff` |
| Accents | `#e83a78` `#f8e6c8` `#f79ab8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#d4e8ff`, intensity 2.6, from the front right, high |
| Rim light | Directional, `#5cffc0`, intensity 2.6, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#5a90c8` above and `#5a7a9a` below, intensity 0.9, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 33 degrees right of straight ahead and 13 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to -1.5, 3.7, 17, reached at 6 s | Near water, then the gift box | 30 to 33 mm |
| 9 s | Snowy owl | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Crocus | Slides past the close-up flower | Flower, then the gift box, then the flower | 33 mm |
| 23 s | Snowy spruce | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Snowman, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the gift box, then the snowman | 29 mm |
| 37 s | Snowman | Moves in an arc around it and rises | Gift box, then the snowman | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to -1.5, 3.7, 17 | Shore, then the gift box | 28 to 33 mm |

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
