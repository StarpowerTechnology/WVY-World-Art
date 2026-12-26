# Manta rays at night: scene and camera

Three yarn manta rays fly overhead in moonlit water. Each is five units across, with wide black wings, a white belly with dark spots and five pairs of gill lines, pale shoulder patches on the back, a long thin tail and two curled fins beside a wide dark mouth. A slow wave runs out along each wing. At about 32 seconds the lowest ray tips back into a full somersault and shows its black back before the white belly comes round again. More than five thousand glowing plankton light up near the rays and roll in the whirls behind their wing tips. The water is midnight blue and purple with a silver patch round the moon.

![Preview](manta-rays-at-night-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Rays | Three, about five units from wing tip to wing tip, at heights around 3.9, 5.2 and 6.1. Black backs, white bellies with dark spots, five pairs of gill lines |
| Plankton | 5,200 glowing beads in blue, green and violet that light up near a ray |
| Light beams | Eighteen, faint and violet blue, from the moon |
| Bubbles | 150 |
| Drifting lint | 400 specks |
| Moon | At -16, 62, -38, enlarged 9 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 2.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Back | `#1c222e` `#161b26` `#232a38` |
| Gray flecks and gill lines | `#3c4658` `#465064` |
| Belly | `#f2f4f6` `#e6eaee` `#fafbfc` |
| Shoulder patches | `#a9b2bf` `#98a2b1` |
| Mouth | `#08090d` |
| Glint | `#ffffff` |

The colours of the water are set as one formula from the bottom to the top of the view. It is almost black at the bottom, then a dark violet, then a deep blue, with a pale glow around the moon. Violet and near-black strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#dfe8ff`, intensity 3.4, from -6, 20, -12, with soft 2048 px shadows |
| Fill light | Directional, `#dbe6ff`, intensity 2.5, from 5, -8, 6, no shadow |
| Sky and ground light | Hemisphere, `#7f92dc` above and `#6f7fc8` below, intensity 1.15 |
| Fog | Fades into the painted colours behind it, from 8 to 46 units. The moon ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Rays:** each follows a figure eight twice in a minute, and leans into its turns
- **Wings:** a slow wave travels from the body out to each tip
- **The loop:** at 31 to 41 seconds the first ray swims one full circle upward, belly to the camera, as real mantas do when they feed
- **Plankton:** drifts, brightens near a ray, and rolls into two whirls behind the wing tips
- **Camera:** lies low and looks up the whole time
- **Water:** strokes circle the moon and run sideways further away

## Film

The camera lies on its back and looks straight up the whole time. It drifts and turns to keep the rays in view as they pass over, stays under the somersault, and glances at the moon between passes. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.2, -2.4, 2.2 | All three rays | The first ray | 54° |
| 8 s | 0.4, 0.6, 1.4 | The first ray | The first ray | 50° |
| 16 s | -1.2, 1.3, 1.8 | All three rays | The first ray | 54° |
| 24 s | -0.6, 0.2, 1.2 | The second ray | The second ray | 44° |
| 30 s | 0.6, -1.4, 2.3 | The ray that turns the loop | The first ray | 50° |
| 43 s | 0.9, -1, 2.4 | The ray that turns the loop | The first ray | 50° |
| 50 s | 0, 1.4, 1.4 | The third ray | The third ray | 46° |
| 60 s | 1.2, -2.4, 2.2 | All three rays | The first ray | 54° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the moon, the its open mouth, the first ray. The head turns first and focus follows about a third of a second later.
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
