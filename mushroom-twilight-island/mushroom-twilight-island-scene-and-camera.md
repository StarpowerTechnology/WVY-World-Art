# Mushroom Twilight Isle: scene and camera

A blue twilight with an orange horizon. Quetzals fly past an island with giant mushrooms, all crocheted from yarn.

![Preview](mushroom-twilight-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.3. 24,006 stitches for sand, lawn and shoreline |
| Giant mushroom 1 | At -2.2, -1 in x and z. Set height 4.3, crown radius about 2.35. 4,242 stitches |
| Giant mushroom 2 | At 0.5, -2.1 in x and z. Set height 3.3, crown radius about 1.85 |
| Giant mushroom 3 | At 3.8, -1.2 in x and z. Set height 2.6, crown radius about 1.6 |
| Giant mushroom 4 | At -4.3, 0.1 in x and z. Set height 1.7, crown radius about 1.05 |
| Mushroom house | At 1.95, 1.05 in x and z. A large red mushroom with white dots is the roof. The stem is the wall, with a wooden door, a gold knob, two glowing windows, a stone chimney and stepping stones. |
| Toadstools | At 0.85, 2.05. Three small toadstools of different heights, violet, orange and teal, with pale dots. |
| Bellflower | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Five joined petals that hang down like a bell. |
| Quetzal | A flock of 6. 1,504 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second, with small wool stars |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#f0b080` `#c08898` `#6c70a0` `#385080` `#1c2c58` |
| Glow | `#ffd8a0` `#ffecc0` |
| Sea, deep to crest | `#0c2c40` `#185868` `#5cb0a0` |
| Foam | `#dddddb` |
| Clouds | `#d8c4d0` `#e8ac90` `#5c6898` |
| Sand | `#b89880` `#8c7060` `#d8bca0` `#584848` |
| Lawn | `#2c5c40` `#447c4c` `#74a85c` `#1c4034` |
| Lawn edge | `#6c4838` `#b88860` |
| Giant mushroom | `#d82c30` `#fff4e0` `#7c48c8` `#f0d8ff` `#f08c28` `#fff0c8` `#2c98a0` `#d8fff0` |
| Bellflower | `#7c8cff` `#e8f0ff` `#c880ff` `#ffe0ff` `#60d0e8` `#f0ffff` |
| Leaves | `#287050` `#54a068` `#a8dc80` |
| Quetzal | `#18b078` `#e82434` `#20c088` `#28cc88` |
| Accents | `#e83a78` `#f8e6c8` `#f79ab8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#88a0c8` above and `#506848` below, intensity 0.8, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 5 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 0, 3.5, 17, reached at 6 s | Near water, then the toadstools | 30 to 33 mm |
| 9 s | Quetzal | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Bellflower | Slides past the close-up flower | Flower, then the toadstools, then the flower | 33 mm |
| 23 s | Giant mushroom | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Mushroom house, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the toadstools, then the mushroom house | 29 mm |
| 37 s | Mushroom house | Moves in an arc around it and rises | Toadstools, then the mushroom house | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 0, 3.5, 17 | Shore, then the toadstools | 28 to 33 mm |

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
