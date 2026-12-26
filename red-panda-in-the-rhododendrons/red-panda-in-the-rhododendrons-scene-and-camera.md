# Red panda in the rhododendrons: scene and camera

A yarn red panda walks along a mossy bough among pink rhododendron flowers in a cloud forest. It has rust-red fur, a white face with red tear marks, black legs and belly and a thick ringed tail. It wobbles and swings its tail for balance, sits down among the flowers, takes a sprig of bamboo in one paw and nibbles the leaf until only a stub is left. Then it licks its lips and walks back. Open pink trusses hang over dark leathery leaves, bamboo leans in, petals fall, and mist moves between the mossy trunks. The sun is stitched yarn. The sky is brush strokes in blush, pearl and soft green.

![Preview](red-panda-in-the-rhododendrons-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Red panda | About 0.95 long without the tail, which adds 1.1. It walks from -3.1 to 0.55 along the branch |
| Branch | A mossy bough 12 units long and two thirds of a unit thick, with side branches |
| Rhododendrons | Large sprays on the branch, seven flower balls close to the lens and 26 bushes behind |
| Bamboo | Five tall canes behind the seat and one shoot that hangs down within reach |
| Trees | Forty pale mossy trees in the mist |
| Ground | Mossy forest floor 6.5 units below, with ferns |
| Mist | 44 soft wisps drifting between the trunks |
| Sun | At -15, 19, -62, enlarged 7.8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 7.0 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Rust | `#ab4a2a` `#b85430` `#9a3f22` `#c4623a` |
| Deep | `#8e3519` `#7f2e16` `#9c3d1e` |
| White | `#fbf6ec` `#f2ebdd` `#fffbf3` |
| Black | `#231d20` `#2c2528` `#1b1619` |
| Sand | `#e2a267` `#d69358` `#ecb27a` |
| Nose | `#15110f` `#1d1816` |
| Tongue | `#d0727c` |
| Claw | `#e8dcc6` `#d8caae` |
| Bark | `#7a6656` `#6b5849` `#8a7564` `#5e4d41` |
| Moss | `#7fa046` `#93b456` `#6b8c3a` `#a8c668` |
| Wet m | `#55763a` `#48682f` |
| Leaf | `#3f7a4a` `#4c8c56` `#326a3e` `#5f9c60` |
| Under | `#b08a5a` `#a07c50` |
| Pink | `#ff8fbd` `#f76fa8` `#ffb0d2` `#ff9fc8` |
| Rose | `#e84f90` `#d93f80` `#f0619c` |
| Pale pk | `#ffd3e6` `#ffc2dc` |
| Pollen | `#ffe9b8` `#f6d58c` |
| Bamb | `#9cc04c` `#aed060` `#86ac3e` |
| Bamb l | `#8fb552` `#a0c466` `#7ca444` |
| Cane | `#a9a860` `#989a54` `#b8b872` |
| Fern | `#79ae52` `#8cc060` `#659a44` |
| Lichen | `#d4e0c0` `#c4d4b0` |
| Far m | `#93ab86` `#a3b996` `#849d78` |
| Sky, horizon to top | `#fbd3d8` `#fbf4ee` `#d2e6cc` `#f4c3cc` `#bcd8b8` |
| Around the sun | `#fffaf2` `#ffdfe0` |
| Accent strokes | `#ffffff` `#b9dcb6` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff1e0`, intensity 3.3, from 5, 8, 7, with soft 2048 px shadows |
| Fill light | Directional, `#dcebe6`, intensity 2, from -6, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#f4f4ee` above and `#7f9a78` below, intensity 2.1 |
| Fog | `#dfe7dd`, from 7 to 44 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** a slow four-beat walk along the branch with the tail held out behind
- **Wobble:** at 8 seconds the body rocks and the tail swings the other way to balance it
- **Meal:** it sits at 16 seconds, takes a sprig at 19 and eats it down to a stub by 41
- **Afterwards:** it licks its lips, turns round and walks home
- **Air:** mist drifts, petals fall, bamboo leaves stir

## Film

Looks through a frame of rhododendron flowers as the red panda comes into view, follows the wobble, then moves closer in steps as it sits and eats, up to its face. It pulls back along the bough as the panda walks home. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3.7, 1, 6 | Branch | Near flowers | 34° |
| 5.5 s | -2.7, 0.85, 5.2 | Red panda | Red panda | 34° |
| 11.5 s | -0.9, 0.75, 3.7 | Red panda | Red panda | 35° |
| 17 s | 1.6, 1.15, 3.4 | Red panda | Red panda’s face | 34° |
| 23 s | 1.25, 0.95, 2.75 | Red panda’s face | Red panda’s face | 29° |
| 29.5 s | 0.75, 0.98, 2.15 | Mouth | Red panda’s face | 27° |
| 36 s | -0.25, 0.7, 2.5 | Red panda’s face | Red panda’s face | 28° |
| 42 s | -1.3, 1.35, 3.6 | Red panda | Red panda’s face | 34° |
| 48.5 s | 1.5, 0.7, 4 | Red panda | Red panda | 36° |
| 55 s | -0.4, 1.3, 5.6 | Red panda | Flowers on the right | 36° |
| 60 s | -3.7, 1, 6 | Branch | Near flowers | 34° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the tail, the sun, the paw with the bamboo, the mist, the flowers on the right. The head turns first and focus follows about a third of a second later.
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
