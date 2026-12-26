# Kingfisher above the brook: scene and camera

A stitched yarn kingfisher sits on a willow twig over a clear brook. It has an electric blue back, an orange chest, white neck patches, a long black bill and small red feet. It stares down, bobs its head and drops like a dart. It hits the water, catches a small silver fish and bursts back up. The twig bounces when it lands. Yellow irises, round stones and a weeping willow line the brook, and more small fish swim over the gravel. The sun shines in a sky of soft green, cream and blue brush strokes.

![Preview](kingfisher-above-the-brook-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Kingfisher | One, sitting on a willow twig 2.4 above the water, flying from 20.6 to 35.6 seconds |
| Silver fish | Ten. One is caught |
| Willow | On the left bank, with a bough over the water and a twig that bends |
| Yellow irises | Fifteen clumps on both banks |
| River stones | Over 200, on the bed and the banks |
| Brook | Clear knitted water over a gravel bed 1.5 deep |
| Water weed | Strands that lean with the current |
| Trees and hills | 30 round trees and a green ridge 57 away |
| Sun | At -1, 19, -60, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 7.9 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| azure | `#19a3f2` `#2dbcff` `#0c8ce4` `#52d2ff` |
| teal1 | `#0e6f9e` `#1181ab` `#0c5d82` `#1b90b8` |
| spot | `#7fe0fa` `#5fd0f2` |
| rust | `#f58a28` `#ea7a1c` `#fb9f45` `#dd6d18` |
| snow | `#fffdf6` `#f7f2ea` |
| jet | `#1d1f27` `#2b2e39` `#17181e` |
| coral | `#e8492f` `#f05e3e` |
| silver | `#dfe8ee` `#f4f8fa` `#c3d2dc` `#ffffff` |
| olive | `#6f8d84` `#5a7a78` `#88a298` |
| g | `#b9cbd2` `#d5e2e6` `#93aab0` |
| bark1 | `#7d6a4c` `#6b5a40` `#927d5b` `#5a4b36` |
| leafC | `#9fb95a` `#b4c86e` `#86a448` `#c6d484` `#74933f` |
| twigC | `#9a8a4c` `#b09c58` `#857540` |
| gravel | `#b9a882` `#9c9276` `#cdbd97` `#87836f` `#a88f68` `#d8ccab` |
| moss | `#8fae52` `#7c9c45` `#a5bf66` `#6b8a3d` `#b9c977` |
| damp1 | `#7d6a48` `#6c5c40` |
| flag | `#ffd21f` `#ffc40d` `#ffe04e` `#f7b500` |
| sword | `#6f9a4a` `#5c8a42` `#86ad58` `#4d7a3c` |
| throat1 | `#c9781a` `#b5651a` |
| weedC | `#4f8a4a` `#6aa256` `#3f7843` `#86b765` |
| haze | `#a9c7a8` `#b7cfae` `#9bbda6` |
| Sky, horizon to top | `#fbf0cf` `#f4eccb` `#d3e2b8` `#a9d2b8` `#83bfd2` `#5f9fcb` |
| Sky near the sun | `#fff6d6` `#fdeab0` |
| Accent strokes | `#fdf4da` `#9fcfd8` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#fff2d2`, intensity 2.9, from (5,9,5), 2048 px soft shadows |
| Fill light | `#cfe6e0`, intensity 1.4, from (-6,4,3), no shadow |
| Sky and ground light | `#dcead8` above, `#8a8a58` below, intensity 1.7 |
| Fog | `#d6dfc4`, from 13 to 58 units. The sun ignores it |
| Under water | Everything sinks into `#4f9486` with distance, 0.17 per unit |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Waiting:** the bird stares down, bobs and turns its head.
- **Dive:** at 20.6 seconds it drops and folds its wings; at 24.7 it hits the water with a splash.
- **Under water:** time slows down. It rows with half-closed wings among bubbles and takes the fish at 27.9.
- **Out:** it bursts through the surface at 31.3, circles back and lands at 35.6.
- **Meal:** it beats the fish on the twig three times, turns it round and swallows it at 46.6.
- **Twig:** sags, springs up when the bird leaves, and shakes when it lands.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera starts wide, moves in on the staring face at 11 seconds, and looks down over the bird's shoulder at 16. At 20.6 it drops beside the bird in slow motion, goes under the surface with it at 25, and sees the catch at 28. It comes back up at 31 and watches the bird circle and land at 36. The bird knocks the fish on the twig and swallows it at 46. The last shots drift past the irises and stones.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.9, 1.45, 4.1 | Twig and brook | Kingfisher | 46° |
| 6 s | 1.76, 2.19, 2.52 | Kingfisher | Its face | 34° |
| 11 s | 1.14, 2.5, 1.45 | Its face | Its eye | 24° |
| 16 s | -0.56, 3.04, 0.75 | The pool | Its face | 44° |
| 20 s | 0.75, 2.34, 2.35 | Kingfisher | Kingfisher | 38° |
| 23 s | 1.41, 1.81, 2.16 | Kingfisher | Kingfisher | 38° |
| 25.2 s | 2.11, 0.22, 2.27 | Kingfisher | Kingfisher | 40° |
| 28 s | 2.41, -0.55, 2.23 | Kingfisher | Its face | 42° |
| 30.9 s | 2.81, 0.15, 2.91 | Kingfisher | Kingfisher | 46° |
| 33 s | 0.99, 1.74, 0.34 | Kingfisher | Kingfisher | 50° |
| 36.2 s | 1.41, 2.46, 1.6 | Kingfisher | Kingfisher | 38° |
| 40 s | 1.35, 2.43, 1.51 | Its face | Its face | 28° |
| 46 s | 1.15, 2.4, 1.35 | Its face | Its face | 25° |
| 51 s | 1.44, 1.59, 2.01 | Far bank | Yellow irises | 40° |
| 56 s | 2.69, 0.54, 1.6 | River stones | River stones | 44° |
| 60.5 s | 2.9, 0.78, 3.4 | Twig and brook | Kingfisher | 44° |
| 66 s | Back to the start | Twig and brook | Kingfisher | 44° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun (3 s), the pool (7.3 s), the caught fish (17.6 s), the twig (38.2 s), the sun (53.2 s), yellow irises (63 s). The head turns first and focus follows about a third of a second later.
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
