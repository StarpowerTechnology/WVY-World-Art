# Marmots in the alpine meadow: scene and camera

Three yarn marmots live in an alpine meadow of blue gentians, white edelweiss and yellow arnica. Two of them stand upright and wrestle, pushing at each other's chests, swaying and shuffling. They are round and chubby, brown and frosted gray, with short bushy tails, dark caps and two big front teeth. A third lies on a flat rock, stands up and whistles three times, and all three freeze and stare the same way. Then the shoving starts again. Butterflies pass, seeds drift, and green slopes with small firs rise to pale snowy peaks. The sun is stitched yarn. The sky is brush strokes in clear blue and warm white.

![Preview](marmots-in-the-alpine-meadow-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Brown and gray marmots | They stand face to face in the middle, about 1 unit tall when upright |
| Whistler | On a flat rock at -1.95, -1.45, with its top 0.55 above the grass |
| Flowers | Up to 2,300 plants in drifts: blue gentians, white edelweiss and yellow arnica |
| Turf | 24,000 blades of short grass over knitted ground |
| Boulders | Up to 46 with orange and green lichen |
| Background | Small firs, 26 snowy mountains, nine butterflies, drifting seeds |
| Sun | At -14, 20, -62, enlarged 7.4 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 7.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Brown | `#7c6250` `#8b6f5a` `#6b5343` `#9a7e68` |
| Gray | `#8e867c` `#9f978c` `#7b736a` `#aea69a` |
| Ochre | `#cfa878` `#c19968` `#dcb98a` |
| Cap | `#3f332d` `#4c3e36` `#352a25` |
| Pale | `#dccfba` `#d0c1aa` `#e6dac8` |
| Nose | `#1c1718` `#272021` |
| Tooth | `#ffffff` `#fff9e6` |
| Tongue | `#d67a82` |
| Paw | `#4a3b34` `#57463d` |
| Claw | `#241e1d` `#312928` |
| Turf | `#7fae48` `#90bf58` `#6f9c3e` `#a2cc68` |
| Lime | `#b4d86c` `#c4e47e` |
| Dry | `#c0b468` `#a89c58` |
| Stone | `#a8a49e` `#96928d` `#bab6af` `#88847f` |
| Lich | `#d8a23c` `#c98f30` `#a6b85a` |
| Gent | `#2f55d8` `#2546c4` `#3f6af0` `#1f3cb0` |
| Gent in | `#8fb4ff` `#a8c6ff` |
| Edel | `#fbfaf2` `#f0efe4` `#ffffff` |
| Edel in | `#e6d27a` `#d8c266` |
| Arn | `#ffdf4a` `#ffd22e` `#ffe86e` |
| Arn in | `#e0a020` `#cc8c18` |
| Stem | `#6f9a48` `#82ac56` |
| Felt | `#b8c4a0` `#c8d2b2` |
| Rock | `#8a93a4` `#7a8395` `#9ba4b4` |
| Snow | `#ffffff` `#f2f8ff` `#e8f1fb` |
| Pine | `#4f7f58` `#5e9066` `#43704c` |
| Sky, horizon to top | `#fdf6e8` `#ffffff` `#5fb4f2` `#fffaf0` `#2f8fe0` |
| Around the sun | `#fffdf2` `#ffe9b4` |
| Accent strokes | `#ffffff` `#9ad2f8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff2d8`, intensity 3.5, from 5, 9, 7, with soft 2048 px shadows |
| Fill light | Directional, `#cfe6ff`, intensity 2, from -7, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#e8f5ff` above and `#8aa860` below, intensity 2.1 |
| Fog | `#d9e8f0`, from 20 to 110 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Wrestling:** two slow waves push the pair back and forth. Paws reach for the other one’s chest, back feet shuffle, mouths open
- **Whistle:** the third stands up at 20 seconds and whistles at 23, 24.1 and 25.2
- **Freeze:** from 23 to 36 seconds all three stand straight and look the same way. Only the wind moves
- **Butterflies:** nine wander between the flowers

## Film

Circles the wrestlers at flower height with blossoms close to the lens, closes in on the whistler at 23 seconds, holds on the frozen faces, then circles round behind them and back. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.5, 0.36, 3.9 | The wrestlers | Flowers | 34° |
| 6 s | 1.5, 0.36, 2.5 | The wrestlers | The wrestlers | 34° |
| 12 s | 0.2, 0.5, 2.1 | The wrestlers’ faces | The wrestlers’ faces | 34° |
| 17.5 s | -1.2, 0.4, 2.5 | The wrestlers | The wrestlers’ faces | 36° |
| 22 s | 0.5, 0.75, 2.9 | All three | Whistler | 34° |
| 24.4 s | -0.95, 1.25, 0.25 | Whistler | Whistler | 36° |
| 28.8 s | -0.1, 0.8, 2.1 | The wrestlers’ faces | The wrestlers’ faces | 36° |
| 36 s | 1.2, 0.4, 2.6 | The wrestlers | The wrestlers’ faces | 34° |
| 42 s | 2.6, 0.42, -0.1 | The wrestlers | The wrestlers | 36° |
| 47 s | 1.6, 0.42, -2.3 | The wrestlers | The wrestlers | 36° |
| 53 s | 2.7, 0.4, 0.5 | The wrestlers | Flowers | 36° |
| 60 s | 0.5, 0.36, 3.9 | The wrestlers | Flowers | 34° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the mountains, the flowers, the sun, the whistler, the sky behind you. The head turns first and focus follows about a third of a second later.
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
