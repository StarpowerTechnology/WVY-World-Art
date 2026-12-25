# Puffin Lighthouse Isle: scene and camera

A cool grey-blue northern day. Puffins fly past an island with pine trees, all crocheted from yarn.

![Preview](puffin-lighthouse-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 11 deep. The middle rises to about 3. 24,832 stitches for sand, lawn and shoreline |
| Pine tree 1 | At 2.9, -1 in x and z. Set height 3, crown radius about 1.7. 419 stitches |
| Pine tree 2 | At 4.3, 0 in x and z. Set height 1.8, crown radius about 1.1 |
| Pine tree 3 | At -3.9, -1.2 in x and z. Set height 2.5, crown radius about 1.45 |
| Pine tree 4 | At 1.6, -2.7 in x and z. Set height 2.4, crown radius about 1.35 |
| Lighthouse | At -0.75, -1.1 in x and z. A tapering tower with red and white bands, a door, two windows, a dark gallery with a railing and a red cap. The lamp glows and two soft beams turn slowly. |
| Nest with eggs | At -0.85, 2.05. A nest of 90 thin twigs laid in a ring, with three speckled eggs inside. |
| Sea thrift | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Eighty short petals packed into a ball. |
| Puffin | A flock of 4. 1,697 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#e8ecec` `#c0d4e0` `#8cb0cc` `#5c84ac` `#3c5c88` |
| Glow | `#fff4d8` `#ffffec` |
| Sea, deep to crest | `#0c2c3c` `#1c5060` `#64a0a0` |
| Foam | `#dddddb` |
| Clouds | `#f0f2f4` `#e0dcd8` `#8c9cb4` |
| Sand | `#a8a49c` `#807c78` `#ccc8bc` `#54524f` |
| Lawn | `#4c7c40` `#70a050` `#a0c070` `#386038` |
| Lawn edge | `#5c5850` `#b0a890` |
| Pine tree | `#2c5c40` `#487c50` `#6c9c5c` |
| Sea thrift | `#f078a8` `#ffc0d8` `#f8f4f0` `#f0c8d0` `#d060b0` `#f8a8d8` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| Puffin | `#222429` `#ffffff` `#24262c` `#f8f8f8` `#202228` |
| Accents | `#d83028` `#f8f4ec` `#2c4c78` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0dc`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#b0c8dc` above and `#607058` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 9.5 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to -1.5, 3.4, 17.5, reached at 6 s | Near water, then the nest with eggs | 30 to 33 mm |
| 9 s | Puffin | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Sea thrift | Slides past the close-up flower | Flower, then the nest with eggs, then the flower | 33 mm |
| 23 s | Pine tree | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Lighthouse, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the nest with eggs, then the lighthouse | 29 mm |
| 37 s | Lighthouse | Moves in an arc around it and rises | Nest with eggs, then the lighthouse | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to -1.5, 3.4, 17.5 | Shore, then the nest with eggs | 28 to 33 mm |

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
