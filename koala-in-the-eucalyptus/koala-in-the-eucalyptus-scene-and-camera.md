# Koala in the eucalyptus: scene and camera

A yarn koala sleeps in the fork of a eucalyptus tree, high above a pale valley, with a joey on her back. She has thick gray fur, big fluffy ears and a large black nose. She wakes slowly, yawns, reaches up for a sprig of leaves, pulls it to her mouth and chews it for a long time while it gets shorter, then nods and dozes off again. The joey keeps watch over her shoulder, turning and tilting its head. Long blue-green sickle leaves hang and turn in the breeze, ribbons of bark peel from the cream trunk, and more gum trees stand below. The sun is stitched yarn. The sky is brush strokes in coral, cream and dusty blue.

![Preview](koala-in-the-eucalyptus-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Mother | About 1.75 tall, seated in the fork of a tree nine units above the ground |
| Joey | Less than half her size, holding on to her back |
| Tree | A smooth cream trunk with pink and gray patches and strips of peeling bark |
| Leaves | Long sickle leaves that hang straight down and turn in the wind |
| Forest | 46 gum trees below and behind |
| Air | Haze and small lights |
| Sun | At -19, 14, -64, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.3 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Gray | `#8f8f97` `#7f8089` `#a0a0a8` `#888892` |
| Cream | `#eee8dc` `#e2dbce` `#f8f3ea` |
| Nose | `#2b292f` `#35323a` `#232127` |
| Pit | `#0b0a0d` `#121014` |
| Ear | `#d9c4bf` `#c9b3af` |
| Paw | `#6d6c74` `#5d5c65` |
| Pale | `#b4b3b8` `#a8a7ad` |
| Claw | `#26232a` `#332f37` |
| Tongue | `#c67680` |
| Lid | `#7a7982` `#6c6b75` |
| Locks | `#9a9aa2` `#b0b0b6` `#7e7e87` |
| Bark | `#e2d6c6` `#d6c8b6` `#ece2d4` `#cbbcaa` |
| Pink | `#d9b09a` `#cda08a` |
| Ash | `#a9a39c` `#98928c` |
| Ribbon | `#a8765a` `#b98668` `#93644b` |
| Leaf | `#6fa396` `#5c9186` `#83b5a6` `#4f8378` `#94c0ae` |
| Young | `#a9cdb0` `#bddab8` `#d8a48e` |
| Twig | `#b0715a` `#9c6350` |
| Far | `#8fb0a6` `#a2bfb2` `#7c9f98` |
| Grass | `#d9c08a` `#c9b07c` `#b8b07e` `#a8a87a` |
| Gum | `#e8dccd` `#d8c8b8` |
| Bud | `#e8c9a0` `#d6b58c` |
| Sky, horizon to top | `#f9c3ab` `#fdeedb` `#f79c86` `#c3cfdb` `#8ca7c3` |
| Around the sun | `#fff6e4` `#ffdcc0` |
| Accent strokes | `#ff9f8a` `#b6c8db` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe9cf`, intensity 3.4, from -4, 7, 7, with soft 2048 px shadows |
| Fill light | Directional, `#cfe0f4`, intensity 1.9, from 7, 3, 3, no shadow |
| Sky and ground light | Hemisphere, `#f3ece6` above and `#8fa39a` below, intensity 2 |
| Fog | `#ecd9cc`, from 9 to 58 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Mother:** sleeps, wakes at 12 seconds, yawns, pulls down a twig at 19 and chews until 42, then nods off
- **Joey:** looks about the whole time with quick turns of the head
- **Breath:** the chest rises and falls slowly, and the joey rises with it
- **Leaves:** hang and twist, each with its own rhythm

## Film

Drifts in through the hanging leaves, comes round to her face as she wakes, follows the reach for the leaf, and settles close on her nose while she chews. It looks up at the joey on watch, then backs out through the leaves as she falls asleep. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3.7, 2.3, 5.4 | Whole picture | Leaf | 36° |
| 7.5 s | -1.6, 1.8, 4.4 | Mother and joey | Mother and joey | 32° |
| 13 s | 1, 1.55, 3.3 | Mother | Mother | 30° |
| 18.5 s | 2.3, 1.5, 3.6 | Mother and joey | Leaf it picks | 36° |
| 24 s | 1.9, 1.25, 2.75 | Mother | Mother | 29° |
| 31 s | 1.35, 1.28, 2.35 | Big nose | Big nose | 24° |
| 37 s | 0.1, 1.9, 2.9 | Joey | Joey | 26° |
| 43.5 s | 0.9, 1.35, 2.7 | Big nose | Big nose | 25° |
| 50.5 s | 3, 1.6, 4.6 | Mother and joey | Mother and joey | 34° |
| 60 s | -3.7, 2.3, 5.4 | Whole picture | Leaf | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the joey, the sun, the hand, the valley. The head turns first and focus follows about a third of a second later.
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
