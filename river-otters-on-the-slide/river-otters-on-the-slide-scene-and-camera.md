# River otters on the slide: scene and camera

A family of four stitched yarn river otters plays on a muddy bank. They have sleek brown fur, cream throats, long whiskers and strong tapered tails. Each one runs up the hill, flops onto its belly, shoots down the curving slide and splashes into the green river. It swims back, climbs out and shakes off the drops. Ferns, mossy stones and round trees cover the bank. The sun hangs over the far shore in a sky of aqua, gold and light green brush strokes.

![Preview](river-otters-on-the-slide-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| River otters | Four, scaled 1.24 to 1.42, a quarter of a round apart. One round takes 33 seconds |
| Mud slide | A groove of about 10 units that falls almost four units in two bends |
| Ferns | About 210 on both banks |
| Mossy stones | About 105 |
| Grass | Up to 14,000 blades |
| Round trees | 34, near the top of the hill and across the river |
| River | Knitted water, about ten units wide |
| Far woods | A soft green wall 50 away |
| Sun | At 56, 19, -27, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 9.9 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| brown | `#6b4c39` `#7b5a44` `#5a3f2f` `#8a6850` `#4d3527` |
| cream | `#f0dcb8` `#e4cba0` `#f7e8cc` |
| pad | `#4a3128` `#5a3c30` |
| jet | `#131012` `#1c1718` |
| turf | `#7fb04a` `#94c25a` `#6b9c40` `#a9cf6c` `#86b552` |
| mud | `#7a5236` `#8c6040` `#6a452c` `#9a6e4c` |
| damp | `#5f4a30` `#6f5838` |
| fernC | `#5f9e3c` `#74b34a` `#4f8a34` `#8cc65c` |
| mossC | `#86b04a` `#9cc25c` `#739c3e` `#b2d070` |
| haze | `#b6d8a0` `#a6cd9a` `#c8e2ac` |
| Sky, horizon to top | `#fff0b0` `#ffdf86` `#e6e9a0` `#a9e0b8` `#62cfcf` `#36b0c4` |
| Sky near the sun | `#fff6cc` `#ffdc78` |
| Accent strokes | `#fff3c0` `#8fe0c8` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#fff0c8`, intensity 3, from (5,8,3), 2048 px soft shadows |
| Fill light | `#c6ecdf`, intensity 1.5, from (-5,4,-4), no shadow |
| Sky and ground light | `#dcf2e0` above, `#8a8050` below, intensity 1.7 |
| Fog | `#d6e8bd`, from 14 to 60 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Run:** up the bank for the first 7.4 seconds of each round, with a bending back.
- **Flop and slide:** it drops onto its belly, starts at 9.5 and reaches the water at 14.6, faster and faster.
- **Splash:** water drops, mud clods and two rings.
- **Swim:** dives under, comes up and paddles home in a curve.
- **Shake:** on the shore from 27.6 to 30.6, starting at the head. Drops fly.
- **Ferns and grass:** tremble in the wind.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera starts at the river, climbs to the top and rides down the slide right behind one otter from 9.5 to 15 seconds. It watches the otter swim home and shake at 29, runs up the bank with it at 35, and rides down again in front of its face at 43. The last shots show the others sliding and splashing.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 4.7, 0.96, 2.49 | The slide | Second otter | 46° |
| 5.2 s | 3.99, 0.55, 1.31 | Foot of the slide | Second otter | 42° |
| 7.4 s | -8.99, 4.75, 0.54 | First otter | First otter | 48° |
| 9.7 s | -8.77, 4.55, 0.97 | Down the slide | First otter | 50° |
| 10.3 s | -8.75, 4.54, 0.95 | Down the slide | First otter | 56° |
| 14.2 s | -0.76, 0.9, -0.01 | Down the slide | First otter | 58° |
| 16.4 s | 0.26, 0.54, -0.2 | The splash | The splash | 50° |
| 20.5 s | 1.5, 0.42, 4.92 | First otter | Its face | 38° |
| 24.8 s | 0.61, 0.75, 5.01 | First otter | Its face | 38° |
| 28 s | -2.3, 1.44, 4.11 | First otter | Its face | 36° |
| 31 s | -2.15, 1.41, 3.75 | Its face | Its eye | 27° |
| 34.4 s | -3.05, 2.15, 4.78 | First otter | Its face | 42° |
| 39.3 s | -8.56, 4.88, 3.04 | First otter | Its face | 42° |
| 42.4 s | -4.86, 3.97, 0.92 | Its face | Its face | 44° |
| 46.9 s | 1.55, 0.04, -0.64 | Its face | Its face | 46° |
| 49 s | 3.58, 0.6, 0.28 | The splash | First otter | 44° |
| 52.2 s | 0.41, 1.1, 2.08 | Fourth otter | Fourth otter | 44° |
| 56 s | 3.18, 0.49, 1.69 | The splash | Fourth otter | 42° |
| 60.5 s | 4.6, 0.78, 2.9 | The slide | Third otter | 46° |
| 66 s | Back to the start | The slide | Second otter | 46° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the sun (6.9 s), the river (18.2 s), fourth otter (23 s), ferns (36.6 s), the sun (62.6 s). The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
