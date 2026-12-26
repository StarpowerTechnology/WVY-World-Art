# Musk oxen in the storm: scene and camera

Six musk oxen stand hip to hip in a circle, facing out into a snowstorm, with two short-legged calves safe in the middle. Their dark brown hair hangs like skirts to their pale stockings and every lock blows sideways with the gusts. Pale horns join over the brow, curve down past the cheeks and hook up into dark tips. Snow settles on their backs stitch by stitch until one shakes and throws it off. Four depths of driven snow cross a sky of steel blue and white brush strokes, with a warm glow round the sun behind the clouds.

![Preview](musk-oxen-in-the-storm-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Oxen | Six, in a ring 2.2 from the middle, each 60 degrees from the next, facing out. About 1.8 tall. Dark brown coats, skirts to the ankles, pale horns with dark tips |
| Calves | Two, side by side in the middle, about 0.9 tall, facing the gap between two adults |
| Stones | Up to 16, half buried, 6.5 to 20 from the middle |
| Falling snow | 6,000 flakes in four boxes that move with the camera |
| Sun | At -9, 17, -72, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.6 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| umber | `#4d3527` `#5b4030` `#3f2b21` `#684a36` |
| dusk | `#3a2820` `#453026` |
| saddle | `#b59a78` `#a58a69` `#c4aa88` |
| stocking | `#d8cbb4` `#c9b99f` |
| horn | `#e2d3b0` `#d4c29b` `#eee0c2` |
| tine | `#3a3230` `#4a403c` |
| jet | `#18110f` |
| snowy | `#ffffff` `#f2f6fc` `#e8eff8` |
| drift | `#fbfcff` `#eaf0f8` `#dce6f2` `#f4f3f6` |
| shade | `#b3c3d8` `#bfcbdf` |
| stone | `#6d7480` `#7d8490` |
| Sky, horizon to top | `#dfe5ea` `#c3cfda` `#93a8bd` `#6f8aa6` `#56708f` |
| Sky near the sun | `#ffe3b0` `#ffc98a` |
| Accent strokes | `#ffffff` `#8fa3b8` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe9cc`, intensity 2.2, from (-3,8,-6), 2048 px soft shadows |
| Fill light | `#e8f0fa`, intensity 1.7, from (3,5,9), no shadow |
| Sky and ground light | `#d3e0ee` above, `#b7c4d6` below, intensity 1.9 |
| Fog | `#c2cdd8`, from 4.5 to 34 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Oxen:** breathe, sway, stamp, and turn their low heads. Each one shakes at its own second: 8.6, 17, 25, 33.5, 41.5 and 50.
- **Hair:** one gust pushes every lock sideways, more at the tip, with a fast flutter on top.
- **Snow on the backs:** settles stitch by stitch for about 30 seconds, then flies off in 70 clumps when that ox shakes.
- **Calves:** nuzzle, shiver, and look up when the camera arrives.
- **Breath:** curls of white yarn, carried off by the wind.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 64 second loop. The camera pushes through the snow from 14 metres with heavy handheld shake and reaches the nearest face at 17 seconds. That ox shakes the snow off at 25. The camera then climbs over their backs at 35 and comes down between two of them to the calves at 45, looks at each one, and backs out again.

The film is 64 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.6, 0.96, 14.49 | The ring | An ox facing the camera | 36° |
| 9 s | 1.07, 0.94, 9.61 | The ring | An ox facing the camera | 34° |
| 17 s | 0.49, 1.03, 6.63 | An ox facing the camera | An ox facing the camera | 30° |
| 23 s | -0.68, 1.07, 5.56 | An ox facing the camera | An ox facing the camera | 27° |
| 29 s | 1.5, 0.97, 5.52 | Long skirt of hair | An ox facing the camera | 32° |
| 34.5 s | 1.24, 2.12, 4.68 | Snow on a back | Snow on a back | 40° |
| 39.5 s | 1.13, 2.5, 2.02 | Both calves | Both calves | 44° |
| 45 s | 0.76, 1.37, 1.33 | First calf | First calf | 38° |
| 50.5 s | 0.79, 1.21, 1.31 | Second calf | Second calf | 34° |
| 55 s | 1.09, 2.58, 2.09 | Both calves | Both calves | 48° |
| 59 s | 1.01, 2.6, 6.49 | The ring | Ox across the ring | 42° |
| 64 s | Back to the start | The ring | An ox facing the camera | 36° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun (3 s), ox on the left (11.5 s), horns (20 s), ox on the right (26 s), ox across the ring (36.8 s), ox across the ring (47.6 s). The head turns first and focus follows about a third of a second later.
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
