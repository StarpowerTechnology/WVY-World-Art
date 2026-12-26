# Hippos in the river: scene and camera

A pod of six stitched yarn hippos and a calf in a slow brown African river. At first only eyes, ears and nostrils show. Then the biggest one rises with water running off its purple-gray back and opens an enormous pink mouth with ivory teeth. A calf climbs onto its mother's back, and white cattle egrets ride along. Papyrus and flat-topped acacias stand on the banks. The sun hangs low in a sky of tangerine, mauve and dusty blue brush strokes, mirrored in the yarn water.

![Preview](hippos-in-the-river-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Hippos | Six grown ones. One rises and yawns, one is the mother, four rest and dip under in turn |
| Hippo calf | One, 0.43 as large |
| Cattle egrets | Three: two that ride on backs and one on a mud bank |
| Papyrus | 34 clumps on the far bank and about a dozen near the camera |
| Acacias | Six, 19 to 30 behind the bank |
| River | Brown knitted water with a mirror image |
| Hills | One knitted range 56 away |
| Sun | At 9, 10.5, -62, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 10.6 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| hide1 | `#7f7085` `#6e6177` `#8d7c90` `#766780` `#645870` |
| rosy | `#d9a09b` `#c98d8c` `#e3b0a8` |
| gum | `#ef8f98` `#e47a88` `#f6a3a6` `#dd6c7e` |
| tongue | `#f39aa0` `#f7abae` `#ec8a93` |
| maw | `#5e1a26` `#4a121d` `#701f2d` |
| ivory | `#fff3d2` `#f3e2b8` `#fff9e4` |
| soot | `#17110f` `#221a18` |
| snow | `#ffffff` `#f8f5ee` `#fffaf2` `#f1eee9` |
| honey | `#f6b53c` `#eea52c` |
| mud | `#9a6b4b` `#84593f` `#b07f5c` |
| grass | `#b9a54a` `#a18f3e` `#d0ba62` `#8a8a44` |
| sedge | `#8fa14a` `#778c3e` `#a9b75c` `#667a38` `#c2bf62` |
| leaf | `#7d8348` `#6b733d` `#959a58` `#a7a35c` |
| wood | `#6e4a3c` `#5c3d33` |
| dusk | `#a67f9e` `#9a7698` `#b58aa2` |
| Sky, horizon to top | `#ffbd62` `#ff9e5a` `#ec8a72` `#b9829d` `#8792b9` `#6d86ae` |
| Sky near the sun | `#ffe09a` `#ffc06a` |
| Accent strokes | `#ffcf94` `#a48bb0` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffdcb0`, intensity 2.8, from (-5,7,6), 2048 px soft shadows |
| Fill light | `#b9b4e0`, intensity 1.4, from (7,4,3), no shadow |
| Sky and ground light | `#d8c0cc` above, `#8a6450` below, intensity 1.7 |
| Fog | `#dba088`, from 13 to 62 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Ears:** every few seconds one twirls and flicks drops.
- **The big hippo:** rises from the water at 13 seconds with water pouring off its back, yawns from 20.6 to 28.4 and shuts its mouth with a splash.
- **Calf:** climbs onto its mother from 33.5 and lies down.
- **Diving:** the others sink under for three seconds and come up again.
- **Egrets:** peck, look round, and one flies away from the yawn.
- **At the end:** the big one sinks again at 55 seconds.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop, filmed from just above the river all the way. It drifts past half-hidden eyes until 13 seconds, when the big hippo rises. The yawn is seen from the side and is wide open from 23 to 28, and the mouth closes with a splash. From 33 the calf scrambles up its mother's back and lies down. At 55 the big one sinks again.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 2.1, 0.05, 1.2 | The pool | Nearest hippo | 42° |
| 6 s | 1.16, 0.07, -0.84 | Nearest hippo | Its eye | 27° |
| 11.5 s | 1.35, 0.06, -0.51 | Yawning hippo | Eye of the yawning hippo | 30° |
| 16.5 s | 1.69, 0.09, 0.2 | Yawning hippo | Yawning hippo | 38° |
| 20.5 s | 1.75, 0.08, -0.24 | Yawning hippo | Yawning hippo | 38° |
| 25 s | 1.36, 0.12, -0.6 | The open mouth | Eye of the yawning hippo | 40° |
| 29.5 s | 0.61, 0.08, -0.31 | Yawning hippo | Eye of the yawning hippo | 36° |
| 34 s | -3.61, 0.04, -0.21 | Calf | Calf | 36° |
| 39 s | -4.32, 0.08, -0.89 | Calf | Face of the calf | 30° |
| 45 s | -4.1, 0.08, -1.1 | Calf | Face of the calf | 21° |
| 50.5 s | -3.2, 0.06, -0.5 | Mother hippo | Egret | 28° |
| 56 s | -0.01, 0.08, 0.5 | The pool | Yawning hippo | 40° |
| 61 s | 1.59, 0.07, 1.22 | The pool | The sun | 42° |
| 66 s | Back to the start | The pool | Nearest hippo | 42° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun (2.8 s), hippo far off (8.4 s), second egret (18.4 s), second egret (31.5 s), egret (42 s), mother hippo (47.6 s), papyrus (53.3 s), the sun (58.6 s). The head turns first and focus follows about a third of a second later.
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
