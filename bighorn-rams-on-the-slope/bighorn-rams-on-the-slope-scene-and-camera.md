# Bighorn rams on the slope: scene and camera

Two yarn bighorn rams face each other on a rocky slope. They have tan wool, white rumps and muzzles and heavy ridged horns that wind through a full curl. They stare, one paws the ground, then both rear up on their back legs, take two steps, drop and meet horn to horn. Dust bursts from their hooves and pebbles jump. They shake their heads, step back and do it again. Silver sagebrush, bunchgrass and red paintbrush grow between pale boulders, with smoky peaks behind. The sun is stitched yarn. The sky is brush strokes in apricot, blue and smoky purple.

![Preview](bighorn-rams-on-the-slope-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Tan ram | Comes from the left. About 1.2 long and 1.35 tall at the horns |
| Dark ram | Comes from the right. A little smaller, in darker wool |
| Slope | Rises away from the camera by 0.15 for each unit, almost level where the rams stand |
| Boulders | Fourteen large pale ones with orange lichen, and up to 150 small stones |
| Sagebrush | Up to 620 silver bushes from three patterns, with yellow tips |
| Grass and paintbrush | Bunches of dry grass and a few red flower spikes |
| Mountains | 24 in smoky purple, in two rings |
| Sun | At 15, 23, -60, enlarged 7.6 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 8.0 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Tan | `#a48b70` `#b2997d` `#937b61` `#c0a88c` |
| Dk | `#705a4a` `#624d3f` `#7f6755` |
| White | `#f6f0e4` `#ece4d4` `#fffaf0` |
| Horn | `#c49a68` `#b58a58` `#d2ac7c` |
| Horn d | `#7c5a3a` `#6c4c30` |
| Nose | `#4a3a38` `#3c2f2e` |
| Hoof | `#2c2522` `#38302b` |
| Inner | `#c9a894` `#b89682` |
| Tongue | `#b87078` |
| Rim | `#e8d8bc` |
| Dirt | `#cdb698` `#bda588` `#dac5a8` `#ad957a` |
| Peb | `#ddcfbc` `#cbbba6` `#b8a896` `#e8ddcc` |
| Sage | `#a8b89a` `#96a888` `#bac8ac` `#8a9c80` |
| Sage y | `#d8d084` `#c8be70` |
| Twig | `#7a6452` `#68543f` |
| Grass | `#d8c278` `#c8b060` `#e6d490` |
| Paint r | `#e8543a` `#f06a48` `#d84430` |
| Lich | `#c88a4a` `#a8b070` |
| Rock a | `#a08c9c` `#8e7c90` `#b09cac` |
| Rock b2 | `#8a80a8` `#7a7098` `#9a90b6` |
| Snow | `#fff6f0` `#f6ecf0` |
| Sky, horizon to top | `#ffb884` `#ffe2c0` `#7ba6e6` `#ffd2a4` `#7f6aa8` |
| Around the sun | `#fff4dc` `#ffb26e` |
| Accent strokes | `#ff9f6a` `#a596cc` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe6c4`, intensity 3.6, from 6, 8, 7, with soft 2048 px shadows |
| Fill light | Directional, `#cdd0ff`, intensity 2, from -7, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#f0e4ee` above and `#a58458` below, intensity 2 |
| Fog | `#dcc3c4`, from 22 to 120 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Clash:** both rear up, take two steps on their back legs, drop and meet. It happens twice, at about 11 and 37 seconds
- **Slow motion:** the story clock drops to a tenth of its speed as the horns meet and picks up again five seconds later
- **Dust and pebbles:** 64 puffs and 150 pebbles leave the hooves on landing and fly on real arcs
- **After it:** they shake their heads, then step back 1.6 units each with their feet planted
- **Dark ram:** paws the ground before the next round

## Film

Starts wide and moves in as they rear up. Time slows down as the horns meet, at about 11 and 37 seconds, so the dust and pebbles hang in the air. Between the two it stays close on each ram as it shakes its head and steps back. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3.6, 0.95, 6.6 | Both rams | Sagebrush | 40° |
| 5 s | -1.2, 1, 5.9 | Both rams | Both rams | 38° |
| 9.4 s | 0.5, 0.8, 6.2 | Both rams | Both rams | 44° |
| 11.5 s | 0.5, 0.8, 4 | The point where the horns meet | The point where the horns meet | 38° |
| 16 s | 0.95, 0.95, 2.7 | The point where the horns meet | Tan ram’s face | 34° |
| 20 s | -0.3, 1.15, 2.8 | Tan ram | Tan ram’s face | 34° |
| 24.7 s | -1.1, 1.1, 3.2 | Tan ram | Tan ram’s face | 34° |
| 26.2 s | 1.5, 1, 3.3 | Dark ram | Dark ram’s face | 34° |
| 34.4 s | 1.6, 0.6, 6 | Both rams | Both rams | 44° |
| 36.9 s | 0.7, 0.5, 3.4 | The point where the horns meet | The point where the horns meet | 40° |
| 41.8 s | -0.7, 0.72, 2.5 | The point where the horns meet | Dark ram’s face | 36° |
| 48 s | -1.4, 1.25, 4 | Both rams | Tan ram’s face | 40° |
| 60 s | -3.6, 0.95, 6.6 | Both rams | Sagebrush | 40° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the mountains, the tan ram’s face, the sun, the dust, the sagebrush. The head turns first and focus follows about a third of a second later.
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
