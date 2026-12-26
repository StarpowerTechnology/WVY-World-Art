# Black bear and cubs: scene and camera

A yarn black bear sits at the foot of a tall pine with her back legs around the roots. She has glossy black fur, a tan muzzle, round ears and long claws. Three cubs hug the trunk and scoot up in small pushes: front paws reach, the body follows, the back feet catch up. Once a minute the lowest cub loses its grip and slides down into her lap. She lowers her head to it, looks up at the camera, and after a rest the cub climbs again. The pine has plated bark, broken stubs and a crown of long needle tufts. Blueberry bushes with round berries, ferns, moss, pine cones and pale rocks grow around them, with far conifers in the haze. The sun is stitched yarn. The sky is brush strokes in fresh green, cream and blue.

![Preview](black-bear-and-cubs-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Mother | About 2.75 tall as she sits against the pine |
| Three cubs | Around 1.5 long. They hug the trunk at about 2, 4 and 6 units |
| Pine | 17 units tall and up to 1.6 wide, with plates of bark, seven roots and long needles |
| Bushes | 44 blueberry bushes with shiny berries |
| Ground | 62 ferns, moss, grass, 16 pine cones and mossy rocks |
| Wood | 54 conifers in the background |
| Sun | At -21, 23, -67, enlarged 7.4 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.0 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Jet | `#2a2728` `#332f31` `#252223` `#3b3739` |
| Tan | `#b98d5c` `#c69a68` `#a87d50` |
| Nosy | `#17110f` `#221916` |
| Claw | `#6d6258` `#8a7d70` |
| Pad | `#54443e` `#614f47` |
| Inner | `#6a5750` `#5a4a45` |
| Tongue | `#b9606c` |
| Plate | `#9a6a48` `#a87653` `#8b5d3f` `#b08262` `#7d5540` |
| Crack | `#4a3226` `#55392b` |
| Needle | `#4f7f3a` `#5f8f42` `#3f6d34` `#74a04e` |
| Far | `#5a8a52` `#6a985c` `#4d7c4c` `#7fa868` |
| Moss | `#7f9a45` `#91aa52` `#6d8a3c` `#a3b862` |
| Duff | `#a8804f` `#b88e5a` `#96703f` |
| Bush | `#5f8f3a` `#73a245` `#4f7d34` `#8fb552` `#a8533a` |
| Berry | `#3f4f9a` `#4a5cac` `#35437f` `#6272b8` |
| Fern | `#6fa03f` `#82b24c` `#5d8c38` `#9cc25e` |
| Rock | `#9a9a92` `#aaa89f` `#8a8a84` |
| Stem | `#7a5a3c` `#8a6845` |
| Cone | `#7a5238` `#8c6144` |
| Sky, horizon to top | `#c9dd9a` `#e9ecc4` `#f4ecd0` `#a9d2e0` `#6fb0d8` |
| Around the sun | `#fff6c4` `#f4e29a` |
| Accent strokes | `#ffffff` `#9ccf8a` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff2cf`, intensity 3.6, from -5, 11, 8, with soft 2048 px shadows |
| Fill light | Directional, `#dff0ff`, intensity 2.1, from 8, 5, 6, no shadow |
| Sky and ground light | Hemisphere, `#d5ecf4` above and `#7d8a4a` below, intensity 2 |
| Fog | `#d5e3bd`, from 14 to 74 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Climbing:** small pushes with a rest after each: front paws first, then the back
- **Slide:** the lowest cub loses its grip at 19 seconds and lands in her lap at 22
- **Lap:** she looks down, holds it and sniffs it until 42, then it tries again
- **Mother:** looks up at the others, turns her head and flicks her ears
- **Wood:** needles, ferns and grass move in a light wind

## Film

Begins on the mother, climbs to the lowest cub, drops with it as it slides into her lap, then rises along the trunk past the second cub to the highest one under the branches, and pulls back wide before coming home. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.2, 1.5, 7.4 | Mother and cub | Blueberry bush | 36° |
| 6 s | 0, 2, 5.6 | Mother’s face | Mother’s face | 33° |
| 12 s | 0.3, 3.2, 5.4 | Lowest cub | Lowest cub | 33° |
| 18.6 s | -0.5, 3.6, 5.2 | Lowest cub | Lowest cub | 34° |
| 23.5 s | -0.2, 1.9, 5 | Mother’s lap | Lowest cub | 36° |
| 29.5 s | 0.6, 4.9, 5.6 | Middle cub | Middle cub | 33° |
| 36 s | 1.6, 7.2, 5.8 | Highest cub | Highest cub | 33° |
| 43 s | 2.7, 8.6, 6.6 | Highest cub | Highest cub | 38° |
| 51 s | 2.2, 4.2, 10.5 | Middle cub | Sun | 40° |
| 60 s | -0.2, 1.5, 7.4 | Mother and cub | Blueberry bush | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the lowest cub, the mother’s face, the highest cub, the treetop, the sun. The head turns first and focus follows about a third of a second later.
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
