# Ember Volcano Isle: scene and camera

A crimson sky over a dark red sea. Scarlet ibises fly past an island with dragon trees, all crocheted from yarn.

![Preview](ember-volcano-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 12 deep. The middle rises to about 1.9. 25,079 stitches for sand, lawn and shoreline |
| Dragon tree 1 | At 3, -0.6 in x and z. Set height 3.2, crown radius about 1.9. 2,500 stitches |
| Dragon tree 2 | At -4.5, -0.7 in x and z. Set height 2.2, crown radius about 1.35 |
| Dragon tree 3 | At 4.6, 0.3 in x and z. Set height 1.5, crown radius about 0.95 |
| Volcano | At -0.75, -1.1 in x and z. A steep dark cone with an open crater. Orange lava runs down in uneven streams, glowing cords shoot from the top, and seven smoke balls rise, grow and fade. |
| Fire crystals | At -0.85, 2.05. Three small six-sided crystals that lean apart and glow from inside. |
| Fire lily | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Six pointed petals that curl back, with a long centre column and nine small knots. |
| Scarlet ibis | A flock of 6. 1,661 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffa050` `#f05c38` `#b42c38` `#641c3c` `#2c1030` |
| Glow | `#ffc860` `#ffe48c` |
| Sea, deep to crest | `#1c1028` `#4c1c38` `#c84838` |
| Foam | `#e8b8a0` |
| Clouds | `#d07868` `#f08850` `#5c2c48` |
| Sand | `#4c4450` `#342e3c` `#6c5c68` `#241c28` |
| Lawn | `#5c2c38` `#7c3c3c` `#a85840` `#3c2030` |
| Lawn edge | `#ff6a1c` `#ffc040` |
| Dragon tree | `#d83820` `#ff7830` `#8c1c28` |
| Fire lily | `#ff5a18` `#ffe060` `#ffb020` `#ff4818` `#f02c3c` `#ffc840` |
| Leaves | `#8c2c30` `#d05830` `#ffa850` |
| Scarlet ibis | `#f43824` `#ff5838` `#f83c28` `#f04830` |
| Accents | `#ff5a20` `#ffc850` `#c82830` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffc498`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ff5a20`, intensity 4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#b05868` above and `#5c2820` below, intensity 0.8, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 5 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 1, 4.6, 18, reached at 6 s | Near water, then the fire crystals | 30 to 33 mm |
| 9 s | Scarlet ibis | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Fire lily | Slides past the close-up flower | Flower, then the fire crystals, then the flower | 33 mm |
| 23 s | Dragon tree | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Volcano, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the fire crystals, then the volcano | 29 mm |
| 37 s | Volcano | Moves in an arc around it and rises | Fire crystals, then the volcano | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 1, 4.6, 18 | Shore, then the fire crystals | 28 to 33 mm |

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
