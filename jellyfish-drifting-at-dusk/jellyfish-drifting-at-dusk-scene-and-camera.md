# Jellyfish drifting at dusk: scene and camera

Twelve moon jellies and five sea nettles drift through the water at dusk. The moon jellies are clear lilac lace with four pink rings inside, short frilly arms and a fringe of fine threads. The sea nettles have amber bells with rust stripes, ruffled cream arms more than four units long, and twenty-six thin tentacles that trail far behind. Every bell squeezes and opens at its own pace, and each squeeze runs down the arms and tentacles a moment later. A soft light inside each bell brightens as it squeezes. The water is plum and magenta above and dark teal below, with the moon shining through it.

![Preview](jellyfish-drifting-at-dusk-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Moon jellies | Twelve, 0.62 to 1.2 units in size, clear lilac lace with four pink rings, four short frilly arms and a fringe of fine threads |
| Sea nettles | Five, 1 to 1.3 units in size, amber bells with rust stripes, four ruffled cream arms over four units long and 26 thin tentacles each |
| Inner light | A soft violet or amber ball of light in every bell |
| Light beams | Sixteen, slanting down from the moon |
| Bubbles | 90, rising slowly |
| Drifting lint | 700 specks in pink, violet and pale teal |
| Moon | At -24, 36, -58, enlarged 8.5 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 2.3 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Lilac | `#d9c2ff` `#cbb0fa` `#e6d6ff` `#c2a4f4` |
| Fringe and stripes | `#f3eaff` `#e9dcff` `#ffffff` |
| Rings | `#ff6fb4` `#ff86c2` `#f558a4` |
| Amber | `#ffb03a` `#f59a24` `#ffc25a` `#e98a1c` |
| Rust | `#b2431c` `#9a3616` `#c4531f` |
| Cream | `#fff0d4` `#ffe6be` `#fff8e8` |
| Arm shading | `#ffc9b0` `#ffb8a0` |
| Mauve | `#b89cf0` `#a88be6` |

The colours of the water are set as one formula from the bottom to the top of the view. It is dark teal at the bottom, then deep plum, then magenta, and a dusty rose at the top where the moon shines through. Bright magenta and teal strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#f4dcff`, intensity 2.5, from -6, 12, -5, with soft 2048 px shadows |
| Fill light | Directional, `#ffc4dc`, intensity 1.5, from 5, -3, 8, no shadow |
| Sky and ground light | Hemisphere, `#c79af0` above and `#1d5a66` below, intensity 1.7 |
| Fog | Fades into the painted colours behind it, from 5 to 26 units. The moon ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Bells:** squeeze and open at their own pace, 0.22 to 0.44 beats a second. The rim closes a moment after the crown
- **Arms and tentacles:** the squeeze runs down them with a delay, and they lag behind when the animal drifts sideways
- **Inner light:** brightens as the bell squeezes and fades as it opens
- **Drift:** each animal moves on its own slow loop that closes after 60 seconds, and turns once
- **Water:** strokes circle the moon and run sideways further away

## Film

It floats slowly among them on a soft lens, so one jelly is sharp and the rest melt into the background. It starts wide, drifts under a moon jelly to look up at its pink rings at 15 seconds, follows the long arms of a sea nettle up to its bell at 28, then passes two smaller moon jellies and drifts back out. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.6, 0.1, 6.2 | The whole group | The first moon jelly | 42° |
| 8 s | 1.3, 0.55, 2.9 | The first moon jelly | The rim of its bell | 38° |
| 15 s | 1, -1.05, 1.75 | Its pink rings | Its pink rings | 40° |
| 21 s | 1.6, -1.9, 1.8 | The long arms of a sea nettle | The long arms of a sea nettle | 42° |
| 28 s | 1.25, 0.55, 1.05 | The bell of a sea nettle | The bell of a sea nettle | 42° |
| 34 s | 0.3, 1.9, 1 | The bell of a sea nettle | The bell of a sea nettle | 44° |
| 41 s | -1, 1, 0.5 | The second moon jelly | The second moon jelly | 38° |
| 47 s | -2.6, 0.1, 1.5 | The smallest moon jelly | The smallest moon jelly | 36° |
| 53 s | -1.9, -0.6, 4.4 | The first moon jelly | The first moon jelly | 36° |
| 60 s | -0.6, 0.1, 6.2 | The whole group | The first moon jelly | 42° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the moon, a jelly close by, the bell of a sea nettle, the first moon jelly, a sea nettle far away. The head turns first and focus follows about a third of a second later.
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
