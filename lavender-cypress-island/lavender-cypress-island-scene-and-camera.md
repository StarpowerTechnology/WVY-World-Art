# Lavender Cypress Isle: scene and camera

A pale lilac evening over a violet-blue sea. Bee-eaters fly past an island with cypresses, all crocheted from yarn.

![Preview](lavender-cypress-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.3. 24,214 stitches for sand, lawn and shoreline |
| Cypress 1 | At -0.6, -1.5 in x and z. Set height 4.5, crown radius about 2.1. 4,776 stitches |
| Cypress 2 | At 1.5, -1.7 in x and z. Set height 3.6, crown radius about 1.75 |
| Cypress 3 | At 3.2, -0.6 in x and z. Set height 2.6, crown radius about 1.4 |
| Cypress 4 | At -2.6, -2 in x and z. Set height 3.2, crown radius about 1.55 |
| Cypress 5 | At -4.3, -0.9 in x and z. Set height 2.1, crown radius about 1.15 |
| Beehives | At -1.95, 1.05 in x and z. Three coiled straw hives of different sizes stand on wooden tables. Seven small bees circle around them. |
| Basket | At -0.85, 2.05. A woven basket in two browns with a thick rim and an arched handle, full of small wool balls. |
| Lavender | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Seven upright spikes, each covered by forty small stitches in a spiral. |
| Bee-eater | A flock of 5. 1,677 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#fff0c8` `#f4d0d8` `#c4b4ec` `#9090e0` `#6468c0` |
| Glow | `#ffecb0` `#fff4cc` |
| Sea, deep to crest | `#2c3484` `#5060b8` `#a8b0f0` |
| Foam | `#dddddb` |
| Clouds | `#fcf4f8` `#f8dcd8` `#b8b0e0` |
| Sand | `#eadcb8` `#ccb48a` `#f8f0d8` `#9a8464` |
| Lawn | `#8a9a5c` `#acb878` `#d0d49c` `#6c7c4c` |
| Lawn edge | `#6a4ca8` `#b89ae8` |
| Cypress | `#2c5a3c` `#4a7c50` `#1c4030` |
| Lavender | `#7a48d0` `#b48cf4` `#9a5ce0` `#d4b4ff` `#5c3cb8` `#9a80ec` |
| Leaves | `#6c8c5c` `#9cb47c` `#c8d8a0` |
| Bee-eater | `#c87030` `#40c4c8` `#ffcc28` `#a84c28` |
| Accents | `#e83a78` `#f8e6c8` `#f79ab8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#c8b8f4` above and `#7a7a50` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 9 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the basket | 30 to 33 mm |
| 9 s | Bee-eater | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Lavender | Slides past the close-up flower | Flower, then the basket, then the flower | 33 mm |
| 23 s | Cypress | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Beehives, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the basket, then the beehives | 29 mm |
| 37 s | Beehives | Moves in an arc around it and rises | Basket, then the beehives | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the basket | 28 to 33 mm |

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
