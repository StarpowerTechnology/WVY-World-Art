# Llamas on the high terraces: scene and camera

Three yarn llamas live on green stone terraces high in the Andes. One is white, one brown and one spotted, with long necks, banana-shaped ears and thick wool that ruffles in the wind. Two graze, tug at the grass, take a few steps and now and then look up. The white one never takes its eyes off the camera, wherever the camera goes, and chews sideways in slow circles. Mossy walls of fitted stone step down into the clouds and up to a small thatched store, planted with red and gold quinoa and purple lupins. Low clouds pass beneath and steep peaks rise behind. The sun is stitched yarn. The sky is brush strokes in turquoise, white and gold.

![Preview](llamas-on-the-high-terraces-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| White llama | In the middle at 0.1, 0, 0.15. About 2.3 tall at the ears |
| Brown and spotted llamas | They graze to the right and left. The spotted one walks a few steps and back |
| Terraces | Nine rings of green steps, 1.15 high each, down to the clouds, with walls of fitted stone |
| Upper terraces | Three smaller steps on the right with a thatched stone store on top |
| Plants | Red and gold quinoa in rows, purple lupins and 9,500 blades of grass |
| Clouds | 64 soft banks drifting below the terrace |
| Mountains | Sixteen steep peaks with snow |
| Sun | At -23, 24, -62, enlarged 7.8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.1 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| White | `#f8f3e8` `#efe8da` `#fffbf2` `#e9e0d0` |
| Brown | `#7a5540` `#6b4935` `#8a634b` `#5e402e` |
| Patch | `#6f4a34` `#5f3f2c` `#7f563c` |
| Tan | `#d9bd96` `#cbae86` |
| Dark | `#2a211e` `#352a26` `#1f1917` |
| Pink c2 | `#d8a99c` `#c99a8e` |
| Hoof | `#4a4038` `#3c342e` |
| Tongue | `#c87a80` |
| Stone | `#b9b0a2` `#a89f92` `#c8c0b2` `#978f84` |
| Mortar | `#5a5448` `#4c473d` |
| Moss | `#8fae4a` `#a2c05a` `#7c9a3e` |
| Grass | `#80ab4c` `#719c44` `#90b95a` `#648d3d` |
| Lush | `#9fc262` `#8db553` |
| Earth | `#9a7a54` `#8a6c4a` |
| Red q | `#d8485a` `#c43a5c` `#e86a5e` |
| Gold q | `#f0b83e` `#e8a62e` `#f8cc5a` |
| Lup | `#7a5ed0` `#8f74e0` `#6a4ec0` |
| Stem | `#7fa048` `#92b458` |
| Rock | `#8f8a92` `#7f7a84` `#a09ba2` |
| Snow | `#fdfeff` `#eef6fa` `#f6fbfd` |
| Thatch | `#d8b25e` `#c89f4c` `#e6c678` |
| Sky, horizon to top | `#f6d58a` `#fbf6e6` `#8fdcdc` `#ffffff` `#2fb2bd` |
| Around the sun | `#fffbe6` `#ffd978` |
| Accent strokes | `#ffffff` `#f8c955` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0d0`, intensity 3.5, from -6, 9, 8, with soft 2048 px shadows |
| Fill light | Directional, `#cfeaf2`, intensity 1.9, from 7, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#e6f6f6` above and `#8f9a5a` below, intensity 2 |
| Fog | `#cfe6ea`, from 20 to 92 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **White llama:** turns its neck and head to the camera wherever it goes, in the film and in free flight, and chews in sideways circles
- **Grazing:** the others crop, tug at the grass, chew and now and then look up
- **Spotted llama:** takes a few steps to the right at 14 seconds and back at 50
- **Wool, grass and plants:** ruffle in the wind

## Film

Comes up over a stone wall to find them, moves in on the white llama while it stares back, visits the two that graze, looks over the edge at the clouds below, and sinks behind the wall again. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.9, -0.75, 6.3 | Stone wall | Stone wall | 40° |
| 5 s | 1.6, 0.5, 5.7 | Over the wall | Stone wall | 40° |
| 9.5 s | 1.35, 1.75, 4.9 | The herd | White llama’s face | 38° |
| 15 s | 0.95, 1.8, 3.5 | White llama’s face | White llama’s face | 32° |
| 21 s | 0.62, 1.98, 2.45 | White llama’s face | White llama’s face | 30° |
| 27.5 s | -1.5, 1.15, 3.3 | Spotted llama’s face | Spotted llama’s face | 36° |
| 33 s | -3.7, 1.75, 2.5 | The herd | White llama’s face | 38° |
| 39 s | -2.1, 2.7, -1.7 | Clouds below | Clouds below | 46° |
| 45 s | 2.9, 1.5, 2.6 | Brown llama’s face | Brown llama’s face | 36° |
| 51 s | 2.2, 1.7, 3.9 | White llama’s face | White llama’s face | 34° |
| 60 s | 1.9, -0.75, 6.3 | Stone wall | Stone wall | 40° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the mountains, the brown llama’s face, the spotted llama’s face, the white llama’s face, the sun, the clouds below. The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
