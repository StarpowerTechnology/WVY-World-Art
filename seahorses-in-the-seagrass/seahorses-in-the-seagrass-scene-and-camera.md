# Seahorses in the seagrass: scene and camera

Two yellow yarn seahorses face each other in a knitted seagrass meadow with their tails hooked together. Each has a body of raised rings and ridges, a small five-point crown, a long snout, gold eyes with dark centers, and tiny fins on the back and cheeks that flutter fast. They rise together out of the grass, turn slowly round each other and warm from yellow to soft orange, then sink back and turn yellow again. Hundreds of green blades, each a chain of V stitches, bend back and forth and part in front of the lens. A thin striped pipefish stands among them, swaying like a blade. The water is lime green above and teal below.

![Preview](seahorses-in-the-seagrass-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Seahorses | Two, each about two units tall, face to face at 1.2 units, with their tails crossed and hooked at the middle |
| Pipefish | One, 1.5 units long, standing upright among the blades at the left |
| Seagrass | About 900 blades, short ones near the pair and tall ones up to more than three units around them |
| Seabed | Pale knitted sand with 260 pebbles and shells, three stones, a sponge, two sea fans and an anemone |
| Water | Twenty light beams, 200 bubbles and 700 specks of lint |
| Sun | At -18, 30, -64, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 3.6 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Body | `#ffc51a` `#ffbb0c` `#ffd23a` |
| Back and snout | `#f0980a` `#e58c08` `#f7a51c` |
| Ridges and fins | `#ffe47a` `#ffdf66` |
| Fin ribs | `#fff3c8` `#fff0ba` |
| Dark | `#1a120a` `#24180c` |
| White | `#ffffff` |
| Brown | `#9a5a10` `#8a500e` |
| Pipefish | `#c99a3e` `#bb8d34` `#d6a94c` |
| Pipefish bands | `#6b5a22` `#5f501e` |
| Old blade tips | `#c2d45a` `#b4c84e` `#d2df76` |
| Sand | `#f0e2b6` `#e6d5a4` `#f7ecc8` `#dccb98` |
| Stone | `#7fa08c` `#6f917e` `#90b09c` |
| Shell | `#f6c7b0` `#f0b79c` `#ffe6d2` |

The colours of the water are set as one formula from the bottom to the top of the view. It is dark teal at the bottom, then a deep sea green, then fresh green, and a pale yellow green overhead where the sun shines through. Lighter and darker green strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff8e2`, intensity 3.2, from -3, 9, -2, with soft 2048 px shadows |
| Fill light | Directional, `#fff3dc`, intensity 1.7, from 4, 3, 8, no shadow |
| Sky and ground light | Hemisphere, `#f6f3cf` above and `#5a9a86` below, intensity 1.8 |
| Fog | Fades into the painted colours behind it, from 5 to 21 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Pair:** turns three times in a minute, rises one unit between 4 and 24 seconds, and sinks back at the end
- **Colour:** an orange pink runs from the heads down between 12 and 26 seconds and fades after 50
- **Fins:** the back fins flutter three to four times a second, and so do the tiny ones behind the cheeks
- **Heads:** nod toward each other, most at about 44 seconds
- **Pipefish:** sways exactly like the blades beside it
- **Seagrass:** bends in slow waves and parts in front of the lens
- **Camera:** goes round with the pair, so they stay in view while the background turns
- **Water:** strokes circle the sun and run sideways further away

## Film

It circles the pair exactly as fast as they turn, so they stay still in the frame while the meadow and the sun slide past behind them. It moves in on the linked tails, rises to one face, finds the pipefish in the grass at about 33 seconds, then closes in on the two snouts before drifting back. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.25, 1.35, 4.7 | The pair | The first seahorse | 36° |
| 8 s | -0.3, 1.45, 3.3 | The pair | The first seahorse | 38° |
| 15 s | 0.2, 1.35, 2.35 | The linked tails | The linked tails | 34° |
| 22 s | -0.35, 2.25, 2.3 | The first seahorse | The first seahorse | 30° |
| 28 s | 0.5, 1.55, 2.5 | Their bodies | The first seahorse | 38° |
| 33.5 s | 0.75, 1.55, 2.35 | The pipefish | The pipefish | 25° |
| 39 s | 0.5, 1.75, 2.9 | The pair | The first seahorse | 36° |
| 46 s | 0.3, 2.9, 2.3 | The two snouts | The second seahorse | 30° |
| 52 s | -1.1, 2.1, 2.5 | The pair | A back fin | 36° |
| 60 s | 0.25, 1.35, 4.7 | The pair | The first seahorse | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the seagrass, the first seahorse, a back fin. The head turns first and focus follows about a third of a second later.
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
