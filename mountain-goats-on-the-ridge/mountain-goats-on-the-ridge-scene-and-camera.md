# Mountain goats on the ridge: scene and camera

A white yarn mountain goat and her kid climb a steep gray cliff. They have thick white coats with shaggy trousers and beards, short black horns and black hooves that find tiny ledges. Every 15 seconds the mother measures the gap, springs up to the next ledge and turns to wait. The kid crouches, thinks twice, gathers itself and jumps after her, and gets a nuzzle. Tufts of grass and pink alpine flowers grow in the cracks. Far below are a green valley with a river, clouds and tiny trees, with white peaks all round. The sun is stitched yarn. The sky is brush strokes in deep blue, white and peach.

![Preview](mountain-goats-on-the-ridge-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Mother | About 1.35 tall at the horns, with a shaggy white coat and short black horns |
| Kid | A little over half her size, rounder, with small horn buds |
| Cliff | A gray wall 13 units wide that repeats every five units, with four ledges in each repeat |
| Ledges | Up to 0.82 deep, with grass and cushions of pink flowers |
| Valley | 40 units below: green fields, a river and up to 520 firs |
| Clouds | 40 wide banks between the goats and the valley |
| Mountains | A ring of white peaks |
| Sun | At -52, 15, -36, enlarged 7.6 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.6 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| White | `#f4efe4` `#ebe5d8` `#fbf8f0` `#e4dccc` |
| Cream | `#e4ddd0` `#dad2c4` |
| Black | `#1d1b20` `#27252b` `#141317` |
| Horn | `#2b282c` `#38343a` `#211f23` |
| Nose | `#2a262b` `#1f1c21` |
| Inner | `#d9bfb2` `#cbb0a4` |
| Tongue | `#b8707a` |
| Rock | `#8d8f98` `#7e8089` `#9a9ca5` `#747680` |
| Dark r | `#5c5e68` `#53555f` `#666872` |
| Pale r | `#b2b3b8` `#a5a7ad` |
| Rust l | `#a2978c` `#958a80` |
| Moss | `#7f9a55` `#90ab62` `#6f8a4a` |
| Grass | `#9ab35c` `#87a24e` `#b0c46e` `#c0b46a` |
| Pink | `#f06fa4` `#e85a94` `#ff8fbc` `#f7a6cb` |
| Heart | `#ffe27a` `#f8d25c` |
| Snow | `#fbfcff` `#eef3fd` `#f4f7ff` |
| Vale | `#7fa070` `#8fb07c` `#72926a` `#a3b886` |
| Pine | `#456a58` `#3a5c4e` `#527a64` |
| River | `#8fd0ee` `#a8def4` |
| Sky, horizon to top | `#ffd4b8` `#ffffff` `#8fbcf0` `#3f7ad4` `#2150ac` |
| Around the sun | `#fff4e2` `#ffd9bd` |
| Accent strokes | `#ffffff` `#ffc8a4` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff1dc`, intensity 3.4, from -6, 8, 8, with soft 2048 px shadows |
| Fill light | Directional, `#bcd2ff`, intensity 1.9, from 7, 2, 5, no shadow |
| Sky and ground light | Hemisphere, `#e2edff` above and `#8a8d9a` below, intensity 1.9 |
| Fog | `#b9d0ef`, from 24 to 105 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Mother:** measures the gap, crouches and springs up at about 3 seconds of every 15, lands and looks back
- **Kid:** crouches, thinks twice and jumps at 8.6 seconds. She lowers her head to it at 10
- **Endless climb:** the goats stay level and the cliff sinks past them, so the climb never ends
- **Landing:** the body dips and small stones break off and fall
- **Air:** breath, clouds and grass move

## Film

Climbs along with them, level with each jump, and moves in close when the kid gets its nuzzle. Halfway through it rises above the ledge and looks straight down past the goats to the valley, then comes back to their side. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.7, 0.75, 5.6 | Both goats | Mother’s face | 36° |
| 6.5 s | -2.3, 0.5, 4.9 | Both goats | Kid’s face | 36° |
| 10.8 s | 0.3, 0.95, 3.2 | Faces | Mother’s face | 34° |
| 14.8 s | -2.9, 1.4, 5 | Both goats | Mother’s face | 36° |
| 18.5 s | 2.9, 0.4, 4.3 | Mother | Mother’s face | 34° |
| 24 s | 2.5, 1, 3.9 | Kid | Kid’s face | 32° |
| 30 s | 0.8, 2.4, 4.2 | Both goats | Mother’s face | 38° |
| 35 s | 0.3, 3.7, 3.2 | Both goats | Mother | 46° |
| 41.5 s | -1.9, 2.7, 3.5 | Both goats | Kid’s face | 42° |
| 48 s | -3.9, 0.9, 4.4 | Both goats | Mother’s face | 34° |
| 54 s | 0.9, 0.35, 5.2 | Both goats | Kid’s face | 34° |
| 60 s | 1.7, 0.75, 5.6 | Both goats | Mother’s face | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the mountains, the sun, the mother, the river, the kid’s face. The head turns first and focus follows about a third of a second later.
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
