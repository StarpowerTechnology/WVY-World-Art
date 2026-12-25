# Cactus Canyon Isle: scene and camera

A burnt orange desert sunset over turquoise water. Hummingbirds fly past an island with saguaro cacti, all crocheted from yarn.

![Preview](cactus-canyon-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 11.3 deep. The middle rises to about 1.9. 24,431 stitches for sand, lawn and shoreline |
| Saguaro cactus 1 | At -0.35, -1 in x and z. Set height 4.35, crown radius about 2.45. 7,446 stitches |
| Saguaro cactus 2 | At 2.55, -0.8 in x and z. Set height 2.95, crown radius about 1.95 |
| Saguaro cactus 3 | At 1.95, -3 in x and z. Set height 2.2, crown radius about 1.4 |
| Saguaro cactus 4 | At -3.95, -1.3 in x and z. Set height 2.05, crown radius about 1.4 |
| Tipi | At -1.95, 1.05 in x and z. A tall cone with a zigzag band, a dark doorway and eight poles that cross above the top. Small stitches close the front seam. |
| Campfire | At -0.85, 2.05. Leaning logs inside a ring of stones, with a flame made of tapered cords that change from yellow to red. The flame stretches and flickers. |
| Cactus flower | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Three rings of pointed petals, 23 in all, that rise towards the middle. |
| Hummingbird | A flock of 6. 1,620 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffd9a0` `#ffb070` `#f0805a` `#c85a58` `#8a4060` |
| Glow | `#ffe6a0` `#fff0b0` |
| Sea, deep to crest | `#0c5a64` `#178c8c` `#5cd6c0` |
| Foam | `#dddddb` |
| Clouds | `#ffe2c4` `#ffb890` `#d08880` |
| Sand | `#d98a54` `#b8603a` `#efb07a` `#8a4028` |
| Lawn | `#c06a3c` `#d8864a` `#eaa862` `#9c4c30` |
| Lawn edge | `#1f8a84` `#6ad0bc` |
| Saguaro cactus | `#2f7a50` `#5aa866` `#1f5a44` |
| Cactus flower | `#ff4a8c` `#ffe05a` `#ffc02e` `#ff7a2a` `#ff6a3a` `#ffe88a` |
| Leaves | `#4c8c7c` `#8cc0a4` `#d0e0b0` |
| Hummingbird | `#18a878` `#e8f0dc` `#e8207c` `#20b888` |
| Accents | `#e0563a` `#f6e2b8` `#1f8a84` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#f0a888` above and `#8a5a40` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 8 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the campfire | 30 to 33 mm |
| 9 s | Hummingbird | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Cactus flower | Slides past the close-up flower | Flower, then the campfire, then the flower | 33 mm |
| 23 s | Saguaro cactus | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Tipi, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the campfire, then the tipi | 29 mm |
| 37 s | Tipi | Moves in an arc around it and rises | Campfire, then the tipi | 30 mm |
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
