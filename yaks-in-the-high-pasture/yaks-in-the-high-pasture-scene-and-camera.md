# Yaks in the high pasture: scene and camera

A small herd of yarn yaks crosses a windy plateau. Their black and brown hair hangs almost to the ground and swings on its own as they walk. They have wide curved horns, high shoulders and bushy tails. A calf trots from one adult to the next while they stop to graze and breathe out steam. Yellow grass bends flat as each gust runs over it, chaff blows past, and snowy mountains stand all round. The sun is stitched yarn. The sky is brush strokes in cobalt, cream and pale orange.

![Preview](yaks-in-the-high-pasture-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Bull | The largest, black with a white blaze and wide curved horns. About 2.6 long |
| Brown cow | 4.1 units behind him on the path |
| Black cow | 8.4 units behind him, with a pale face |
| Calf | Half the size, red brown, with short straight horns. It moves between the adults |
| Path | A ring 12.8 by 6 units. One lap takes a minute, with two stops |
| Grass | 33,000 blades near the path, tall seed heads, and 15,000 leaf tufts further out |
| Land | Stones, a thread of stream and thirty snowy mountains |
| Sun | At 24, 17, -62, enlarged 7.8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.4 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Jet | `#26232a` `#302c33` `#1d1b21` `#39343b` |
| Umb | `#5a3f2e` `#6a4b37` `#4b3425` `#775640` |
| Calf | `#8a6244` `#9a7252` `#7a553a` |
| Gray m | `#b3a9a0` `#a2988f` `#c4bab0` |
| White | `#f1ebe0` `#e4dccf` |
| Nose | `#1a1719` `#242023` |
| Horn | `#cfc6b8` `#bdb3a4` `#ddd5c8` |
| Horn t | `#3a3536` `#4a4444` |
| Hoof | `#1f1b1b` `#2a2525` |
| Tongue | `#b56f78` |
| Inner | `#7a655c` `#6b574f` |
| Gold | `#e8c65a` `#d9b244` `#f2d878` `#c99f38` `#e0ba4e` |
| Straw | `#f4e2a0` `#ead28a` |
| Earth | `#b8975a` `#a5854c` `#c9a868` `#94773f` |
| Green | `#a8a850` `#959a44` |
| Stone | `#9a9490` `#88827e` `#aca6a0` |
| Lich | `#c8883c` `#b87a34` |
| Rock | `#7f86a0` `#70778f` `#8f95ad` |
| Snow | `#ffffff` `#f2f6ff` `#e8effc` |
| Ice | `#9fd0f0` `#b8e0f6` |
| Sky, horizon to top | `#ffcf9f` `#fdf0da` `#5f93e6` `#f8ead2` `#1f4fb4` |
| Around the sun | `#fff7e6` `#ffc894` |
| Accent strokes | `#ffd0a0` `#7fb0f2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffeed2`, intensity 3.6, from 7, 9, 7, with soft 2048 px shadows |
| Fill light | Directional, `#c4d6ff`, intensity 2, from -7, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#dfe8ff` above and `#b08f4a` below, intensity 2 |
| Fog | `#dfe3ee`, from 28 to 150 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Gusts:** a wave of wind runs over the plateau. Grass under it bends almost flat and stands up again
- **Hair:** seven hanging bones on each yak swing like pendulums, pushed by the steps and by the wind
- **Herd:** walks with planted feet, stops at 15.5 and 43 seconds, looks up or grazes
- **Calf:** drops back to one adult, then trots up to the next
- **Air:** steam from the noses, dust along the ground and bits of straw

## Film

Moves low with the wind through the grass, arrives at the largest yak and holds on its face, then meets the calf as it trots past, and rises to watch the herd walk on. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -13.2, 0.8, 3.9 | The way to the herd | Grass | 44° |
| 7 s | -10.2, 0.7, 4.3 | The way to the herd | The herd | 42° |
| 14 s | -5.2, 0.95, 4.9 | Bull | Bull | 38° |
| 19 s | -3.95, 1.1, 4.35 | Bull’s face | Bull’s face | 32° |
| 25.5 s | -5.6, 1.15, 4.7 | Bull’s face | Bull’s face | 34° |
| 30.5 s | -3, 0.85, 6.9 | Calf | Calf | 34° |
| 37 s | -3.1, 0.8, 6 | Calf’s face | Calf’s face | 34° |
| 43.5 s | -7.6, 1.2, 6 | Calf and black cow | Black cow | 40° |
| 50 s | -5.5, 2.3, 7.4 | The herd | Bull | 46° |
| 60 s | -13.2, 0.8, 3.9 | The way to the herd | Grass | 44° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun, the mountains, the calf, the brown cow, the bull, the grass. The head turns first and focus follows about a third of a second later.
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
