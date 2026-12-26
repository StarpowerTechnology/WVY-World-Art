# Puffins on the sea cliff: scene and camera

A colony of yarn Atlantic puffins stands on a grassy sea cliff. They have black backs and collars, white fronts and cheeks, orange webbed feet, red-ringed eyes and bright beaks striped slate, yellow and orange. One flies in from the sea with seven silver fish hanging from its beak, spreads its wings, lands and folds them. Two face each other and tap their beaks together. One comes up out of its burrow, looks around and ducks back in, twice. Others look about, blink, waddle to a friend and stretch their wings, and three circle over the water. Pink sea thrift shakes in the wind. The cliff is knitted in layers with grass on the ledges, and waves burst white at its foot. The sky is fresh blue, white and pale yellow.

![Preview](puffins-on-the-sea-cliff-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Puffins | Seven close ones, one unit tall, seven more in coarser stitches behind them, and three in flight over the water |
| Faces | White cheeks, red rings and slate marks around dark eyes, a beak striped slate, yellow and orange |
| Fish | Seven silver sand eels, side by side across one beak |
| Cliff | Turf on top, then bands of light and dark rock, 11 units down to the surf, with grass on the ledges and white streaks |
| Burrow | A round mound with a dark hole, 0.8 wide, at the left |
| Sea thrift | 74 cushions of pink flowers on thin stems |
| Grass | Up to 9,500 single blades |
| Sea | Knitted rows 11 units below, with four places where waves burst |
| Sea stacks | Four tall rocks standing in the water far away |
| Sun | At -21, 21, -68, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.2 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Back and collar | `#191b20` `#13151a` `#21242a` |
| Front | `#fbfaf6` `#f4f2ec` `#ffffff` |
| Cheek | `#eceae4` `#f6f4ee` `#e2e2de` |
| Beak base | `#566779` `#4c5c6e` |
| Beak stripes | `#f7cf4a` `#efc238` |
| Beak tip | `#f2541b` `#e84813` `#fb6426` |
| Feet and legs | `#ff7a1c` `#f76d10` `#ff8a30` |
| Eye ring | `#d8321e` |
| Ink | `#0a0a0c` |
| White | `#ffffff` |
| Fish belly | `#dfe8f2` `#c7d4e2` `#f2f7fc` |
| Fish back | `#6f8aa8` `#5c7898` |
| Turf | `#6f9e3a` `#5f8f31` `#7dab46` `#548229` |
| Lush | `#8cbb4e` `#7aac40` `#9cc75e` |
| Dark rock | `#8d7f7a` `#7e716d` `#9b8c85` |
| Light rock | `#a8968a` `#b7a496` `#9a897f` |
| Wet rock | `#5d5757` `#514c4e` |
| Lichen | `#d9a23a` `#c98f2c` |
| White streaks | `#f2efe6` `#e6e2d6` |
| Soil | `#5a4030` `#4c3527` `#684c39` |
| Sea thrift | `#f58ab4` `#ee74a4` `#fba3c6` `#e8649a` |
| Pale sea thrift | `#fbc4da` `#f8b4d0` |

The colours of the sky are set as one formula from the bottom to the top of the view. It is pale warm yellow at the horizon, then almost white, then a fresh sky blue, and a deeper blue overhead. White and light blue accent strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff3d6`, intensity 3.2, from -6, 9, 2.5, with soft 2048 px shadows |
| Fill light | Directional, `#e6f2ff`, intensity 1.5, from 5, 4, 7, no shadow |
| Sky and ground light | Hemisphere, `#bfe2fb` above and `#7d9a5c` below, intensity 1.75 |
| Fog | Fades into the painted colours behind it, from 22 to 140 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **The one with fish:** flies in from the sea, tips up, beats its wings hard, lands at 20 seconds and folds them. At 50 seconds it runs off the edge and flies out again
- **The pair:** stand face to face and swing their beaks together in short bursts, with rests between
- **The shy one:** comes up out of the burrow at 40 and 45 seconds, looks about and drops back in
- **Others:** turn their heads in quick jumps, blink, waddle to a friend and stretch their wings
- **Three in the air:** circle over the water twice in a minute
- **Sea thrift and grass:** shake quickly and lean with slow gusts
- **Sky:** strokes circle the sun and run sideways further away

## Film

It starts out over the sea, low against the cliff, rises over the edge and settles among the birds at their eye level. It waits for the one with the fish, looks closely at its beak, moves to the pair as they tap beaks, then to the burrow, and lifts back out over the sea. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 6.5, -5.5, 19 | The cliff | The cliff | 46° |
| 7 s | 3.2, 1.9, 8.2 | The colony | The colony | 44° |
| 13 s | 0.9, 1, 2.35 | The colony | A resting puffin | 42° |
| 16.4 s | 0.25, 0.78, 1.6 | The puffin with fish | The puffin with fish | 38° |
| 25 s | 0.05, 0.82, 0.75 | Its beak full of fish | Its beak full of fish | 32° |
| 31 s | -1.02, 0.86, 0.85 | The pair tapping beaks | The pair tapping beaks | 34° |
| 37.5 s | -1.15, 0.82, 0.45 | The pair tapping beaks | The pair tapping beaks | 32° |
| 43 s | -2.75, 0.74, 0.55 | The burrow | The burrow | 34° |
| 49 s | -2.6, 0.68, 0.2 | The burrow | The burrow | 30° |
| 54 s | 1.2, 1.5, 2.4 | The colony | The one that stretches | 44° |
| 60 s | 6.5, -5.5, 19 | The cliff | The cliff | 46° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the surf, the pair tapping beaks, a resting puffin, the one of the pair. The head turns first and focus follows about a third of a second later.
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
