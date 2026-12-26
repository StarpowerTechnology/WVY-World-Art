# Cranes dancing in the marsh: scene and camera

A pair of stitched yarn red-crowned cranes dances in a snowy marsh. They are white with black necks, black wing edges and a red cap. They bow with half-open wings, leap with their long legs dangling, and toss a dry reed into the air. Then they stand tall and call together with their bills pointed up. Frosted reeds, silver trees and a thin blue stream surround them, and light snow falls. The sun stands in a sky of pale apricot, silver and light blue brush strokes.

![Preview](cranes-dancing-in-the-marsh-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Red-crowned cranes | Two, scaled 1.0 and 0.95. They circle each other once in 66 seconds, 0.86 from the middle |
| Dance reed | One, picked up at 25 seconds, thrown at 27.2, landing at 30.6 |
| Frosted reeds | Up to 84 clumps, all at least five units from the middle |
| Stream | A thin winding band behind the dancers, with ice along the edges |
| Snow | Knitted drifts with loose frost threads |
| Falling snow | 620 flakes that travel with the camera |
| Silver trees | About 60 in a ring 24 to 37 away |
| Far hills | A pale rim 50 away |
| Sun | At 6, 13, -60, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.5 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| white | `#ffffff` `#fbfafc` `#f6f5f9` `#fffcf6` |
| ink1 | `#1a1a20` `#24242b` `#121217` `#2c2b33` |
| red1 | `#e0242c` `#ee3a38` `#c91a26` |
| horn | `#8f8c6a` `#a09c78` `#7f7c5e` |
| slate | `#2f2f36` `#3a3a42` `#26262d` |
| straw1 | `#d8bd86` `#c9aa6e` `#e8d2a2` |
| drift | `#fdfdff` `#f1f3fb` `#e8ecf8` `#faf4f4` |
| shade | `#c3cfe6` `#cdd5ea` `#d5cfe2` |
| straw | `#d9c193` `#c8ac78` `#e6d3ac` `#b99b69` |
| frost | `#ffffff` `#f0f5ff` `#e4ecfb` |
| silver1 | `#b9c3d2` `#c8d0dc` `#a9b5c8` `#d6dbe4` |
| Sky, horizon to top | `#ffe0bd` `#fbd3b2` `#efd6cc` `#d6dbe2` `#b4d2ea` `#93bfe3` |
| Sky near the sun | `#fff2d8` `#ffd6a4` |
| Accent strokes | `#fff0e0` `#cfd8e4` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe8cf`, intensity 2.8, from (5,8,-3), 2048 px soft shadows |
| Fill light | `#cfe0ff`, intensity 1.5, from (-6,4,5), no shadow |
| Sky and ground light | `#dfe8fa` above, `#c9c3d2` below, intensity 1.6 |
| Fog | `#e4e0e2`, from 11 to 52 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Bow:** both bow twice from 7 seconds and once more at 54, wings half open.
- **Leap:** seven leaps each, at 14 to 22 and 42 to 53 seconds. Each lasts 1.45 seconds and reaches 0.78 high.
- **Toss:** one picks up the reed and throws it. Both follow it with their eyes.
- **Call:** from 33 to 40 and 58 to 62 they stand tall, bills up, and call in turn. You can see their breath.
- **Snow puffs:** fly up at every take-off and landing.
- **Snowflakes:** sink slowly on a light wind.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera makes one slow circle around the cranes while they circle the other way. They bow from 7 seconds, leap from 14, toss the reed at 27 and call at 33. More leaps follow from 42, then a last bow and a second call at 59.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.48, 0.95, 4.57 | Both cranes | The nearer crane | 42° |
| 7 s | -1.73, 0.85, 3.26 | Both cranes | The nearer crane | 42° |
| 12.5 s | -2.8, 0.76, 1.75 | Both cranes | The nearer crane | 42° |
| 17 s | -3.91, 0.46, -0.14 | Both cranes | The nearer crane | 48° |
| 22.5 s | -2.75, 0.71, -2.15 | Both cranes | The nearer crane | 44° |
| 25 s | -2.23, 0.95, -2.96 | Both cranes | The nearer crane | 46° |
| 26.8 s | -1.4, 1.07, -2.64 | The reed | Bill with the reed | 44° |
| 29 s | -0.82, 0.79, -3.3 | The reed | The reed | 50° |
| 33.5 s | 0.62, 0.79, -3.54 | Both, upper half | First crane's head | 42° |
| 38.5 s | 1.63, 0.95, -2.41 | Both, upper half | The nearer crane | 42° |
| 42.5 s | 3.42, 0.6, -1.67 | Both cranes | The nearer crane | 46° |
| 48 s | 3.84, 0.41, 1.1 | Both cranes | The nearer crane | 48° |
| 53 s | 2.48, 0.75, 2.75 | Both cranes | The nearer crane | 44° |
| 58.5 s | 1.44, 1.01, 2.96 | Both, upper half | The nearer crane | 42° |
| 66 s | Back to the start | Both cranes | The nearer crane | 42° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the sun (3.4 s), the stream (24 s), second crane's head (35.8 s), frosted reeds (40.6 s), the sun (61.8 s). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
- **Phones:** tall screens get a wider lens by themselves.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves smoothly to whatever is under the pointer, even while the film plays |
| Scroll, or pinch on a trackpad | Zoom from 17 mm to 340 mm telephoto; the camera stays where it is |
| Shift + scroll | Aperture from f/1.2 to f/22 |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, two fingers to move |

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
