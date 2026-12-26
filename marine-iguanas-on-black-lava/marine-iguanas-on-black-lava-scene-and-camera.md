# Marine iguanas on black lava: scene and camera

Five marine iguanas lie in a pile on black lava, two of them sprawled over the other three. They are knitted in black and charcoal with red and green patches, a row of pale spikes from the neck to the tail, amber eyes with pink lids, a thin pink mouth and blunt faces crusted with white salt. They nod, look about, blink and breathe, and every few seconds one draws its head back and sneezes a cloud of white salt beads. Seven red crabs with cream claws walk sideways round them. The lava lies in ropes with rust patches and lines of dried salt. Turquoise swell breaks on the rocks behind, throwing white yarn spray high into the air, and the wind carries drops over the iguanas and past the lens. The sky is hot white, aqua and yellow strokes.

![Preview](marine-iguanas-on-black-lava-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Iguanas | Five, each about one unit long without the tail. Three lie on the rock and two sprawl over them, all facing the camera a little to the right |
| Faces | Blunt, with white salt on the crown and nose, amber eyes with pink lids and a thin pink mouth |
| Crabs | Seven red ones with cream claws, walking sideways in front, beside and behind |
| Lava | Black ropes of rock with rust patches and lines of dried salt, falling to the sea behind. Green weed near the water and eight boulders |
| Waves | Three places where the swell bursts, one every 2 seconds in turn, up to 3 units high |
| Spray | 420 drops that the wind carries forward over the pile |
| Sea | Knitted rows at 1.05 below the rock |
| Sun | At -19, 20, -70, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.6 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Soot | `#2b2c2e` `#232426` `#34353a` `#1e1f22` |
| Jaw | `#6b6d6c` `#5d5f60` `#777976` |
| Charcoal | `#4a4b4e` `#3f4043` |
| Brick | `#c23a26` `#a92f20` `#d24a30` |
| Moss | `#4fa07c` `#3f8f70` `#63b48c` |
| Salt | `#fdfcf6` `#f0eee4` `#ffffff` |
| Spike tips | `#d9cfb4` `#c9bd9e` `#e6dec6` |
| Ochre | `#d9a441` |
| Lips and eye rims | `#d98a84` |
| Ink | `#08080a` |
| Copper | `#d9822e` `#e0903a` |
| White | `#ffffff` |
| Scarlet | `#e8301e` `#d42616` `#f2452c` |
| Coral | `#ff7a3c` `#f56a30` |
| Crab belly | `#8fd0e0` `#a8dcea` |
| Claws | `#ffe8c8` |
| Lava | `#1d1c20` `#242328` `#2c2a2e` `#18171b` |
| Ash | `#3a373c` `#454046` |
| Rust | `#5a3028` `#4a2822` |
| Seaweed | `#3f7a3a` `#56913f` `#2f6a36` |
| Dried salt | `#d8d6c8` `#c6c4b8` |

The colours of the sky are set as one formula from the bottom to the top of the view. It is strong yellow at the horizon, then a hot white, then pale aqua, and turns a clear turquoise overhead. White and aqua accent strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff6dc`, intensity 3.5, from -4.5, 7, 3.2, with soft 2048 px shadows |
| Fill light | Directional, `#dff6f4`, intensity 1.6, from 5, 3, 6, no shadow |
| Sky and ground light | Hemisphere, `#d8f4ee` above and `#6a6a50` below, intensity 1.7 |
| Fog | Fades into the painted colours behind it, from 18 to 120 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Iguanas:** nod in short bursts, turn their heads in small quick moves, blink and breathe
- **Sneezes:** ten in a minute, spread over the five. The head draws back, jerks down, and 260 white beads leave the two nostrils
- **Crabs:** walk sideways from place to place, stop, and open and close their claws. Leg steps are tied to the distance they travel
- **Waves:** burst upward behind the rock, and foam rings spread where they fall
- **Spray:** crosses the pile from back to front after a burst while the camera moves along the faces
- **Sky:** strokes circle the sun and run sideways further away

## Film

It opens low in front of the pile as a wave bursts behind it, then slides along the row of faces from 7 to 30 seconds, one iguana at a time, with the lens moving from one pair of eyes to the next while drops fly past. It drops to crab height at 36, looks back along the row from the side at 42, rises over the backs to follow the spikes at 48, and pulls back to the start. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.6, 0.72, 3.35 | The pile | The third face | 44° |
| 7 s | -2, 0.5, 2.35 | The first face | The first face | 38° |
| 11 s | -1.35, 0.46, 1.72 | The first face | The first face | 34° |
| 14.5 s | -0.85, 0.6, 1.66 | The second face | The second face | 34° |
| 18.5 s | -0.38, 0.44, 1.7 | The third face | The third face | 34° |
| 22.5 s | 0.1, 0.62, 1.68 | The fourth face | The fourth face | 34° |
| 27 s | 0.62, 0.44, 1.75 | The fifth face | The fifth face | 34° |
| 31 s | 1.15, 0.4, 2.1 | The fifth face | The fifth face | 36° |
| 36 s | 1.7, 0.26, 2.75 | A red crab | A red crab | 40° |
| 42 s | 2, 0.62, 1.45 | The row of faces | The fifth face | 38° |
| 48 s | 1.35, 1, 1.55 | The back spikes | The back spikes | 40° |
| 54 s | 1.4, 0.9, 2.9 | The pile | The second face | 44° |
| 60 s | 0.6, 0.72, 3.35 | The pile | The third face | 44° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun, the another crab, the breaking wave. The head turns first and focus follows about a third of a second later.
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
