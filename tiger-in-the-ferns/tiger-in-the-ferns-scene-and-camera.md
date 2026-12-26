# Tiger in the ferns: scene and camera

A yarn Bengal tiger walks slowly down a trodden jungle path, straight toward the viewer. The coat is deep orange with black stripes that wrap the body, white cheeks, chest and belly, black-rimmed ears and amber eyes. The paws stay planted while they carry weight, the shoulder blades rise in turn, the head stays low and level, and only the tail tip curls. Giant ferns, satin-stitched broad leaves, hanging vines and mossy trunks with buttress roots frame the path. Light falls through the leaves in soft patches that drift over everything. The sky between the trees is gold and jade brush strokes, and the sun is stitched from white yarn with a black outline.

![Preview](tiger-in-the-ferns-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Tiger | Walks a closed ring of path, 0.95 tall at the shoulder and about 2.7 long with the tail. 30,674 stitches in two sizes, finer on the face |
| Path | Two straights of 13 units joined by half circles 2.7 wide, about 43 units round, brown soil with 900 fallen leaves on it |
| Ferns | Eight giant ferns with leaflets beside the path and up to 40 plainer ones further off |
| Broad leaves | 13 plants with paddle-shaped leaves in satin stitch |
| Trees | 10 mossy trunks with buttress roots near the path, up to 34 behind them, and a roof of knitted leaf puffs |
| Vines | 12 leafy vines, some hanging straight down, some slung between trees |
| Ground | Knitted moss with grass tufts, kept off the path |
| Sun | At -9, 13.5, -74, enlarged 6 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.7 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Orange | `#d9691c` `#cf5d16` `#e07a28` `#d56420` |
| Amber | `#e98f3a` `#e58731` `#ee9c4b` |
| White fur | `#fbf3e2` `#f6ead2` `#fffaf0` |
| Stripes | `#17100d` `#20150f` `#120c0a` |
| Nose | `#d9786c` `#cf6c62` |
| Soil | `#6d4a2c` `#7a5433` `#5e3f26` `#86603a` |
| Moss | `#5f7f2e` `#6f9136` `#4f6f2a` `#7da03e` |
| Litter | `#b07a35` `#9b6428` `#c48f45` `#7f8f3a` |
| Leaf green | `#3f7a2c` `#4d8f33` `#5fa53c` `#347026` |
| Light green | `#86b83c` `#9ac74a` `#78aa34` |
| Deep green | `#245c33` `#2d6b3a` `#1f5130` |
| Blue green | `#2f7a58` `#3a8a63` `#276a4d` |
| Bark | `#6b5138` `#7b5e42` `#5b442f` `#83694c` |
| Stems | `#8aa04a` `#7a9040` |
| Sky, horizon to top | `#f2b63a` `#f6cf62` `#e9d98a` `#7fc79a` `#2f9c78` |
| Around the sun | `#ffe08a` `#f6b442` |
| Accent strokes | `#fff0b0` `#4fae86` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0a0`, intensity 4.2, from -6, 13, 7, with soft 2048 px shadows |
| Fill light | Directional, `#d8f0b0`, intensity 1.3, from 5, 4, 8, no shadow |
| Sky and ground light | Hemisphere, `#f3f4d6` above and `#7f7a3c` below, intensity 2.2 |
| Fog | `#c3cf8c`, from 7 to 46 units. The sun and the sky ignore it |
| Light through leaves | Soft patches that drift over everything in the shade of the trees |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Tiger:** a lateral walk, hind foot then fore foot on one side, 1.36 seconds a cycle. Each paw is on the ground for two thirds of it and does not slide
- **Body:** shoulder blades rise over the planted leg, hips and chest roll against each other, the neck leads into the bends
- **Face and tail:** ears flick, the jaw opens a little with the breath, the tail sways and its tip curls
- **Leaves, grass and vines:** move slightly in the air
- **Light:** soft patches drift across the path and the coat
- **Sky:** strokes circle the sun and run sideways further away

## Film

The camera waits low and still on the path for the first 24 seconds, with focus locked on the eyes, while the tiger comes from the far trees and passes. It then walks beside the tiger, looks at the paws, the tail and the canopy, and goes back to its waiting place under the sun. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.28, 0.62, 3.5 | The tiger’s eyes, with room for the sun | The tiger’s eyes | 33° |
| 17.5 s | -0.28, 0.62, 3.5 | The tiger’s eyes, with room for the sun | The tiger’s eyes | 33° |
| 24.5 s | -0.28, 0.66, 3.5 | The tiger’s eyes | The tiger’s eyes | 34° |
| 33 s | 2.3, 0.8, 0.2 | The tiger’s eyes | The tiger’s eyes | 34° |
| 39 s | 2.7, 0.95, -4.6 | The tiger’s shoulder | The tiger’s shoulder | 38° |
| 46 s | 2.6, 1.1, -7.6 | The tiger’s flank | The tiger’s eyes | 36° |
| 53 s | 0.4, 1.2, -1.2 | The tiger’s eyes, with room for the sun | The tiger’s eyes | 34° |
| 60 s | -0.28, 0.62, 3.5 | The tiger’s eyes, with room for the sun | The tiger’s eyes | 33° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the paws, the tail, the canopy, the sun. The head turns first and focus follows about a third of a second later.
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
