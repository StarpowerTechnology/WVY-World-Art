# Wisteria Dusk Isle: scene and camera

A violet dusk with a purple sea. Swallows fly past an island with wisteria trees, all crocheted from yarn.

![Preview](wisteria-dusk-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.1. 23,873 stitches for sand, lawn and shoreline |
| Wisteria tree 1 | At -1.3, -1.1 in x and z. Set height 4.7, crown radius about 3. 9,117 stitches |
| Wisteria tree 2 | At 3.8, -1.4 in x and z. Set height 2.3, crown radius about 1.45 |
| Wisteria tree 3 | At -4.4, 0 in x and z. Set height 1.6, crown radius about 1 |
| Tea table | At 1.95, 1.05 in x and z. A round table with a frilled cloth edge, a teapot, two cups on saucers and two padded stools. |
| Basket | At 0.85, 2.05. A woven basket in two browns with a thick rim and an arched handle, full of small wool balls. |
| Iris | Close-up plant at -0.55, 1.75, with smaller ones across the lawn. Three petals that fall outward and three that stand up. |
| Swallow | A flock of 6. 1,743 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second, with small wool stars |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffc8c0` `#f0a0cc` `#b878d8` `#7850b8` `#40308c` |
| Glow | `#ffe0c0` `#fff0d8` |
| Sea, deep to crest | `#281c60` `#503c98` `#c088e0` |
| Foam | `#dddddb` |
| Clouds | `#f8dcf0` `#f8b4c8` `#8c70c0` |
| Sand | `#dcc4d8` `#b494bc` `#f0e0ec` `#785c88` |
| Lawn | `#4c7c6c` `#6ca084` `#9cc8a4` `#385c5c` |
| Lawn edge | `#8848b8` `#dca0f0` |
| Wisteria tree | `#a868e0` `#d8a8f8` `#7840b8` |
| Iris | `#5838d0` `#ffd040` `#e088d8` `#fff0a0` `#f0e0ff` `#ffb840` |
| Leaves | `#3c7064` `#68a084` `#b0d8a8` |
| Swallow | `#3048c0` `#fff0dc` `#d8582c` `#3854c8` |
| Accents | `#9850d0` `#f8ecff` `#d8a0f0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.5, from the front right, high |
| Rim light | Directional, `#ffb45e`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#c490e8` above and `#685888` below, intensity 0.75, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees right of straight ahead and 6 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From -5.5, 1.5, 20, low over the water, up to 0, 4.3, 17, reached at 6 s | Near water, then the basket | 30 to 33 mm |
| 9 s | Swallow | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Iris | Slides past the close-up flower | Flower, then the basket, then the flower | 33 mm |
| 23 s | Wisteria tree | Looks up at the tallest tree from 4.6, 2.9, 5 to 0.2, 3.3, 5.9 | Tea table, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the basket, then the tea table | 29 mm |
| 37 s | Tea table | Moves in an arc around it and rises | Basket, then the tea table | 30 mm |
| 44 s | Return | From 8.5, 1.1, 9 over the water, up and back to 0, 4.3, 17 | Shore, then the basket | 28 to 33 mm |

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
