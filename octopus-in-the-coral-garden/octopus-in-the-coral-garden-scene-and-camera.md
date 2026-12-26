# Octopus in the coral garden: scene and camera

A red yarn octopus with a soft bag of a body, gold eyes with a dark slot for a pupil, and eight arms lined with two rows of cream suckers. Each arm lifts, stretches and curls a moment after the one before it, so a ripple runs round the body as it crawls. Its color sweeps from red to spotted orange to purple and back to red. It squeezes into a hole in a clay-colored rock and tucks its arms in one at a time until only its eyes are left at the opening. Then it comes out, stretches one arm to the lens, and shoots home with its arms streaming behind. Around it are fan corals and anemones that sway, brain corals, tube sponges and knitted boulders on pink sand, in turquoise and cobalt water.

![Preview](octopus-in-the-coral-garden-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Octopus | One, with a soft bag of a body 0.9 units long and eight arms of about two units each, golden eyes with bar-shaped pupils |
| Suckers | 26 pairs on each arm, 416 in all, cream rings with pink centres |
| Clay rock | An orange brown rock with a round hole half a unit wide, just big enough |
| Corals | Three brain corals, three groups of tube sponges, eleven sea fans and five anemones |
| Rocks | Nine boulders in mauve, slate and rose |
| Seabed | Pale pink knitted sand with mauve patches and 420 pebbles |
| Water | Twenty light beams, 200 bubbles and 700 specks of lint |
| Sun | At -22, 30, -62, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 3.5 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Suckers | `#f6e6cc` `#efdcbd` `#f9eedb` |
| Sucker centres | `#d99a86` `#cc8a78` |
| White | `#ffffff` |
| Black | `#0a0808` |
| Eyes | `#f2b632` `#e8a51e` `#ffc94a` |
| Undyed skin | `#ffffff` `#f2f2f2` `#e6e6e6` |
| Clay rock | `#b5714c` `#a8643f` `#c4825a` `#9a5a3a` |
| Mauve rock | `#8c6a8f` `#7d5d84` `#9b7a9c` |
| Slate rock | `#5f7f8c` `#547280` `#6d8d98` |
| Sand | `#f0cdb8` `#e6bea8` `#f6dccb` `#dcb09a` |
| Rosy rock | `#c96f86` `#b85f78` `#d98499` |
| Pink sea fan | `#ff5f8f` `#f0487e` `#ff7fa6` |
| Purple coral | `#a04bd0` `#8d3cc0` `#b365e0` |
| Yellow coral | `#ffc93c` `#f7b52a` `#ffd966` |
| Red coral | `#ff6a4a` `#f0553a` `#ff8464` |
| Teal sponge | `#38c7b4` `#2bb3a2` `#5ad8c6` |
| Green brain coral | `#a9d14e` `#98c23f` |
| Green valleys | `#4f8f4a` `#437f41` |
| Pale tips | `#fff0dc` `#ffe4c8` |
| Wine red | `#6d2350` `#7d2c5e` |
| Dark | `#24130f` `#1b0e0c` |

The colours of the water are set as one formula from the bottom to the top of the view. It is deep teal at the bottom, then a clear blue green, and pale turquoise overhead where the sun shines through. Lighter and darker teal strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#e8fff8`, intensity 3.2, from -4, 12, 1.5, with soft 2048 px shadows |
| Fill light | Directional, `#9fdcf0`, intensity 1.5, from 4, 3, 9, no shadow |
| Sky and ground light | Hemisphere, `#a8f0f0` above and `#4a6f9c` below, intensity 1.8 |
| Fog | Fades into the painted colours behind it, from 5 to 34 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Octopus:** walks from the left to the rock in the first 27 seconds, each arm lifting and setting down in turn
- **Colour:** runs over the body from the head to the arm tips: spotted orange at 11 seconds, purple at 21, red again at 50
- **Hiding:** at 30 seconds it pours itself into the hole, arm after arm, and flattens its body
- **Touch:** at 48 seconds it comes out and one arm reaches for the lens
- **Escape:** at 53 seconds it shoots backward over the garden with its arms trailing, and settles where it started
- **Fans and anemones:** bend in the same slow current
- **Water:** strokes circle the sun and run sideways further away

## Film

It starts with the whole garden, comes down beside the octopus and stays close as it crawls, then moves in on the hole to find the eyes. It backs off as the octopus comes out, racks focus onto the arm that reaches for the lens, and pulls away as it jets home. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -2.2, 1.5, 6.2 | The octopus | The octopus's eye | 40° |
| 7 s | -2.6, 0.95, 3.1 | The octopus | The octopus's eye | 38° |
| 14 s | -0.9, 0.72, 2.45 | The front of its body | The octopus's eye | 36° |
| 20 s | 1.4, 1.05, 2.7 | The octopus's eye | The octopus's eye | 34° |
| 27 s | 2.8, 1.15, 3.3 | The octopus | The octopus's eye | 40° |
| 34 s | 2.1, 1, 2.3 | The hole in the rock | The octopus's eye | 34° |
| 40 s | 2.45, 1, 1.45 | The hole in the rock | The octopus's eye | 30° |
| 45 s | 2.5, 0.95, 2.3 | The hole in the rock | The octopus's eye | 36° |
| 49.5 s | 2, 1.05, 3.1 | The reaching arm | The arm that touches the lens | 42° |
| 54 s | 1.7, 1.15, 3.4 | The reaching arm | The arm that touches the lens | 42° |
| 60 s | -2.2, 1.5, 6.2 | The octopus | The octopus's eye | 40° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun, the sea fans, the hole in the rock, the coral garden. The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, and small eye movements that jump and then rest.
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
