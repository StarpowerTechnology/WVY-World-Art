# Clownfish in the anemone: scene and camera

A pair of yarn clownfish, bright orange with three white bands edged in black, live in a big sea anemone of 150 knitted tentacles with pink bulbs at the tips. The tentacles sway together in the current and part around each fish as it pushes through. The larger fish weaves between them, darts out toward the lens to look around, and rushes back in. The smaller one goes down to the rock beside the anemone and fans a patch of tiny orange eggs with its side fins. Brain coral, tube sponges, fan corals and small anemones stand around them on pale lilac sand, in clear aqua and violet water.

![Preview](clownfish-in-the-anemone-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Anemone | 150 tentacles about 0.9 long, from sage at the foot to cream, with pink bulbs and hot pink tips, on a mauve foot |
| Clownfish | Two, 0.7 and 0.6 units long, orange with three white bands edged in black |
| Nest | 270 orange eggs on the side of a small tilted stone at the right |
| Home rock | A lilac rock with pink patches under the anemone |
| Reef | Seven boulders, two brain corals, two groups of tube sponges, ten sea fans and three small anemones |
| Seabed | Pale lilac knitted sand |
| Water | Sixteen light beams, 170 bubbles and 600 specks of lint |
| Sun | At -24, 34, -60, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.2 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Tentacles | `#f3dfb4` `#ead3a2` `#f7e8c6` |
| Tentacle foot | `#c4c98a` `#b6bd7c` `#d0d39c` |
| Tentacle bulbs | `#ff6fae` `#f7559c` `#ff8cc0` |
| Tentacle tips | `#ff3f92` `#f52f86` `#ff62a8` |
| Anemone foot | `#b46aa8` `#a75c9c` `#c27ab5` |
| White | `#ffffff` `#fbf8f2` |
| Black | `#14100f` `#1c1614` |
| Clownfish | `#ff6a0a` `#ff7a14` `#f55c02` |
| Fin edges and eggs | `#ff9426` `#ffa53a` |
| Lilac rock | `#8a6fb0` `#7a62a3` `#9a80bf` |
| Pink rock | `#b8629a` `#a9558c` `#c777aa` |
| Blue rock | `#5b6fa8` `#50639a` `#6a7eb6` |
| Sand | `#e6d6e8` `#d8c6de` `#f0e4f0` `#cdb8d6` |
| Sunny | `#ffc93c` `#f7b52a` `#ffd966` |
| Teal | `#38c7b4` `#2bb3a2` `#5ad8c6` |
| Coral red | `#ff6a4a` `#f0553a` `#ff8464` |
| Lime | `#a9d14e` `#98c23f` |
| Forest | `#4f8f4a` `#437f41` |
| Plum | `#a04bd0` `#8d3cc0` `#b365e0` |
| Pearl | `#fff0dc` `#ffe4c8` |

The colours of the water are set as one formula from the bottom to the top of the view. It is a deep blue at the bottom, then a clear reef blue, and pale aqua overhead where the sun shines through. Lighter and darker blue strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#f2fffb`, intensity 3.1, from -3, 9, 2.5, with soft 2048 px shadows |
| Fill light | Directional, `#c9c6ff`, intensity 1.5, from 4, 2, 7, no shadow |
| Sky and ground light | Hemisphere, `#b8f4f4` above and `#6a5bb0` below, intensity 1.9 |
| Fog | Fades into the painted colours behind it, from 4 to 24 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Tentacles:** sway together in slow waves that cross the anemone, and lean away from any fish that comes near
- **Larger fish:** weaves in and out of the tentacles. At 19 seconds it swims up to the lens and looks in
- **Smaller fish:** leaves for the nest at 20 seconds, fans the eggs with its side fins from 27 to 43 seconds, then goes home
- **Fins:** the side fins paddle, the tail beats, and the fins on the back ripple
- **Eggs:** tremble in the water that the fins push over them
- **Water:** strokes circle the sun and run sideways further away

## Film

It starts with the whole anemone and the reef, then moves in until it looks through the tentacles. The focus begins on the soft pink tips and racks to the fish behind them. It backs off as the big fish darts out, drops to the eggs with focus going between the parent and the patch, and comes back up to look through the tentacles at the pair. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.9, 1.6, 4.5 | The anemone | The larger clownfish | 38° |
| 6.5 s | -0.3, 2, 2.35 | The larger clownfish | The tips in front | 36° |
| 11 s | 0, 1.98, 2.2 | The larger clownfish | The larger clownfish | 32° |
| 15.5 s | 0.4, 2, 2.2 | Both fish | The tips in front | 34° |
| 19 s | 1.35, 2, 3.75 | The larger clownfish | The larger clownfish | 34° |
| 23 s | 1.5, 1.95, 3.5 | The larger clownfish | The larger clownfish | 34° |
| 28 s | 0.55, 1.25, 2.95 | The fish at its eggs | The smaller clownfish | 34° |
| 33.5 s | 0.75, 1.1, 2.75 | The fish at its eggs | The eggs | 28° |
| 39 s | 0.6, 1.15, 2.75 | The fish at its eggs | The smaller clownfish | 30° |
| 45 s | -0.2, 2.05, 2.4 | Both fish | The nearest tentacles | 36° |
| 51 s | -1.1, 2.1, 2.15 | The larger clownfish | The larger clownfish | 34° |
| 60 s | 0.9, 1.6, 4.5 | The anemone | The larger clownfish | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the smaller clownfish, the eggs, the reef. The head turns first and focus follows about a third of a second later.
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
