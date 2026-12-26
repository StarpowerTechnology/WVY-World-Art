# Moose in the birches: scene and camera

A yarn bull moose walks a slow lap through golden birches in light rain. He is dark brown with long pale legs, a drooping nose, a shaggy flap of skin swinging under his chin, and broad flat antlers. He steps past the puddles, pushes through a thicket that bends and springs back, stops and shakes the water off from head to tail, then reaches up and strips the yellow leaves from a branch in two pulls. Rain rings spread on the puddles, wet leaves cover the ground, and white trunks fill the background. The sun is stitched yarn. The sky is brush strokes in silver, mustard and blue-gray.

![Preview](moose-in-the-birches-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Moose | 2.6 tall at the head, with antlers more than two units wide. It walks a circle of 5 units radius once a minute |
| Birches | 74 white trunks with dark dashes and yellow leaves |
| Path | Wet earth with four puddles and stones, covered with 4,200 fallen leaves |
| Thicket | 26 young birches, each with its own hinge, that bend aside and spring back |
| Branch | 120 leaves that disappear one after another as it pulls them off |
| Rain | 330 threads, plus mist, breath and falling leaves |
| Sun | At 12, 19, -64, enlarged 7.6 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.9 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Dark | `#43352d` `#382b25` `#4e3f36` `#2e2420` |
| Warm | `#66503f` `#745c49` |
| Pale | `#b9a78e` `#a8967e` `#c8b79e` `#d1c2ab` |
| Muz | `#7b6655` `#8a7462` `#6c584a` |
| Rim | `#b9a48c` `#a8927a` |
| Nose | `#2b211e` `#352925` |
| Hoof | `#1c1614` `#27201c` |
| Horn | `#cfae82` `#c09e72` `#dcbf96` `#b39168` |
| Tine | `#f0e0bd` `#e4d0a6` |
| Inner | `#a98d78` `#b99d86` |
| Tongue | `#a85c64` |
| Bark | `#f1ede6` `#e4ded6` `#faf7f1` `#d6cec6` |
| Dash | `#37313a` `#473f46` `#2a262b` |
| Gold | `#f3c52e` `#e9b021` `#f8da5c` `#d8981c` `#ffe27a` |
| Rust | `#c8742a` `#b8601f` `#d98a38` |
| Twig | `#6a4a3e` `#7a584a` `#56392f` |
| Wet | `#5c4a3a` `#6a5644` `#4d3e32` `#78624c` |
| Moss | `#7f8a3c` `#919c4a` `#6d7834` |
| Grass | `#b8a34a` `#a08f3e` `#cbb75c` `#8b8a40` |
| Stone | `#8b9096` `#7b8087` `#9da2a8` |
| Sky, horizon to top | `#e2c878` `#e6e8e9` `#aab8c6` `#cfb45c` `#8598ab` |
| Around the sun | `#fbf6e2` `#ecdca6` |
| Accent strokes | `#d9b244` `#93a7bc` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff1d0`, intensity 3, from 6, 10, 4, with soft 2048 px shadows |
| Fill light | Directional, `#cbd9e8`, intensity 2, from -6, 4, 6, no shadow |
| Sky and ground light | Hemisphere, `#e4ebf0` above and `#8a7a4a` below, intensity 2 |
| Fog | `#ccd0d0`, from 11 to 54 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** long steps through the puddles, with rings where the hooves land
- **Thicket:** at 11 to 19 seconds it pushes through and the saplings bend
- **Shake:** at 21 seconds the body, neck, skin flap and ears shake one after another and 110 drops fly off
- **Meal:** from 34 to 46 seconds it takes the branch and strips it twice
- **Leaves:** fall slowly the whole time

## Film

Lies on the wet ground and looks up as he steps past, walks beside him through the thicket, stands in front for the shake with drops flying, then rises to his face as he pulls the leaves from the branch and leads him back to the puddles. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.55, 0.55, 7.3 | Low | Puddle | 44° |
| 4.4 s | 0.35, 0.3, 6.9 | Front | Moose’s face | 50° |
| 6.4 s | 0.1, 0.24, 6.75 | Moose | Moose’s face | 52° |
| 10.8 s | -1.5, 0.6, 8.1 | Moose | Moose’s face | 42° |
| 14.5 s | -6.9, 1.5, 4.6 | Front | Thicket | 42° |
| 19.5 s | -8.2, 1.35, -1.4 | Front | Moose’s face | 42° |
| 24.5 s | -8.6, 1.5, 0.4 | Front | Moose’s face | 42° |
| 27.6 s | -6.3, 3.1, 2.2 | Front | Moose’s face | 42° |
| 31 s | -1.5, 1.3, 0.1 | Front | Moose’s face | 40° |
| 36.5 s | 2.15, 2.1, -3.1 | Mouth | Moose’s face | 34° |
| 43 s | 1.45, 1.85, -3 | Moose’s face | Moose’s face | 32° |
| 49 s | 3.2, 1.2, 1.1 | Moose | Moose | 44° |
| 60 s | 0.55, 0.55, 7.3 | Low | Puddle | 44° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the antlers, the sun, the thicket, the wood, the branch it eats from, the puddle. The head turns first and focus follows about a third of a second later.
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
