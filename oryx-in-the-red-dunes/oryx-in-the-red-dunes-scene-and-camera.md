# Oryx in the red dunes: scene and camera

Two yarn gemsbok stand on a flat white clay pan in Namibia, split into plates by dark cracks, in front of a giant red dune with a knife-edge crest. They have deep grey-tan bodies with a black stripe along the flank, white bellies, black and white legs, painted black and white faces, a long black horse-like tail, and straight ringed horns more than a metre long. One lowers its head to a clump of dry grass, tears at it, and lifts its head to chew with straw in its mouth. The other walks slowly past, round the trees, and the first one watches it go by. Dead camelthorn trees, wrapped in black yarn, stand all around with bent forking branches. The sky is a deep clean blue with a pale orange edge.

![Preview](oryx-in-the-red-dunes-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Two gemsbok | One at .75, -3.3 eating, one walking a long oval 17 by 8 units round the trees. About 1.35 at the shoulder and 2.5 to the horn tips. 13,269 stitches, 6,916 hairs and 29 joints each |
| Clay pan | White clay split into plates about .6 wide |
| Great dune | 37 units high, with a knife edge crest that winds away for 60 units, and lower dunes all round. Clay and dunes together have 77,279 stitches |
| Dead camelthorn trees | 14 trees, 4.6 to 6.5 high, 57,615 stitches of black yarn |
| Dry grass | 6,528 blades in clumps near the trees and round the pan |
| Clay crumbs | 150 |
| Dust | 14 soft puffs behind the walker |
| Sun | At -33, 31, -64, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#b3a294` `#bfae9f` `#a8978a` `#c7b7a8` |
| Back | `#c2a78c` `#b89c82` |
| White marks | `#fbf6ec` `#f2ebde` `#fffaf2` |
| Black marks | `#1d1719` `#28201f` `#151113` |
| Horns | `#2b2624` `#38312d` `#221d1c` |
| Hooves | `#2e2826` `#3b3330` |
| Eyes | `#3b2114` |
| Nose | `#c4a392` `#b8968a` |
| Dry grass | `#e6c98a` `#d9b972` `#f0d9a0` `#c9a860` |
| Grass in the mouth | `#e0c27e` `#cfae66` |
| Clay | `#f3ebdd` `#ece2d2` `#faf4ea` `#e6dac8` |
| Cracks | `#b7a48e` `#a8947e` `#c4b29c` |
| Dune | `#d9603a` `#e06b40` `#ce5432` `#e87a4a` |
| Lit side of the dune | `#f08c55` `#f59b62` |
| Shaded side | `#b84528` `#a93c23` `#c44e2e` |
| Dead wood | `#2a211f` `#352a27` `#1f1817` `#41332e` |
| Dead wood, brown | `#5a4438` `#4c392f` |
| Sky, horizon to overhead | `#ffb877` `#ffdcb4` `#7db9ee` `#2a7ddb` `#0f52b4` |
| Round the sun | `#fff4d4` `#bfe0fb` |
| Odd strokes | `#eaf5ff` `#3f93e6` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe9c8`, intensity 4.1, from (-7, 6.2, -1.4), 2048 px soft shadows in a 22 unit box |
| Fill | Directional, `#ffe9da`, intensity 1.35, from (2, 3, 8), no shadow |
| Sky and ground light | Hemisphere, `#a9cdf2` above and `#e3b894` below, intensity 1.5 |
| Fog | `#f2bd94`, from 36 to 210 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **The eater:** head down, tugging at a clump, for most of the film. Twice it lifts its head, chews and follows the other with its eyes.
- **The walker:** a slow four beat walk, once round the oval in 72 seconds.
- **Tails:** long black tassels on four joints that swish now and then.
- **Ears:** turn one at a time and twitch.
- **Trees and dune:** stand completely still.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.3, 1.25, 9.4 | The whole pan | The one that walks | 40° |
| 13.5 s | 0.3, 1.25, 9.2 | The whole pan | The one that walks | 40° |
| 20.5 s | 2.9, 1.05, 1.1 | The one that eats | The eater's face | 36° |
| 27 s | 2.75, 0.62, -0.75 | The eater's face | The eater's face | 32° |
| 33.5 s | 2.5, 0.4, -1 | The grass it eats | The eater's face | 32° |
| 40 s | -1.2, 1.5, -1.35 | The one that eats | The one that eats | 42° |
| 47 s | 3.1, 1.55, -1.2 | The eater's face | The eater's face | 32° |
| 54 s | -0.6, 1.45, 1.2 | The one that eats | The eater's face | 38° |
| 60 s | 2.9, 1.3, 2.9 (rides with the animal) | The one that walks | The walker's face | 36° |
| 66 s | 1.8, 1.2, 5.6 (rides with the animal) | The one that walks | The one that walks | 40° |
| 72 s | 0.3, 1.25, 9.4 | The whole pan | The one that walks | 40° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (Great dune, Sun, Dead tree, Horns, Crest of the dune). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
- **Phones:** tall screens get a wider lens by themselves.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves smoothly to whatever is under the pointer, even while the film plays. Open sky focuses far away |
| Scroll, or pinch on a trackpad | Zoom from 17 mm to 340 mm telephoto; the camera stays where it is |
| Shift + scroll | Aperture from f/1.2 to f/22 |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, two fingers to move |

After 3 seconds without input, or when the mouse leaves the window, the film takes over again from its nearest shot with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
