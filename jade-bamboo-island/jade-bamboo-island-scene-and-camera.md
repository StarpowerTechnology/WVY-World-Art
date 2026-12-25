# Jade Bamboo Isle: scene and camera

A misty jade green morning. Mandarin ducks fly past an island with clumps of bamboo, all crocheted from yarn.

![Preview](jade-bamboo-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 1.9. 23,401 stitches for sand, lawn and shoreline |
| Bamboo grove 1 | At 0.6, -1.5 in x and z. Set height 4.5, crown radius about 2.1. 5,902 stitches |
| Bamboo grove 2 | At -1.5, -1.7 in x and z. Set height 3.6, crown radius about 1.75 |
| Bamboo grove 3 | At -3.2, -0.6 in x and z. Set height 2.6, crown radius about 1.4 |
| Bamboo grove 4 | At 2.6, -2 in x and z. Set height 3.2, crown radius about 1.55 |
| Bamboo grove 5 | At 4.3, -0.9 in x and z. Set height 2.1, crown radius about 1.15 |
| Stone pagoda | At 1.95, 1.05 in x and z. A six-sided stone lantern tower with a round foot, three curved roofs that get smaller upward, turned-up corners and a gold tip. Warm lamps glow inside. |
| Teapot | At 0.85, 2.05. A round teapot with a contrasting band, lid knob, spout and handle, and two small cups of green tea beside it. |
| Lotus | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Three rings of pointed petals, 23 in all, that rise towards the middle. |
| Mandarin duck | A flock of 5. 1,562 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#f0f0dc` `#dcecd4` `#b4dcc8` `#80bcb0` `#548c8c` |
| Glow | `#fcf8dc` `#ffffec` |
| Sea, deep to crest | `#1c5850` `#3c8c7c` `#a0d8bc` |
| Foam | `#dddddb` |
| Clouds | `#f8faf0` `#e8ecd8` `#b0ccc4` |
| Sand | `#dcd6c0` `#b8b094` `#f0ecdc` `#808068` |
| Lawn | `#5c8c4c` `#7cac60` `#a8cc80` `#447040` |
| Lawn edge | `#3c5c4c` `#90b890` |
| Bamboo grove | `#5c9c48` `#98c860` `#3c7038` |
| Lotus | `#f890b0` `#ffd850` `#fff4f4` `#ffd850` `#f0b8d8` `#f8e880` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| Mandarin duck | `#7c5838` `#f8ece0` `#6c3088` `#f0a040` `#fff4e8` |
| Accents | `#e83a78` `#f8e6c8` `#f79ab8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#c8e4d8` above and `#70805c` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 10 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 2, 4.8, 17, reached at 6 s | Near water, then the teapot | 30 to 33 mm |
| 9 s | Mandarin duck | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Lotus | Slides past the close-up flower | Flower, then the teapot, then the flower | 33 mm |
| 23 s | Bamboo grove | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Stone pagoda, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the teapot, then the stone pagoda | 29 mm |
| 37 s | Stone pagoda | Moves in an arc around it and rises | Teapot, then the stone pagoda | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 2, 4.8, 17 | Shore, then the teapot | 28 to 33 mm |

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
