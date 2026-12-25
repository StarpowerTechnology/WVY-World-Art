# Macaw Jungle Isle: scene and camera

A humid green morning with an emerald sea. Scarlet macaws fly past an island with banana plants, all crocheted from yarn.

![Preview](macaw-jungle-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.5. 23,889 stitches for sand, lawn and shoreline |
| Banana plant 1 | At 0.6, -1.5 in x and z. Set height 4.5, crown radius about 2.1. 4,559 stitches |
| Banana plant 2 | At -1.5, -1.7 in x and z. Set height 3.6, crown radius about 1.75 |
| Banana plant 3 | At -3.2, -0.6 in x and z. Set height 2.6, crown radius about 1.4 |
| Banana plant 4 | At 2.6, -2 in x and z. Set height 3.2, crown radius about 1.55 |
| Banana plant 5 | At 4.3, -0.9 in x and z. Set height 2.1, crown radius about 1.15 |
| Thatched hut | At 1.95, 1.05 in x and z. A round bamboo wall with a dark door, under a roof made of four rows of straw cords. A round knot closes the top. |
| Small drum | At 0.85, 2.05. One goblet drum with a zigzag pattern, a pale skin and laced cords. |
| Bird of paradise | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Five orange blades in a fan, two blue tongues and a long pointed beak. |
| Scarlet macaw | A flock of 6. 1,659 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#f4f8b8` `#b8ecb0` `#5cd0a8` `#20a098` `#0c6c78` |
| Glow | `#fff8a0` `#ffffc8` |
| Sea, deep to crest | `#04443c` `#088060` `#48d898` |
| Foam | `#dddddb` |
| Clouds | `#f8fcec` `#e4f0b8` `#98ccc0` |
| Sand | `#c8a470` `#9c7848` `#e0c898` `#6c5030` |
| Lawn | `#1c6428` `#2f8c34` `#64b83c` `#104420` |
| Lawn edge | `#6c3c1c` `#b87838` |
| Banana plant | `#1f7c30` `#54b43c` `#c0e058` |
| Bird of paradise | `#ff7a18` `#3048e0` `#ffa020` `#5038d8` `#ff5030` `#2868f0` |
| Leaves | `#107040` `#34a048` `#a8e058` |
| Scarlet macaw | `#e42620` `#f03828` `#ec2c22` `#f03024` `#f8f0e8` |
| Accents | `#e03028` `#ffd034` `#2060d0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#f0ff80`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#9ce4c8` above and `#4c7a30` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 8 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the small drum | 30 to 33 mm |
| 9 s | Scarlet macaw | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Bird of paradise | Slides past the close-up flower | Flower, then the small drum, then the flower | 33 mm |
| 23 s | Banana plant | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Thatched hut, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the small drum, then the thatched hut | 29 mm |
| 37 s | Thatched hut | Moves in an arc around it and rises | Small drum, then the thatched hut | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the small drum | 28 to 33 mm |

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
