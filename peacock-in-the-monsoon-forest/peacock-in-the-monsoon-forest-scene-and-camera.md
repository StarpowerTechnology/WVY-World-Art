# Peacock in the monsoon forest: scene and camera

A yarn Indian peacock opens his tail in a green forest clearing after rain. He has a bright blue neck, a small fan crest and a train of 164 green and gold feathers, each with its own copper, turquoise and dark blue eye spot. The train lifts, opens into a full half circle and shivers in waves as he turns from side to side, then folds away again. Two brown peahens stroll round him and stop to peck. Wide puddles reflect the fan and ring with drips. Buttressed trees, bamboo, creepers and big wet leaves with beads of water stand round the clearing. The sun is stitched yarn. The sky is brush strokes in violet, peach and jade.

![Preview](peacock-in-the-monsoon-forest-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Peacock | In the middle of the clearing. His open train is about 5 units wide |
| Train | 164 feathers in four rows, each with a shaft, loose barbs and an eye |
| Two hens | They walk a ring 8.5 by 4.9 units round him and stop four times |
| Puddles | Four, with ripples and a true mirror picture |
| Trees | 26 with wide roots and moss, and clumps of bamboo |
| Plants | Bushes with big leaves and beads of rain, 54 ferns, creepers with flowers, grass |
| Air | Falling drops, steam and small lights |
| Sun | At -15, 21, -62, enlarged 7.8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Blue | `#1f55d8` `#2a68ec` `#1744b8` `#3d84f4` |
| Teal | `#1a9a9c` `#22b0a4` `#16827e` |
| Gold g | `#8fa52e` `#a4b83a` `#6f8f2a` `#c2b444` |
| Green | `#2f8f4e` `#3ba45c` `#247a42` |
| Ink | `#171a2a` `#20243a` |
| White | `#f6f3ea` `#ebe6da` |
| Rust | `#b0683a` `#a05a30` `#c47c4a` |
| Buff | `#cdb591` `#bda27c` `#d8c4a2` |
| Bar | `#4a3a2e` `#3c2f26` |
| Horn | `#8d8478` `#7c7468` |
| Leg | `#8a7664` `#78665a` |
| Hen | `#8a6a4e` `#7a5c44` `#9a7a5c` `#6c523e` |
| Hen n | `#4f7a5a` `#5f8a62` `#86966a` |
| Cream | `#eadfca` `#dccfb6` |
| Mud | `#6f5a48` `#7d6652` `#5f4d3e` |
| Moss | `#5c9a46` `#6eac52` `#4b863c` `#86bd60` |
| Trunk | `#7a6a58` `#6b5c4c` `#8b7a66` |
| Wet b | `#4a4038` `#554a40` |
| Leaf | `#2f8a4a` `#3c9c56` `#26763e` `#54b066` |
| Lime | `#86c84e` `#9ad65e` `#70b444` |
| Bamb | `#86a84a` `#9aba58` `#74963e` `#b2c86c` |
| Fern | `#4f9c48` `#64b056` `#3f8a3e` |
| Liane | `#5f6e42` `#6d5c44` |
| Flower | `#ff8a5a` `#ff7050` `#ffa070` |
| Stone | `#8b8f90` `#7b8082` `#9ca0a0` |
| Sky, horizon to top | `#ffd3b4` `#f8b497` `#b9a0e4` `#7cc7a6` `#8672cc` |
| Around the sun | `#fff0dc` `#ffc9ac` |
| Accent strokes | `#8fdcb8` `#c3a4f2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0d6`, intensity 3.5, from 5, 9, 8, with soft 2048 px shadows |
| Fill light | Directional, `#c4d4ff`, intensity 2, from -6, 5, 5, no shadow |
| Sky and ground light | Hemisphere, `#e4f2ea` above and `#4f7a4c` below, intensity 2 |
| Fog | `#bcd3c0`, from 12 to 52 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Train:** rises from 4 to 8 seconds, opens until 11, closes from 45
- **Shiver:** three times every feather trembles, and the trembling runs across the fan as a wave
- **Turn:** he turns slowly while the train is open
- **Hens:** walk with heads that stay still and then jump forward, and stop to pick at the ground
- **Rain drops:** fall from the leaves and send rings through the puddles

## Film

Begins on one feather eye, rides up with it and pulls back as the fan opens. It moves in on his face, drops to the puddles as the peahens walk past, circles the shivering fan and comes back to the same feather as the train folds. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3, 1.5, 0.8 | One feather eye | One feather eye | 27° |
| 4 s | -2.85, 1.5, 1 | One feather eye | One feather eye | 30° |
| 7.4 s | -1.5, 1.5, 4.6 | Open train | Open train | 42° |
| 12 s | -0.15, 1.35, 6.7 | Open train | Peacock | 42° |
| 18 s | 1.15, 1.05, 4.7 | All | Peacock | 42° |
| 24 s | 0.4, 1.5, 2.75 | Peacock | Peacock | 32° |
| 30 s | -1.5, 1, 6.2 | All | First hen | 42° |
| 37 s | 0.1, 1.25, 8 | Low | Peacock | 42° |
| 43.5 s | 0.95, 1.9, 3.3 | Open train | Open train | 40° |
| 49 s | 1.6, 1.3, 5.6 | All | Peacock | 42° |
| 56 s | -2.5, 1.5, 1.7 | One feather eye | One feather eye | 34° |
| 60 s | -3, 1.5, 0.8 | One feather eye | One feather eye | 27° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun, the first hen, the open train, the puddle, the second hen, the peacock. The head turns first and focus follows about a third of a second later.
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
