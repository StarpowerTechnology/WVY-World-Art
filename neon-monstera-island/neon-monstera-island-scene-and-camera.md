# Neon Monstera Isle: scene and camera

A lime green sky over a hot pink sea. Lovebirds fly past an island with pink palms, all crocheted from yarn.

![Preview](neon-monstera-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,745 stitches for sand, lawn and shoreline |
| Pink palm 1 | At -0.35, -1 in x and z. Set height 4.35, crown radius about 2.45. 513 stitches |
| Pink palm 2 | At 2.55, -0.8 in x and z. Set height 2.95, crown radius about 1.95 |
| Pink palm 3 | At 1.95, -3 in x and z. Set height 2.2, crown radius about 1.4 |
| Pink palm 4 | At -3.95, -1.3 in x and z. Set height 2.05, crown radius about 1.4 |
| Beach umbrella | At -1.95, 1.05 in x and z. A round canopy with 12 panels in two colours, a coloured cord along the rim, thin ribs, a wooden pole and a small wooden knob on top. It tilts gently in the wind. |
| Beach ball | At -0.85, 2.05. A beach ball with ten panels in two colours and a small cap on top. |
| Beach towel | On the lawn in front of the umbrella, with stripes and a fringe |
| Hibiscus | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Five wide ruffled petals with a long centre column and nine small knots on it. |
| Lovebird | A flock of 6. 1,496 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#fcffc0` `#d8fc80` `#9cec70` `#40c890` `#109090` |
| Glow | `#ffffb0` `#ffffff` |
| Sea, deep to crest | `#b01868` `#e83c8c` `#ffa0c8` |
| Foam | `#dddddb` |
| Clouds | `#fff0f8` `#ffd0e4` `#b0e0b0` |
| Sand | `#fff0b0` `#f0d068` `#fffce0` `#c0a040` |
| Lawn | `#40b028` `#6cdc30` `#b8fc50` `#2c8828` |
| Lawn edge | `#f02888` `#ff98c8` |
| Pink palm | `#18a060` `#40d870` `#d0ff60` `#107050` |
| Hibiscus | `#ff30a0` `#fff040` `#ff7030` `#fff080` `#fff0f8` `#ff50a0` |
| Leaves | `#10a058` `#48dc68` `#e0ff70` |
| Lovebird | `#40d848` `#b0f048` `#ffb03c` `#ff5c30` |
| Accents | `#20c878` `#ffffe0` `#ff3c98` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#e0ff60`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#d0f8a0` above and `#d06090` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 8 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the beach ball | 30 to 33 mm |
| 9 s | Lovebird | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Hibiscus | Slides past the close-up flower | Flower, then the beach ball, then the flower | 33 mm |
| 23 s | Pink palm | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Beach umbrella, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the beach ball, then the beach umbrella | 29 mm |
| 37 s | Beach umbrella | Moves in an arc around it and rises | Beach ball, then the beach umbrella | 30 mm |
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
