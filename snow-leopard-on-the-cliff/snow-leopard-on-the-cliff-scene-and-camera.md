# Snow leopard on the cliff: scene and camera

A yarn snow leopard crosses a narrow ledge high in the Himalayas. It has pale smoky fur with dark broken rosettes, wide paws, pale green eyes and a very long thick tail. It comes round the corner with careful steps, stops and sits, lays its tail round itself like a scarf, looks down into the valley and then straight across the gap, and walks on. Snow blows off the ledge, icicles hang from the lip, clouds lie below, and a ring of sharp white peaks stands behind over a thin river. The sun is stitched yarn. The sky is brush strokes in icy blue, lilac and rose.

![Preview](snow-leopard-on-the-cliff-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Snow leopard | About 2.5 long with its tail. It walks round a tower of rock on a ledge 1.2 wide |
| Rock tower | Split layers of gray violet rock, 4 units in radius, 11 above the ledge and 26 below |
| Snow and ice | Snow on every step, 150 icicles under the edge, tufts of dry grass |
| Valley | 30 units below, with a river and up to 420 firs |
| Mountains | Sixteen sharp peaks |
| Air | 240 snowflakes, 54 gusts of blown snow, 30 clouds and breath |
| Sun | At -19, 17, -66, enlarged 7.8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Smoke | `#d9d6d2` `#cbc8c7` `#e4e1dc` `#d2cdc8` |
| White | `#f4f1ec` `#ece8e2` `#fbf9f5` |
| Ink | `#3a3841` `#45434d` `#302e37` |
| Mid | `#aeaaab` `#a29ea1` |
| Nose | `#a8757a` `#9a686e` |
| Lip | `#2c2a32` `#37343d` |
| Inner | `#cbb9b6` `#bba9a8` |
| Tongue | `#c07a84` |
| Rock | `#7d7f92` `#6f7186` `#8b8da0` `#646679` |
| Slate | `#565869` `#4c4e60` `#5f6174` |
| Warm r | `#9c8f98` `#8e8290` |
| Snow | `#fbfcff` `#eef3fd` `#f4f7ff` `#e6edfa` |
| Blue s | `#cfdcf4` `#c2d1ee` |
| Vale | `#7f9a94` `#8fa89c` `#718c88` |
| River | `#9fd2ee` `#b6e0f4` |
| Pine | `#55786f` `#476a63` `#638679` |
| Sky, horizon to top | `#f3c4d6` `#dcd8f2` `#a9d3f1` `#c4b2ea` `#7fb0e6` |
| Around the sun | `#fff6f4` `#ffd9e2` |
| Accent strokes | `#ffffff` `#e9b4d4` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0e2`, intensity 3.3, from -5, 8, 9, with soft 2048 px shadows |
| Fill light | Directional, `#c8d8ff`, intensity 2, from 7, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#e6eeff` above and `#8d8fb0` below, intensity 2 |
| Fog | `#c6d3ec`, from 20 to 98 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** careful steps round the corner. Back feet land where the front feet were
- **Sit:** at 17 seconds it sits, and by 22 the tail has come round to the front paws
- **Look:** it looks down into the valley at 24 seconds and far away at 31
- **Tail:** six bones follow each other with a delay and move even while it sits
- **Wind:** snow streams off the edge in gusts

## Film

Looks at the peaks first, then follows the leopard from across the gap. When it sits, the camera drifts closer and pushes in on its pale green eyes, then pulls back out as it walks round the far corner. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -9.6, 1.7, 8.6 | Mountains | Ledge | 38° |
| 5.5 s | -7.4, 1.2, 10.2 | Cat | Leopard’s face | 34° |
| 13 s | -1.4, 1, 11.4 | Cat | Leopard’s face | 30° |
| 18.5 s | 3.2, 1.5, 9.8 | Cat | Leopard’s face | 32° |
| 24.5 s | 3.5, 1.3, 8.5 | Sitting | Leopard’s face | 32° |
| 30.6 s | 2.7, 1.4, 8.3 | Sitting | Leopard’s face | 31° |
| 33.4 s | 1.7, 1.45, 6.5 | Eyes | Eyes | 27° |
| 36 s | 1.45, 1.38, 6.05 | Eyes | Eyes | 22° |
| 41.5 s | 4.6, 2.7, 8.2 | Cat | Leopard’s face | 40° |
| 48 s | 8.6, 1.9, 8.9 | Cat | Leopard’s face | 34° |
| 54 s | 3.5, 2.7, 12.8 | Peaks 2 | Ahead | 40° |
| 60 s | -9.6, 1.7, 8.6 | Mountains | Ledge | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun, the mountains, the tail, the valley. The head turns first and focus follows about a third of a second later.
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
