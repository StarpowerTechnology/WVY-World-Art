# Scarlet macaws in flight: scene and camera

Four scarlet macaws in yarn fly over a jungle river. They have red bodies, wings banded in yellow and blue, and long red tails. Each beats its wings at its own pace, and all four lean together into every bend. Dense trees, palms and a few flowering crowns line both banks, and the river below is a blue-green ribbon with pale glints. The camera rides just behind them, swings past and looks back at their faces. The morning sky is brush strokes in pink, apricot and light blue, and the sun is stitched from white yarn with a black outline.

![Preview](scarlet-macaws-in-flight-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Macaws | Four, 1.2 units long with the tail, spread over about five units. 7,062 stitches and 5,013 feather threads each |
| River | Ten units wide between sandy banks, bending every 105 units, with glints in the current |
| Bank trees | 440 round treetops on both sides, most in greens, about one in twenty yellow or pink |
| Palms | 46 along the banks |
| Tall trees | 16 that rise out of the forest |
| Reeds | 520 blades where the sand meets the trees |
| Mist | Thin and pink, low over the water |
| Sun | At -13, 15, -74, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.9 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Leaf green | `#3f7a2c` `#4d8f33` `#5fa53c` `#347026` |
| Light green | `#86b83c` `#9ac74a` `#78aa34` |
| Deep green | `#245c33` `#2d6b3a` `#1f5130` |
| Blue green | `#2f7a58` `#3a8a63` `#276a4d` |
| Moss | `#5f7f2e` `#6f9136` `#4f6f2a` `#7da03e` |
| Bark | `#6b5138` `#7b5e42` `#5b442f` `#83694c` |
| Stems | `#8aa04a` `#7a9040` |
| Ruby | `#d2332f` `#e4503a` `#b8252c` |
| Rose | `#e05a8a` `#f07fa6` `#d1477a` |
| Red feathers | `#d81f1a` `#e22a20` `#c81a18` `#ea3a28` |
| Dark red lines | `#b5141a` `#c21a1c` |
| Yellow band | `#ffc51e` `#ffd23a` `#f7b414` |
| Green edge | `#4fae4a` `#3f9a4a` |
| Blue feathers | `#1f62d8` `#2a72e6` `#1a50c0` |
| Light blue feathers | `#4aa0ee` `#3a8de4` |
| Face skin | `#fffaf0` `#f7efe2` |
| Upper beak | `#f3e6cc` `#eadbbb` |
| Lower beak | `#1c181a` `#262024` |
| Feet | `#57525a` `#645e68` |
| River | `#1f8f94` `#2aa3a2` `#17808a` `#38b5ae` `#2b97a6` |
| Glints | `#8fdcd4` `#a9e6da` `#f3d6cc` `#7fd0cc` |
| Sand | `#d8b27c` `#c9a06c` `#e2c290` |
| Sky, horizon to top | `#ff9f7a` `#ffb98c` `#ffb0b8` `#a9d6f2` `#74b6ea` |
| Around the sun | `#ffe6a8` `#ffb27e` |
| Accent strokes | `#ffc6d2` `#bfe2f7` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe6c4`, intensity 3.7, from -6, 9, -2, with soft 2048 px shadows |
| Fill light | Directional, `#ffe2d6`, intensity 1.5, from 3, 2, 9, no shadow |
| Sky and ground light | Hemisphere, `#cfe6ff` above and `#8fae7a` below, intensity 1.9 |
| Fog | `#f6cfbd`, from 20 to 54 units. The sun and the sky ignore it |
| Mist | `#ffe2d2`, reaching 55 units, thicker near the ground |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Wings:** about 1.7 beats a second, each bird a little different. The wrist and hand follow the shoulder, so a beat runs out along the wing like a wave. Now and then a bird stops and glides
- **Banking:** the lean comes from how sharply the river bends under each bird, up to 43 degrees
- **Heads:** stay level, look around and call with the beak open
- **Land:** the river and forest stream past at 7 units a second and come round again every 15 seconds without a seam
- **Sky:** strokes circle the sun and run sideways further away

## Film

The camera rides just behind the flock, looks ahead to the next bend, then slips forward beside the right-hand birds, gets in front and looks back into their faces. After a close look at the leader it drops back over the left side, climbs for a view down on the river, and falls in behind again. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | The middle of the river at flight height, plus 0.5, 1.25, 7.4 | The flock | The last bird’s face | 40° |
| 7 s | The middle of the river at flight height, plus -0.9, 0.9, 6 | The river ahead | The last bird’s face | 42° |
| 13 s | The middle of the river at flight height, plus 1.3, 0.35, 4.3 | The flock | The right bird’s face | 40° |
| 19 s | The middle of the river at flight height, plus 4.7, 0.7, 0.7 | The flock | The right bird’s face | 42° |
| 25 s | The middle of the river at flight height, plus 2.9, 0.4, -4.9 | The flock | The right bird’s face | 40° |
| 31 s | The middle of the river at flight height, plus 0.9, 0.15, -5.4 | The leader’s face | The leader’s face | 33° |
| 37 s | The middle of the river at flight height, plus -1.3, 0.25, -4.5 | The leader’s face | The leader’s face | 30° |
| 43 s | The middle of the river at flight height, plus -3.3, 1.5, -4.2 | The flock | The left bird’s face | 42° |
| 49 s | The middle of the river at flight height, plus -3.6, 4.6, 1.2 | The flock | The left bird’s face | 44° |
| 55 s | The middle of the river at flight height, plus -0.6, 2.6, 6.8 | The next bend | The flock | 44° |
| 60 s | The middle of the river at flight height, plus 0.5, 1.25, 7.4 | The flock | The last bird’s face | 40° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun, the next bend, the right bird’s face, the way they came, the left bird’s face. The head turns first and focus follows about a third of a second later.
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
