# Leafcutter ants on parade: scene and camera

A long line of leafcutter ants in yarn marches over a mossy log. Every ant holds a cut piece of leaf upright like a green sail, and on the first leaf rides a tiny sister. The line climbs over a twig, comes down past a red mushroom with white flecks and disappears one by one into a hole in a mound of earth. The camera is as small as the ants. Grass towers over it like trees, and dew drops are as big as heads. The sky is brush strokes in warm yellow and turquoise, and a sun stitched from white yarn shines between the blades.

![Preview](leafcutter-ants-on-parade-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Ants | 40, each about half a metre long here, 0.72 apart on one path, always 3 legs on the ground. The one the camera follows is built from finer stitches |
| Leaf pieces | One for each ant, four shapes in four greens |
| Little sister | A third as big, sits on the leaf of the first ant |
| Log | Lies along the path from x -20 to 3, about 2.2 thick, half sunk in the soil, with moss on top |
| Twig | Lies across the log at x -4.3, 0.34 thick |
| Mushrooms | Four, the tallest near the path at 4.35, 1.55 high, behind the ants |
| Nest | A mound at x 8.6 with a hole 0.8 wide that goes down into the dark |
| Grass | Blades from 4.5 to 10 metres high, up to 150 of them |
| Clover, dry leaves, dew | Round the path |
| Sun | At -26, 24, -68, enlarged 6.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 8.7 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Leaf green | `#3f7a2c` `#4d8f33` `#5fa53c` `#347026` |
| Lime | `#86b83c` `#9ac74a` `#78aa34` |
| Deep | `#245c33` `#2d6b3a` `#1f5130` |
| Teal | `#2f7a58` `#3a8a63` `#276a4d` |
| Moss | `#5f7f2e` `#6f9136` `#4f6f2a` `#7da03e` |
| Bark | `#6b5138` `#7b5e42` `#5b442f` `#83694c` |
| Stems | `#8aa04a` `#7a9040` |
| Ruby | `#d2332f` `#e4503a` `#b8252c` |
| Rose | `#e05a8a` `#f07fa6` `#d1477a` |
| Ant bodies | `#a82a16` `#9c2412` `#b8381e` `#8c1e10` |
| Lighter bands and legs | `#c4552c` `#ce6236` `#b84a24` |
| Jaws and feet | `#7a2412` `#6c1f10` `#862a16` |
| Claws and teeth | `#2a1410` `#351a14` |
| Leaf veins | `#d2ec92` `#c2e080` |
| Soil | `#6b4a30` `#7a563a` `#5c3f28` `#87623f` |
| Dark soil in the nest | `#4a3120` `#553926` `#3f2a1b` |
| Moss on the log | `#6f9a38` `#82aa44` `#5f892e` `#94b852` |
| Mushroom cap | `#d8261c` `#e23428` `#c81c16` `#ee4434` |
| Mushroom stem and flecks | `#fbf3e2` `#f3e8d2` `#fffaf0` |
| Mushroom gills | `#f2dfc6` `#e6cfb2` |
| Sky, horizon to top | `#fdf07a` `#f6f39a` `#bff0d6` `#4fd8e0` `#22b4d8` |
| Around the sun | `#fffbd0` `#fff06a` |
| Accent strokes | `#fffde0` `#8be8e2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff3c4`, intensity 3.8, from -3.5, 7, 4.5, with soft 2048 px shadows |
| Fill light | Directional, `#e4ffe8`, intensity 1.4, from 4, 1, 6, no shadow |
| Sky and ground light | Hemisphere, `#d8fbff` above and `#a08a4a` below, intensity 2.1 |
| Fog | `#d3efc9`, from 8 to 34 units. The sun and the sky ignore it |
| Light through leaves | Soft patches that drift over everything in the shade of the trees |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **March:** the line moves 28.8 metres in 54 seconds, exactly 40 ants further, so the loop never shows
- **Legs:** the first and last leg on one side step together with the middle leg on the other. Every foot finds the real height of moss, twig or soil
- **Leaves:** lean and flutter in the breeze and fold back as the ant goes into the hole
- **Feelers:** search all the time, each on its own
- **Little sister:** holds on and rocks with the leaf
- **Grass:** bends slowly high above
- **Sky:** strokes circle the sun and run sideways further away

## Film

Walks beside one ant at ground level, near enough to see its eye, then looks along the line, lets the leaf pass overhead, climbs the twig with it, goes past the mushroom and down to the hole. The ant goes in at 36 seconds. The camera turns, flies back over the whole parade and joins the next ant. The film is 54 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | The ant you follow, plus 0.62, 0.3, 1.15 | The ant and her leaf | The ant and her leaf | 36° |
| 6 s | The ant you follow, plus 0.5, 0.16, 0.62 | Her face | Her face | 34° |
| 11 s | The ant you follow, plus 0.75, 0.24, 0.8 | The ant and her leaf | The ant and her leaf | 38° |
| 16.5 s | The ant you follow, plus -0.5, 0.34, 1 | The ant in front of her | The ant and her leaf | 40° |
| 22 s | The ant you follow, plus 0.3, 0.02, 0.95 | Her leaf | Her face | 44° |
| 27 s | The ant you follow, plus -0.2, 0.14, 1.35 | The red mushroom | The ant and her leaf | 46° |
| 31 s | The ant you follow, plus 0.55, 0.32, 1.1 | The ant and her leaf | The ant and her leaf | 38° |
| 36 s | The middle of the path, plus 8.5, 0.95, 1.75 | The hole in the mound | The hole in the mound | 38° |
| 41.5 s | The middle of the path, plus 5.4, 1.9, 4.6 | The parade | The parade | 42° |
| 47 s | The middle of the path, plus -1, 1.75, 4.2 | The twig on the log | The twig on the log | 42° |
| 54 s | The next ant, plus 0.62, 0.3, 1.15 | The ant and her leaf | The ant and her leaf | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at her leaf, the ant in front of her, the sun, the tall grass, the hole in the mound, the red mushroom. The head turns first and focus follows about a third of a second later.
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
