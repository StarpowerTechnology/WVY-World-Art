# Barred owl and owlets: scene and camera

A yarn barred owl sits on a broken stub beside the hollow of an old tree at night. Her round face is stitched in brown and white rings around big dark brown glass eyes, her chest has brown bars that turn into long streaks, and her back and wings are laid with barred feathers like roof tiles. Every 20 seconds her head turns smoothly far to one side, comes back, then turns far to the other. Two downy gray-white owlets stand in the hole, bobbing up and down with their beaks opening for food. Nine pale moths flutter past. The trunk has ridged bark, moss, climbing ivy, a rolled lip around the hollow and roots that spread into ferns. More trunks stand in the blue dark. The moon is stitched yarn. The sky is brush strokes in ink blue, purple and silver.

![Preview](barred-owl-and-owlets-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Owl | About 2.6 tall, on a branch stub beside the hole |
| Two owlets | A little over one unit tall, in long pale down |
| Tree | A trunk four units wide with furrows, moss, ivy and roots, and a hole nine units up |
| Moths | Nine, in pale violet and cream |
| Wood | Ten dark trees, 70 ferns and grass far below |
| Mist | Twelve slow banks |
| Moon | At -27, 27, -66, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 3.8 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Cocoa | `#6b4b36` `#5c3f2d` `#7a5842` |
| Bark2 | `#4a3324` `#3e2a1e` |
| Cream | `#efe4d0` `#e4d6bd` `#f6eee0` |
| Ash | `#b9ab9a` `#a89887` |
| Beak | `#e3b04b` `#d39c38` |
| Ink | `#20140f` `#2a1b14` |
| Toe | `#cdb27a` `#b99c62` |
| Down | `#e9e2d8` `#dcd3c7` `#cfc4b6` `#f3eee7` |
| Pink | `#c9787a` `#b9666a` |
| Bark | `#5a4a44` `#66544c` `#4d3f3b` `#726057` |
| Furrow | `#2a2126` `#352a2c` |
| Moss | `#4f6b4a` `#5d7a50` `#41593f` |
| Soil | `#3a3a3c` `#45413e` `#333638` `#4c4a42` |
| Leaf | `#3f6a5a` `#4c7a62` `#355a50` `#2f4f4c` |
| Ivy | `#3e6e4c` `#4f8458` `#2f5a44` `#6a9a62` |
| Dim | `#38385a` `#2f3052` `#42426a` |
| Hollow | `#2c1f1c` `#38271f` `#241a1a` |
| Sky, horizon to top | `#5a5f92` `#3d3f7d` `#33306e` `#1f2757` `#141a40` |
| Around the moon | `#cdd6f2` `#8f9bd0` |
| Accent strokes | `#aeb6da` `#6a4d9c` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#cfdcff`, intensity 3.5, from -6, 17, 12, with soft 2048 px shadows |
| Fill light | Directional, `#8f7fe0`, intensity 1.5, from -9, 12, -9, no shadow |
| Sky and ground light | Hemisphere, `#8f9fe0` above and `#2c2748` below, intensity 1.9 |
| Fog | `#27305c`, from 10 to 62 units. The moon and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Head:** turns by 1.85 radians to one side and then to the other, every 20 seconds
- **Owlets:** bounce, spread their short wings and open their bills, each with its own rhythm
- **Moths:** fly loose circles with fast wing beats
- **Camera:** begins at the roots and climbs the trunk to the nest
- **Blinking:** slow, one lid at a time or both

## Film

Starts among the ferns at the roots, climbs the ivy and bark to the nest, moves in on her face as it turns, drops to the owlets, then pulls out past the moths and returns to the roots. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 4.2, 1.5, 8.6 | Roots | Fern | 36° |
| 7 s | 2.6, 3.4, 8.2 | Trunk | Trunk | 36° |
| 14 s | 0.2, 7.9, 7.9 | Nest hole | Nest hole | 36° |
| 21 s | 1.3, 9.7, 6.6 | Owl and owlets | Owl’s face | 34° |
| 28 s | 1, 10, 5.6 | Owl’s face | Owl’s face | 29° |
| 35 s | -0.7, 9.1, 5.5 | Both owlets | Both owlets | 31° |
| 42 s | 0.9, 9, 7.2 | Nest hole | Owl’s face | 33° |
| 50 s | 4.6, 10.4, 9.5 | Owl and owlets | Moon | 38° |
| 60 s | 4.2, 1.5, 8.6 | Roots | Fern | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the moon, the moth, the first owlet, the second owlet, the owl’s face. The head turns first and focus follows about a third of a second later.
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
