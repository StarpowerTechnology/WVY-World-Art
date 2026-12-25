# Eagle Pines Isle: scene and camera

A calm golden morning over a teal lake-like sea. Bald eagles fly past an island with pine trees, all crocheted from yarn.

![Preview](eagle-pines-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.6. 23,900 stitches for sand, lawn and shoreline |
| Pine tree 1 | At 0.6, -1.5 in x and z. Set height 4.5, crown radius about 2.1. 734 stitches |
| Pine tree 2 | At -1.5, -1.7 in x and z. Set height 3.6, crown radius about 1.75 |
| Pine tree 3 | At -3.2, -0.6 in x and z. Set height 2.6, crown radius about 1.4 |
| Pine tree 4 | At 2.6, -2 in x and z. Set height 3.2, crown radius about 1.55 |
| Pine tree 5 | At 4.3, -0.9 in x and z. Set height 2.1, crown radius about 1.15 |
| Tent | At 1.95, 1.05 in x and z. A ridge tent with orange sides and one pale stripe, open flaps at the front, a dark inside, coloured seams and two guy ropes. |
| Campfire | At 0.85, 2.05. Leaning logs inside a ring of stones, with a flame made of tapered cords that change from yellow to red. The flame stretches and flickers. |
| Lupine | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Seven upright spikes, each covered by forty small stitches in a spiral. |
| Bald eagle | A flock of 5. 2,105 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffe8c0` `#f4d4b0` `#9cc0d0` `#4c8cb4` `#285888` |
| Glow | `#fff0b8` `#fff8d4` |
| Sea, deep to crest | `#083c48` `#146470` `#48a8a0` |
| Foam | `#dddddb` |
| Clouds | `#f2ece4` `#eed2b4` `#b4bbd0` |
| Sand | `#b8a488` `#907c64` `#d4c4a4` `#60503c` |
| Lawn | `#4c6c2c` `#6c903c` `#9cb858` `#385424` |
| Lawn edge | `#6c4424` `#a87444` |
| Pine tree | `#1c5034` `#347448` `#5c9c54` |
| Lupine | `#4858e0` `#a8b8ff` `#e058a8` `#ffc0e0` `#f4f0ff` `#c8b8f8` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| Bald eagle | `#5c3c28` `#4c3224` `#f8f4ec` `#ffffff` |
| Accents | `#e87828` `#fff0d0` `#2c6c78` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#a8cdf5` above and `#6a7a48` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 8 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to -1, 3.6, 17.5, reached at 6 s | Near water, then the campfire | 30 to 33 mm |
| 9 s | Bald eagle | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Lupine | Slides past the close-up flower | Flower, then the campfire, then the flower | 33 mm |
| 23 s | Pine tree | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Tent, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the campfire, then the tent | 29 mm |
| 37 s | Tent | Moves in an arc around it and rises | Campfire, then the tent | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to -1, 3.6, 17.5 | Shore, then the campfire | 28 to 33 mm |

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
