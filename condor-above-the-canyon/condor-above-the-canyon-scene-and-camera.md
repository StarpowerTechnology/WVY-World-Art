# Condor above the canyon: scene and camera

A huge yarn condor glides above a deep canyon. It has very broad black wings with white panels, a white fluffy collar and a bare wrinkled head. It rarely flaps, and its long wingtip feathers bend and flutter one by one. The cliffs step down in eleven bands of red, tan and purple rock, streaked with dark stains and dotted with sage, to a thin river that mirrors the walls, with sand, reeds and young cottonwoods beside it. The sun is stitched yarn. The sky is brush strokes in copper, sand and blue.

![Preview](condor-above-the-canyon-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Condor | About 5 units across the wings. It flies a long loop 40 units long, 18 to 23 units above the river |
| Canyon | 148 units long, 34.5 deep and winding. Eleven bands of rock on each side, each with a sheer face and a ledge |
| River | A thin sheet of loose stitches that ripples and mirrors the walls |
| River bank | Sand, up to 120 stones, reeds and eight young cottonwoods |
| Ledges | Up to 520 sage bushes |
| Rim | Flat land with nine buttes on the horizon |
| Sun | At -50, 43, -3, enlarged 7.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.2 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Ink | `#30303a` `#3a3a46` `#26262e` `#34343f` |
| Dark | `#24242c` `#2c2c36` `#1e1e25` |
| White | `#fbf8f2` `#f0ece4` `#ffffff` `#e6e1d8` |
| Slate | `#5a5a66` `#666673` `#4e4e59` |
| Skin | `#d88c80` `#cc7c74` `#e4a294` `#c27068` |
| Dusk | `#6e4a4e` `#5e4046` |
| Bill | `#f0e4c8` `#e4d4b0` |
| Cere | `#3a3238` `#453c42` |
| Feet | `#8c8580` `#7c7570` |
| Claw | `#1c1a1e` `#262329` |
| Red | `#b8503a` `#a84430` `#c86248` `#98402e` |
| Tan | `#dcaa78` `#cf9a68` `#e8bd8e` `#c48c5c` |
| Purp | `#7e5a86` `#6e4c78` `#8f6a98` `#9c6f8c` |
| Cream | `#ecd2a8` `#e0c294` |
| Stain | `#5e3638` `#4c2c34` |
| Sage | `#8a9a62` `#9cac74` `#76864f` |
| Sand | `#dcb98c` `#cfa878` `#e6c89e` |
| Peb | `#b08a78` `#9a7a74` `#c4a28c` `#7f6a78` |
| Leaf | `#9cba4e` `#b0ca62` `#86a43e` |
| Bark | `#6e5242` `#5c4436` |
| Sky, horizon to top | `#e98f52` `#f3c795` `#8fb0e4` `#f6dcb6` `#5c8cd8` |
| Around the sun | `#fff0cc` `#ff9f58` |
| Accent strokes | `#c96a3a` `#a9c4ee` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffdcae`, intensity 3.7, from -6, 9, 4, with soft 2048 px shadows |
| Fill light | Directional, `#cfd6ff`, intensity 2.1, from 7, 2, 4, no shadow |
| Sky and ground light | Hemisphere, `#f6e2d2` above and `#b5705a` below, intensity 2.1 |
| Fog | `#e4c4ae`, from 34 to 150 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Gliding:** the wings stay set and rock slightly. The body leans into every turn by up to 0.6 radians
- **Fingers:** twenty outer feathers move one by one. They bend up under the weight and flutter
- **One flap:** a single slow double beat at 36 seconds
- **Head:** looks from side to side and opens its bill once
- **River:** ripples all the time and mirrors the scene

## Film

Starts low beside the river, rises band by band up the canyon and waits near the top until the condor passes right overhead at about 27 seconds. Then it flies along beside its face, over its back, and looks straight down at the river far below. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 11.5, 0.5, 8.73 | Up the canyon | River | 44° |
| 6.5 s | 10.9, 1.5, 8.03 | Up the canyon | Up the canyon | 46° |
| 14 s | 13.36, 10, 4.62 | Canyon wall | Condor | 46° |
| 21 s | 12.26, 13.56, 3.92 | Condor | Condor | 44° |
| 32 s | 11.46, 13.96, 3.12 | Condor | Condor | 44° |
| 39 s | 1.8, 0.75, -4.2 | Condor | Condor’s face | 38° |
| 44.5 s | 2.3, 0.35, -2.1 | Condor’s face | Condor’s face | 32° |
| 50 s | -3.4, 2.6, 0.9 | The air ahead | Condor | 52° |
| 55 s | -1.8, 1.5, -3.6 | River far below | River far below | 50° |
| 60 s | 11.5, 0.5, 8.73 | Up the canyon | River | 44° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun, the river, the left wingtip, the river far below, the right wingtip. The head turns first and focus follows about a third of a second later.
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
