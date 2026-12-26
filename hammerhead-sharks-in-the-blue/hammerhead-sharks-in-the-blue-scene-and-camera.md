# Hammerhead sharks in the blue: scene and camera

A great school of yarn scalloped hammerheads circles above an underwater mountain. Seven are close, and forty-six more stack up behind and above them as darker shapes that fade into the blue. Each has a gray back, a pale belly, a tall back fin, dark fin tips, five gill slits, and a wide flat head with a notched front edge and a gold eye at each end. Their bodies bend in slow S curves. More than two hundred small silver fish swim the other way round the circle and open up around every shark that comes near. The peak is knitted rock with sea fans, sponges and anemones on top. The water is royal blue above and ink below.

![Preview](hammerhead-sharks-in-the-blue-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Near sharks | Seven, 4.7 units long, circling at radius 5.4 to 7.4 and heights 4.4 to 10. Gray back, pale belly, dark fin tips, gold eyes |
| Far sharks | Forty-six in larger, darker stitches at radius 9.5 to 26, higher and wider the further out they are |
| Silver fish | 270, in a cloud 8 units long, on their own path through the circle |
| Seamount | A knitted peak 1.1 units high in the middle that falls away on all sides, with seven boulder groups |
| On the peak | Eight sea fans, two groups of tube sponges and three anemones |
| Light and dust | 22 light beams, 220 bubbles and 600 specks of lint |
| Sun | At -22, 58, -46, enlarged 9 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.4 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Gray | `#66717e` `#5b6673` `#717c89` `#525d6a` |
| Bronze | `#7d8086` `#73777e` |
| Belly | `#e4e8ea` `#d8dee2` `#eef1f2` |
| Flank | `#a5afb8` `#98a3ad` |
| Fin tips | `#2b323c` `#232932` |
| Gills and mouth | `#07080b` |
| White | `#ffffff` |
| Fish belly | `#b9c8da` `#a5b7cd` `#d3deea` |
| Fish back | `#54719c` `#486492` |
| Dark rock | `#33456e` `#2c3c62` `#3c507c` |
| Blue rock | `#4a5f8c` `#556b9a` |
| Purple rock | `#6a4f96` `#5c4586` |
| Orange sea fan | `#ff7a5c` `#f0654a` |
| Pink sea fan | `#f0689c` `#e0558a` |
| Yellow sea fan | `#f0b84a` `#e0a63a` |
| Pale tips | `#d9dfea` `#c6cfdf` |
| Teal sponge | `#3aa6b4` `#2f94a4` |

The colours of the water are set as one formula from the bottom to the top of the view. It is ink blue at the bottom, then royal blue, then a lighter sea blue overhead where the sun shines through. Brighter blue and near-black strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#f3f7ff`, intensity 3.4, from -6, 20, -8, with soft 2048 px shadows |
| Fill light | Directional, `#e2ebff`, intensity 1.9, from 6, -1, 8, no shadow |
| Sky and ground light | Hemisphere, `#a9c0ea` above and `#22409a` below, intensity 1.7 |
| Fog | Fades into the painted colours behind it, from 7 to 33 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Sharks:** swim round the circle twice in a minute, the far ones once or twice. The body bends in a wave that grows toward the tail, and the head swings a little the other way
- **Close passes:** one shark turns in toward the camera at 20 seconds and another at 38
- **Silver fish:** swim the other way round and part in front of any shark that comes within about two and a half units
- **Sea fans, sponges and anemones:** sway in the current
- **Water:** strokes circle the sun and run sideways further away

## Film

It starts among the rocks looking up, then rises through the middle of the circle. One shark turns in and passes close at about 20 seconds, another swims straight at the lens and slides over it at 27, the silver fish part at 34, and a third passes at 39. It sinks back to the rocks at the end. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1, 1.75, 4.9 | The peak | The rocks | 46° |
| 8.5 s | 0.5, 3, 3.3 | The middle of the circle | A second shark | 46° |
| 15 s | 0, 4.1, 1.1 | The side of the first shark | The first shark | 44° |
| 21.5 s | -0.2, 5, 0.6 | The side of the first shark | The first shark | 42° |
| 26.6 s | -0.8, 5.15, 5.3 | A second shark | A second shark | 44° |
| 29 s | -0.7, 5.3, 5 | A second shark | A second shark | 46° |
| 34 s | 0.1, 6.6, -0.3 | The silver fish | The silver fish | 46° |
| 38 s | 0, 7.9, -0.2 | The side of the third shark | A third shark | 42° |
| 45 s | 0.2, 9.6, 0.2 | A high shark | A high shark | 46° |
| 52 s | 1.6, 6.8, 3.4 | The middle of the circle | A high shark | 50° |
| 60 s | 1, 1.75, 4.9 | The peak | The rocks | 46° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the far sharks, a second shark. The head turns first and focus follows about a third of a second later.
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
