# Dolphins racing at sunrise: scene and camera

Five yarn bottlenose dolphins race through a knitted teal sea with gold on its crests. Each one has a gray back, a paler side, a cream belly, a curved smile and a hooked back fin. They leap in turn: the body arches in the air, two of them spin a full roll, and each drops back in with a splash of white threads and a spreading ring of foam. The sea is thousands of stitches that ride one set of long swells and catch gold where they face the sun. The sky is peach, gold and sky blue brush strokes around the sun.

![Preview](dolphins-racing-at-sunrise-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Dolphins | Five, each 2.7 units long, spread over about seven units, all swimming to the right |
| Skin | Slate gray back, paler side, cream belly, a dark curved line for the mouth |
| Sea | Knitted rows with four waves, the tallest 0.34 high. A second, coarser sheet with a bright underside shows when the camera is below |
| Splashes | Two for each dolphin: 150 threads when it breaks out and 260 when it falls back |
| Foam rings | One where each dolphin drops in, and one where the first three come out |
| Under water | 260 bubbles and 500 light specks that show only when the camera dives |
| Sun | At -14, 17, -72, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 3.9 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Back | `#5d6f80` `#556777` `#66788a` `#4f606f` |
| Side | `#8b9cab` `#8293a2` `#96a7b4` |
| Belly | `#f1e9e6` `#f7f1ec` `#e9dfdd` `#f3ece6` |
| Mouth and eyes | `#10141a` |
| White | `#ffffff` |

The colours of the sky are set as one formula from the bottom to the top of the view. It is orange at the horizon, then peach and gold, then a pale gray blue, and a clear blue overhead. Peach and lavender accent strokes are mixed in. Under the surface the same formula turns to dark teal below and sea green above.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd2a0`, intensity 3.3, from -6, 8, -7, with soft 2048 px shadows |
| Fill light | Directional, `#ffe6cf`, intensity 1.7, from 3, 4, 9, no shadow |
| Sky and ground light | Hemisphere, `#a9c8f0` above and `#4fa39c` below, intensity 1.8 |
| Fog | Fades into the painted colours behind it, from 22 to 120 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Dolphins:** each leaps every 4.4 seconds and is 1.9 seconds in the air. The five start in turn, so there is nearly always one in the air
- **Rolls:** the second and the fifth turn once around themselves in every leap
- **Tail:** beats up and down quickly in the water and almost rests in the air, while the body arches
- **Splashes:** thrown forward with the speed of the animal, and rings of foam spread behind
- **Camera:** travels with the pod, dips under the surface at about 27 seconds and comes back up at about 34
- **Sky:** strokes circle the sun and run sideways further away

## Film

It races beside the pod just above the water, moves in closer as they leap, then dips under at about 27 seconds and looks along the pod from below the knitted surface. It comes back up through the water at about 34 seconds, falls behind the last dolphin, and swings wide again. The film is 60 seconds long and loops.

| Time | Camera at (measured from the animals it follows) | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.6, 0.95, 6.6 | The pod, led by whoever is highest | The dolphin that is leaping closest | 40° |
| 8 s | 2.4, 0.95, 5.2 | The pod, led by whoever is highest | The dolphin that is leaping closest | 38° |
| 16 s | 5.4, 1.15, 3.6 | The pod, led by whoever is highest | The dolphin that is leaping closest | 42° |
| 23 s | 1.4, 1, 3.3 | The pod, led by whoever is highest | The dolphin that is leaping closest | 44° |
| 27 s | 0.8, -1, 3.6 | The dolphins under the water | The dolphins under the water | 50° |
| 31 s | 0.2, -1.1, 3.6 | The dolphins under the water | The dolphins under the water | 50° |
| 35 s | -1.6, 1.1, 3.9 | The pod, led by whoever is highest | The dolphin that is leaping closest | 44° |
| 43 s | -6.4, 1.5, 3.4 | The pod, led by whoever is highest | The dolphin that is leaping closest | 42° |
| 51 s | -2.6, 1.9, 7.6 | The pod, led by whoever is highest | The dolphin that is leaping closest | 42° |
| 60 s | -0.6, 0.95, 6.6 | The pod, led by whoever is highest | The dolphin that is leaping closest | 40° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun, a second dolphin, a wave crest, the lead dolphin. The head turns first and focus follows about a third of a second later.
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
