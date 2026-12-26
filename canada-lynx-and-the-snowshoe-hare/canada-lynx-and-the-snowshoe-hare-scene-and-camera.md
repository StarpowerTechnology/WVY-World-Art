# Canada lynx and the snowshoe hare: scene and camera

A Canada lynx with silver fur, a ruffed face, black ear tufts and wide furry paws follows a snowshoe hare's tracks through snowy spruces. The white hare sits very still in front of a snow-covered log, out of the lynx's sight, with only its ears twitching. A loaded branch lets its snow slide off, and the hare bolts in nine zigzag jumps, leaving fresh tracks. The sun hangs low between the trees in a sky of pale jade, gray and rose brush strokes. Animals, trees and snow are stitched yarn.

![Preview](canada-lynx-and-the-snowshoe-hare-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Canada lynx | One, about 1.3 long. It walks along a curved trail of about 13 units |
| Snowshoe hare | One, sitting behind the log until 35 seconds |
| Fallen log | 3.3 long, in the middle of the scene |
| Loaded bough | One branch on the left, 1.75 long, that drops its snow at 33.6 seconds |
| Spruces | Eleven detailed ones round the clearing and up to 40 further off |
| Prints | Three sets: the old trail of the hare, the lynx's own, and the ones the hare leaves as it flees |
| Falling snow | 800 flakes in a box that moves with the camera |
| Sun | At 5, 15, -62, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.6 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| drift | `#fbfdfd` `#eef4f3` `#e2ebec` `#f6f3f2` |
| shade | `#b3c3cb` `#c0cdd2` |
| pine | `#5f7f75` `#536f67` `#70897f` `#48625b` `#849b91` |
| bark | `#5e4f4d` `#6c5b57` `#4d4040` |
| soot | `#121014` `#1c181c` |
| silver | `#bfc2c8` `#adb1b9` `#d3d5d9` `#9da2ab` `#c8c1b8` |
| frost | `#f2f1ee` `#e6e6e4` `#faf8f4` |
| sand | `#cbbfb0` `#bdb0a1` |
| nose | `#b9807c` `#a8716e` |
| milk | `#ffffff` `#f8f8f6` `#eef1f2` `#fdf9f5` |
| petal | `#e9c2bd` `#dfb3ae` |
| Sky, horizon to top | `#f2c3c0` `#e6c9c8` `#cdd0cd` `#b3d6c6` `#9cc4b6` `#8ba9a6` |
| Sky near the sun | `#fbe3da` `#f4cfc9` |
| Accent strokes | `#f7ded6` `#a7b4b4` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe6d6`, intensity 2.3, from (-5,8,5), 2048 px soft shadows |
| Fill light | `#bfdcd6`, intensity 1.2, from (6,4,6), no shadow |
| Sky and ground light | `#cfe0da` above, `#ada3ad` below, intensity 1.5 |
| Fog | `#ccd5d1`, from 9 to 48 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Lynx:** walks, sniffs the prints at 9 seconds, looks up at 19, creeps low from 24, jumps the log at 36, lands, skids and gives up.
- **Hare:** still as a stone, only its ears move. At 35 it leaves in nine zigzag bounds of 0.4 seconds each.
- **The bough:** its snow slides to the tip, falls and bursts into powder, and the branch springs up and swings. That is what warns the hare.
- **After:** the lynx sits, shakes its head, looks into the camera and walks off.
- **Snow:** chips fly from every landing.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. It starts on the sun over the treetops and comes down to the trail, where the lynx sniffs the tracks. It passes over the log to the hare at 21 seconds. Then focus goes from the hare to the lynx at 27, back to the hare at 30 and to the lynx again at 33. Snow drops from the branch at 34, the hare bolts at 35, and the lynx leaps the log at 36. The lynx stops, watches it go, and walks on after it.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.6, 1.26, -5.41 | Tops of the spruces | The sun | 44° |
| 4 s | -0.37, 1.21, -5.92 | Tracks of the hare | Lynx | 40° |
| 10.5 s | -1.15, 0.61, -5 | Face of the lynx | Face of the lynx | 34° |
| 14.5 s | 0.54, 0.62, -2.6 | Lynx | Lynx | 36° |
| 19.5 s | 0.6, 0.77, 2.39 | Hare | The log | 38° |
| 23 s | 0.73, 0.35, 2.03 | Face of the hare | Ears of the hare | 27° |
| 27 s | 0.4, 0.67, 2.75 | Lynx and hare | Face of the lynx | 27° |
| 30.4 s | 0.47, 0.67, 2.64 | Lynx and hare | Face of the hare | 27° |
| 33.6 s | 0.24, 0.69, 3.3 | Lynx and hare | Face of the lynx | 42° |
| 35 s | 0.27, 0.7, 3.41 | The running hare | Hare | 42° |
| 36.6 s | 0.5, 0.62, 3.9 | The running hare | The running hare | 31° |
| 39.4 s | 0.89, 0.62, 3.81 | The running hare | Lynx | 40° |
| 43 s | 3.61, 0.54, 2.72 | Lynx | Face of the lynx | 32° |
| 47 s | 3.66, 0.61, 2.11 | Face of the lynx | Eye of the lynx | 22° |
| 51.5 s | 3.79, 0.65, 2.6 | Lynx | Face of the lynx | 32° |
| 57 s | 2.59, 0.89, 3.2 | Where the hare went | Lynx | 42° |
| 62 s | 0.09, 1.31, -1.8 | The sun | The sun | 46° |
| 66 s | Back to the start | Tops of the spruces | The sun | 44° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at face of the lynx (7 s), ears of the hare (16.8 s), snowy bough (32.9 s), where the hare went (41 s), the log (54 s). The head turns first and focus follows about a third of a second later.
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
