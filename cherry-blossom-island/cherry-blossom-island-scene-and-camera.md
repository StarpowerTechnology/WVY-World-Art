# Cherry Blossom Isle: scene and camera

A pink and lilac dawn. Red-crowned cranes fly past an island with cherry trees, all crocheted from yarn.

![Preview](cherry-blossom-island-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Island | Oval, about 16.2 wide and 10.7 deep. The middle rises to about 2.3. 24,014 stitches for sand, lawn and shoreline |
| Cherry tree 1 | At 2.2, -1 in x and z. Set height 4.3, crown radius about 2.35. 6,916 stitches |
| Cherry tree 2 | At -0.5, -2.1 in x and z. Set height 3.3, crown radius about 1.85 |
| Cherry tree 3 | At -3.8, -1.2 in x and z. Set height 2.6, crown radius about 1.6 |
| Cherry tree 4 | At 4.3, 0.1 in x and z. Set height 1.7, crown radius about 1.05 |
| Torii gate | At -1.95, 1.05 in x and z. Two red posts on dark feet carry two beams, a curved dark top beam and a gold plaque. A pale rope hangs between the posts with three paper-like tassels. |
| Lantern | At -0.85, 2.05. A dark lantern with a round base, six curved bars, a pointed roof and a carrying handle. The striped lamp inside gives off its own light. |
| Peony | Close-up plant at 0.55, 1.75, with smaller ones across the lawn. Three rings of ruffled petals, 21 in all, that close towards the middle. |
| Red-crowned crane | A flock of 4. 1,648 stitches each. One lap takes 24 seconds |
| Beach | Rocks on both sides, three seashells and two starfish |
| Sea | Seven waves of different length, real stitches near the camera and drawn stitches further away |
| Sky | Brush strokes of one size. A first coat of 11,000, then about 300 new ones every second |
| Clouds | Wool balls covered in loose curls, drifting slowly around the whole sky |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Sky, horizon to top | `#ffe3d2` `#ffc4cf` `#f2a0c0` `#c98ac8` `#8f74bd` |
| Glow | `#fff0cf` `#fff3d6` |
| Sea, deep to crest | `#4a3f7c` `#8a6bab` `#e7a3c4` |
| Foam | `#dddddb` |
| Clouds | `#fff0f2` `#ffd3d6` `#cdb4dc` |
| Sand | `#eed3c4` `#d6a89c` `#fae8dc` `#a07078` |
| Lawn | `#6f9a4a` `#98bd62` `#c7dc8c` `#4f7a3c` |
| Lawn edge | `#b85a70` `#f0a0b4` |
| Cherry tree | `#f7a8c4` `#ffd4e2` `#e77aa6` |
| Peony | `#e0407c` `#ffd25a` `#fff0f2` `#ffc94a` `#f58ab0` `#fff0a0` |
| Leaves | `#2f7a26` `#62a636` `#9cc648` |
| Red-crowned crane | `#faf9f6` `#f0ecea` `#26262c` `#f8f8f6` `#e02030` |
| Accents | `#e83a78` `#f8e6c8` `#f79ab8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe2d6`, intensity 3.5, from the front left, high |
| Rim light | Directional, `#ff9ab0`, intensity 2.4, low, from the side of the sun behind the island |
| Cool fill | Directional, `#9cc8ff`, intensity 0.7, from the other side |
| Sky and ground light | Hemisphere, `#f6c4e0` above and `#8a7a68` below, intensity 0.6, plus soft light taken from the sky colours |
| Shadows | 4096 px map, 2048 on phones. Edges get softer with distance |
| Sun | 28.5 degrees left of straight ahead and 8 degrees above the horizon |
| Finish | Bloom, neutral tone mapping, slight vignette and fine grain |

## Film

The film is 58 seconds long. Then the free camera starts. Lens is the focal length in millimetres on a 24 mm high frame.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Opening | From 5.5, 1.5, 20, low over the water, up to -2, 4, 17, reached at 6 s | Near water, then the lantern | 30 to 33 mm |
| 9 s | Red-crowned crane | Flies beside the nearest bird and falls slowly back | The bird's head | 31 mm |
| 16 s | Peony | Slides past the close-up flower | Flower, then the lantern, then the flower | 33 mm |
| 23 s | Cherry tree | Looks up at the tallest tree from -4.6, 2.9, 5 to -0.2, 3.3, 5.9 | Torii gate, crown, second tree | 25 mm |
| 30 s | Beach | Low along the sand | Starfish, then the lantern, then the torii gate | 29 mm |
| 37 s | Torii gate | Moves in an arc around it and rises | Lantern, then the torii gate | 30 mm |
| 44 s | Return | From -8.5, 1.1, 9 over the water, up and back to -2, 4, 17 | Shore, then the lantern | 28 to 33 mm |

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
