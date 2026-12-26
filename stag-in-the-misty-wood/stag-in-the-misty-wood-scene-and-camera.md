# Stag in the misty wood: scene and camera

A yarn red deer stag stands on a mossy rise in an oak wood at dawn. He has a russet coat, a shaggy dark ruff made of long loose locks, a cream rump and twelve-point antlers with pale tips. Every 30 seconds he lowers his head to the moss, lifts it and calls with his mouth open, and wool-soft breath drifts out. Two hinds without antlers walk a ring between the trees behind him, with planted feet and turning ears. Gnarled oaks carry moss on their upper sides and autumn leaves above. Orange and brown bracken fronds, fallen leaves and knitted moss cover the ground, and carded wool mist drifts between the trunks. A low yarn sun shines between the trunks. The sky is brush strokes in pale gold and smoky blue.

![Preview](stag-in-the-misty-wood-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Stag | At -0.15, 0, on a mossy rise, facing right, about 2.9 tall at the head and 4 to the antler tips. Russet coat, shaggy dark ruff, cream rump, twelve-point antlers |
| Hinds | Two, walking a ring 13 units wide and 6 deep behind him, one lap a minute. No antlers, slimmer necks |
| Oaks | Seventeen from two grown trees, with moss on their upper sides and roots at the foot. A gap is left for the sun |
| Bracken | 1,150 orange and brown fronds, about 40 leaflets each in the near ones |
| Ground | Moss on the rise, leaf litter around it, 1,500 fallen leaves and short moss tufts |
| Mist and breath | 26 soft wisps drift between the trunks, and 14 more make his breath |
| Sun | At -13, 17, -74, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.4 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Russet | `#84492c` `#8d5231` `#764026` `#965c39` |
| Umber | `#4b2c1d` `#553424` `#412518` |
| Buff | `#d9b98c` `#cfae80` `#e2c79c` |
| Gray | `#8f7760` `#a0876d` |
| Hoof | `#1b1210` `#261915` |
| Nose | `#17100e` `#231815` |
| Horn | `#8a6b48` `#7a5c3c` `#96774f` |
| Ivory | `#d9c59c` `#e2d2ae` |
| Tan | `#b58a5e` `#a87c52` |
| Tongue | `#a8505a` `#b85f66` |
| Inner | `#d9b295` `#cfa588` |
| Moss | `#66762f` `#73853a` `#596a2a` `#8a9445` `#7d8a35` |
| Litter | `#8f5a2a` `#a0682f` `#7a4a24` `#b0782f` `#6b4526` |
| Bark | `#3d2c22` `#46342a` `#33241c` `#524034` |
| Mossy | `#5d6b30` `#6d7a38` |
| Leaf | `#b5722a` `#c98a35` `#9a5a24` `#a98a3a` `#7f7a34` |
| Fern | `#c8742a` `#b8601f` `#d98d3a` `#9c4f1e` `#a56a30` `#8a5a2a` |
| Stem | `#7a4a22` `#8a5a2c` |
| Sky, horizon to top | `#f6cf82` `#f3d6a0` `#dccfb4` `#9fb0b8` `#7f97ab` |
| Around the sun | `#ffe9a8` `#ffd77e` |
| Accent strokes | `#fff0cf` `#a9b4c4` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd79a`, intensity 3.6, from -6, 9, -11, with soft 2048 px shadows |
| Fill light | Directional, `#ffe6c4`, intensity 1.35, from 4, 5, 9, no shadow |
| Sky and ground light | Hemisphere, `#cfd8e0` above and `#8a6a3c` below, intensity 1.5 |
| Fog | `#e3c896`, from 7 to 46 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Stag:** every 30 seconds he lowers his head to the moss, lifts it, stretches and calls for seven seconds with his mouth open. Ears flick, eyes blink, sides breathe
- **Breath:** puffs leave the mouth four or five times a second while he calls, then slow down, grow and fade
- **Hinds:** walk with planted feet, dip their heads and turn their ears
- **Leaves and bracken:** sway slightly
- **Sky:** strokes circle the sun and run sideways further away

## Film

Starts behind a dark trunk with the wood beyond, slides past it until the stag is framed against the light, holds for the call, moves in to his face, looks past him to the hinds, then rises to the antlers and returns behind the trunk. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 8.2, 1.5, 7.2 | Stag | Near trunk | 34° |
| 8 s | 3.1, 1.45, 6.6 | Stag | Stag | 34° |
| 15 s | 1.9, 1.25, 5.9 | Stag’s chest and head | Stag’s face | 34° |
| 23 s | 3.6, 2.6, 2.7 | Stag’s face | Stag’s face | 30° |
| 30 s | 3.3, 2.9, 2.3 | Stag’s face | Stag’s face | 29° |
| 37 s | -2.6, 1.7, 6.2 | Stag and first hind | First hind | 36° |
| 44 s | -1.8, 1.3, 6.6 | Stag | Stag | 36° |
| 52 s | 1.9, 1, 6.3 | Antlers | Antlers | 34° |
| 60 s | 8.2, 1.5, 7.2 | Stag | Near trunk | 34° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the first hind, the sun, the bracken, the antlers, the second hind, the stag’s face. The head turns first and focus follows about a third of a second later.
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
