# Baobab Savanna Isle: scene and camera

A golden savanna sunset. Hornbills fly past an island with baobabs, all crocheted from yarn.

![Preview](baobab-savanna-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 11.3 deep. The middle rises to about 1.6. 24,369 stitches for sand, lawn and shoreline |
| Baobab 1 | At 1.3, -1.1 in x and z. Set height 4.7, crown radius about 3. 4,811 stitches |
| Baobab 2 | At -3.8, -1.4 in x and z. Set height 2.3, crown radius about 1.45 |
| Baobab 3 | At 4.4, 0 in x and z. Set height 1.6, crown radius about 1 |
| Drums | At -1.95, 1.05 in x and z. Three goblet drums in different sizes and patterns, with pale skins and laced cords. A beater rests on the tallest. |
| Nest with eggs | At -0.85, 2.05. A nest of 90 thin twigs laid in a ring, with three speckled eggs inside. |
| Protea | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Two rings of stiff pointed petals, 24 in all, around a large soft centre. |
| Hornbill | A flock of 5. 1,876 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffd870` `#ffb050` `#f08850` `#b86874` `#6c4c7c` |
| Glow | `#fff09c` `#fff8bc` |
| Sea, deep to crest | `#243c5c` `#3c6880` `#e0b080` |
| Foam | `#dddddb` |
| Clouds | `#ffe0b0` `#ffb478` `#b88090` |
| Sand | `#e0a860` `#c08038` `#f4cc88` `#8c5830` |
| Lawn | `#b08c30` `#d0ac44` `#eccc68` `#887024` |
| Lawn edge | `#803c1c` `#e08c3c` |
| Baobab | `#708c30` `#a0b048` `#4c6828` |
| Protea | `#f07080` `#fff0d8` `#f8a868` `#c84858` `#e04c70` `#ffdcc0` |
| Leaves | `#a08c38` `#ccb450` `#f0dc80` |
| Hornbill | `#24222a` `#f8f4ec` `#f8f0e0` `#2a2830` `#f07040` |
| Accents | `#c04c20` `#f0d8a0` `#203c50` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#e8b090` above and `#907038` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 24 degrees left of straight ahead and 5 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the nest with eggs | 30 to 33 mm |
| 9 s | Hornbill | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Protea | Slides past the close-up flower | Flower, then the nest with eggs, then the flower | 33 mm |
| 23 s | Baobab | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Drums, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the nest with eggs, then the drums | 29 mm |
| 37 s | Drums | Moves in an arc around it and rises | Nest with eggs, then the drums | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the nest with eggs | 28 to 33 mm |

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
