# Humpback whale and calf: scene and camera

A yarn humpback, 13 units long, glides through open water with her calf above her. She has a slate gray back, a white throat with sewn-in grooves, rows of pale knobs along the jaw, and flippers a third of her length with bumps on the front edge. A slow wave runs down her body into the tail. The calf drops down, rolls onto its back, slides along her side and rolls upright again. Light beams sway down past them, clear bubbles rise in small groups and bits of lint drift by, so she always seems to be moving forward. The water is brush strokes on every side, pale aqua overhead and deep navy below. The sun glows through it.

![Preview](humpback-whale-and-calf-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Mother | 13 units long, facing right, one tail beat every five and a half seconds. Slate back, white grooved throat, flippers almost five units long |
| Calf | The same shape at 0.36 of the size, in coarser stitches, above her back |
| Light beams | 26, slanting down from the sun, up to 46 units long |
| Bubbles | 340, clear, rising in small groups |
| Drifting lint | 900 specks that stream backward, so the whales always seem to move forward |
| Sun | At -37, 33, -58, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 2.8 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Back | `#3d4854` `#35404b` `#47535f` `#2f3843` |
| Throat and flippers | `#eef1ee` `#e2e8e6` `#f7f8f3` |
| Knobs and folds | `#8d99a1` `#a3adb2` |
| Eyes and mouth | `#0a0d12` |
| White | `#ffffff` |

The colours of the water are set as one formula from the bottom to the top of the view. It is deep navy at the bottom, then ocean blue, then turquoise, and a pale aqua overhead where the sun shines through. Blue green and navy accent strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#e2fbff`, intensity 3.1, from -7, 22, -3, with soft 2048 px shadows |
| Fill light | Directional, `#8fd0ee`, intensity 1.9, from 8, -5, 16, no shadow |
| Sky and ground light | Hemisphere, `#a8e4f2` above and `#2a659c` below, intensity 1.9 |
| Fog | Fades into the painted colours behind it, from 9 to 64 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Mother:** a slow wave runs from her chest into her tail, her flippers row and trail behind, and she rolls a little
- **Calf:** swims faster. At 26 to 33 seconds it drops, rolls onto its back and slides along her side. At 40 to 46 seconds it rolls upright again
- **Light beams:** sway and fade in and out
- **Bubbles:** rise and wobble
- **Water:** strokes circle the sun and run sideways further away

## Film

It starts wide from below with both whales and the sun, swings round her nose, and drifts in to her eye. It then slides along her whole side with the flipper passing under the lens, lifts to watch the calf roll and brush her, comes round behind the tail, and drops low for the pair against the sun. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 5, -3.4, 15.5 | Both whales | The mother's eye | 42° |
| 7 s | 8.6, -0.9, 7.2 | The mother's head | The mother's eye | 36° |
| 14 s | 5.3, 0.25, 4.3 | The mother's eye | The mother's eye | 26° |
| 20 s | 3.4, 0.35, 4 | The mother's eye | The mother's eye | 24° |
| 27 s | -1.2, 1.25, 4.9 | The mother's side | The mother's side | 38° |
| 33 s | -4.6, 2.2, 6.6 | The calf | The calf | 36° |
| 40 s | -3.4, 3.4, 6.4 | The calf | The calf | 32° |
| 46 s | -10.5, 1.8, 5.6 | Her tail | Her tail | 42° |
| 53 s | -1, -6.5, 13.5 | The pair | Her tail | 48° |
| 60 s | 5, -3.4, 15.5 | Both whales | The mother's eye | 42° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun, the calf, the her long flipper, the her tail, the mother's eye. The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, and small eye movements that jump and then rest.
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
