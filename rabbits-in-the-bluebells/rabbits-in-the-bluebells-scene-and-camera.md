# Rabbits in the bluebells: scene and camera

A family of four yarn rabbits is out in a beech wood carpeted with bluebells. They have ticked brown coats, cream bellies, powder-puff tails and long ears that glow where the sun comes through them. One sits up and washes its face with both paws, and pulls an ear down to clean it. Two chase each other round a worn ring in four bursts, bounding with a proper rabbit gallop, and sit up between them. The baby stands on its hind legs, sniffs the tallest bluebell and sneezes. Slim gray trunks stand behind, new leaves hang above, and pollen floats in the light. The sun is stitched yarn. The sky is brush strokes in lilac, butter yellow and light green.

![Preview](rabbits-in-the-bluebells-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Washing rabbit | Sits on the left and cleans its face and ears with both paws |
| Two racing rabbits | Run round a worn ring 1.55 in radius, in four bursts |
| Baby rabbit | Sits by the tallest bluebell. It is a little over half the size of the washing one |
| Bluebells | 760 full plants close by, 1,900 simpler ones around them and a blue haze of 9,000 stitches farther back |
| Beeches | 44 slim gray trunks with fresh green leaves |
| Air | 90 bits of pollen and 16 beams of light |
| Sun | At -9, 17, -64, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 9.5 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Brown | `#8f7356` `#7f644a` `#a08464` `#877058` |
| Tick | `#4c392b` `#5b4534` |
| Rust | `#b87f4e` `#c28a58` |
| Cream | `#f2e8d6` `#e8dcc6` `#faf3e6` |
| Sand | `#d9c3a0` `#cdb591` |
| Nose | `#c98a7e` `#b87a70` |
| Inner | `#f0b7a2` `#e8a792` `#f7c6b0` |
| Dark | `#2a1d18` `#33241d` |
| Bel | `#5f62d8` `#7174e6` `#5254c4` `#8a86ee` |
| Bel p | `#a99cf4` `#9488ea` |
| Stem | `#6f9a4a` `#82ac58` `#5f8840` |
| Strap | `#5c8f44` `#70a552` `#4d7c3a` `#86b862` |
| Duff | `#b08a62` `#c09a70` `#a07a54` |
| Moss | `#8fae4c` `#a2c05c` `#7e9c42` |
| Carpet | `#6f6ed8` `#8280e4` `#5f5fc6` `#7a9a58` `#6a8c4c` |
| Beech | `#8f8c92` `#9d9aa0` `#827f88` `#a9a6aa` |
| Streak | `#6c6a74` `#77747c` |
| Lichen | `#9fae8a` `#aab896` |
| Leaf | `#b4e05a` `#c6ec74` `#a2d248` `#d4f28c` |
| Rose | `#fff0a8` `#fbe688` |
| Sky, horizon to top | `#d3eaa8` `#f8eeb0` `#ead6f4` `#cdb4ea` `#bfe0aa` |
| Around the sun | `#fffbe0` `#fdeea0` |
| Accent strokes | `#fdf0a8` `#c9a8ec` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0c4`, intensity 3.9, from -3, 7, -8, with soft 2048 px shadows |
| Fill light | Directional, `#e8dcff`, intensity 2.1, from 4, 5, 8, no shadow |
| Sky and ground light | Hemisphere, `#efe8ff` above and `#8f9a58` below, intensity 2.1 |
| Fog | `#dfd6ee`, from 9 to 50 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Race:** bursts at 1, 17, 33 and 47 seconds, two laps each, then both sit and pant
- **Washing:** short strokes over nose and cheeks, then one ear is pulled down and cleaned
- **Baby:** stands up at 31 seconds, sniffs the bell and sneezes at 42.8
- **Light:** ears and leaves glow when the sun is behind them

## Film

Glides low through the flowers: past blurred bells to the one that is washing, into the ring as the chase goes by, then round the baby as it stands up to sniff, and back out over the bells. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3.9, 0.42, 3.9 | Wood | Bluebells in front | 38° |
| 7 s | -3.05, 0.5, 3 | Washing rabbit | Washing rabbit | 32° |
| 14 s | -0.55, 0.62, 2.95 | Washing rabbit | Washing rabbit | 30° |
| 19 s | 0.2, 0.38, 2.5 | Racing rabbits | Racing rabbits | 38° |
| 26 s | 0.9, 0.5, 1.35 | Racing rabbits | Rabbit in front | 42° |
| 32 s | 1.5, 0.42, 2.75 | Baby rabbit | Baby rabbit | 31° |
| 38.5 s | 2.55, 0.55, 2.25 | Baby’s nose | Baby’s nose | 27° |
| 45 s | 3.3, 0.5, 1 | Baby rabbit | Baby rabbit | 34° |
| 51 s | 2.3, 0.85, 3.7 | Ring | Baby rabbit | 42° |
| 60 s | -3.9, 0.42, 3.9 | Wood | Bluebells in front | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the washing rabbit, the racing rabbits, the sun, the wood, the rabbit in front. The head turns first and focus follows about a third of a second later.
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
