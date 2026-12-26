# Emperor penguins and chicks: scene and camera

Thirteen emperor penguins stand on knitted Antarctic sea ice. They have slate and black backs, white fronts and golden neck patches that fade into a pale yellow chest. Five carry a silver-gray chick with a black cap and white mask on their feet. The whole huddle shuffles round its center and turns together, with feet lifting and bodies rocking. Broken blocks of blue ice lie around them, a wall of blue ice cliffs stands behind, and light yarn snow blows past at two heights. The sun hangs over the cliffs in a sky of pale pink, mint and icy blue brush strokes.

![Preview](emperor-penguins-and-chicks-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Adults | Thirteen, about 1.1 tall. Nine stand in a ring 1.1 to 1.25 from the middle and four stand inside it |
| Chicks | Five, silver gray, each standing on its father's feet |
| Ice blocks | Up to 26, 5 to 18 from the middle, blue with snowy tops |
| Ice cliffs | A wall 8.5 high and 30 away behind the scene, and two shorter ones further off |
| Falling snow | 3,200 flakes in two boxes that move with the camera, one of them low over the ice |
| Sun | At -14, 18, -72, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.4 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| coal | `#15181f` `#1b1f29` `#11131a` `#20242f` |
| slate | `#4a5568` `#556176` `#414b5d` `#5f6b80` |
| snowy | `#fdfbf6` `#f6f3ee` `#ffffff` `#f3efe6` |
| gold | `#ffb41f` `#ffa30f` `#ffc23a` |
| butter | `#ffe08a` `#ffe9a8` `#ffd772` |
| rosy | `#e8637a` `#f07c62` |
| black | `#050507` |
| white | `#ffffff` |
| down | `#b9bfc9` `#c8cdd5` `#a9b0bc` `#d3d7dd` |
| drift | `#ffffff` `#f3f8ff` `#e4eefb` `#f7f2f7` `#d9e8f7` |
| ice | `#7cc4ea` `#98d6f2` `#5fb0e2` `#b5e4f6` `#4e9dd6` |
| glass | `#2f7fc4` `#3b8ed0` `#2a70b4` |
| Sky, horizon to top | `#ffc4d2` `#ffdcd9` `#c3f1de` `#a4dbf0` `#6fb0e4` |
| Sky near the sun | `#fff3e2` `#ffd6dc` |
| Accent strokes | `#ffe9f0` `#8fd3cf` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffeadb`, intensity 2.7, from (-9,8,1), 2048 px soft shadows |
| Fill light | `#dbe9ff`, intensity 1.35, from (5,4,9), no shadow |
| Sky and ground light | `#d5ecff` above, `#e3dcea` below, intensity 1.75 |
| Fog | `#d9e6ee`, from 12 to 75 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Huddle:** all thirteen shuffle round together, and each bird also rocks from foot to foot.
- **Fathers:** heads turn and dip, flippers shake, and the belly fold lifts and falls over the chick.
- **Chicks:** peek out, look up, call and beat their flippers. The one in front comes out at 38 seconds and its father bends down to it.
- **Snow:** falls slowly and streams low over the ice.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera starts low on the ice with a 36 degree lens, circles the whole huddle at 3.5 to 5.6 metres and stops on the smallest chick at 45 seconds. The chick peeks out and looks up, its parent bows down to it at 50 seconds and folds the brood flap over it at 55, and then the chick sneaks out again. Handheld sway, quick glances and focus pulls run through it.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -2.28, 0.3, 5.11 | Huddle | Father in front | 36° |
| 7 s | -3.29, 0.55, 3.35 | Huddle | Father in front | 34° |
| 15 s | -3.05, 0.95, -2.07 | Huddle | A tall bird across the ring | 34° |
| 24 s | 1.94, 0.69, -2.93 | Huddle | Second chick | 33° |
| 32 s | 2.9, 0.55, 1.99 | Huddle | Third chick | 32° |
| 39 s | -0.47, 0.62, 2.87 | Father and chick | Belly fold | 30° |
| 45 s | -0.34, 0.5, 2.32 | Chick | Chick | 21° |
| 50 s | -0.39, 0.6, 2.73 | Father and chick | Chick | 31° |
| 56 s | -0.1, 0.42, 2.24 | Chick | Chick | 17° |
| 60.5 s | -0.64, 0.44, 2.52 | Chick | Chick | 25° |
| 66 s | Back to the start | Huddle | Father in front | 36° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun (3 s), father in front (10 s), a tall bird across the ring (17.5 s), ice cliffs (21 s), second chick (26 s), third chick (33 s), father in front (51.6 s), ice cliffs (62.5 s). The head turns first and focus follows about a third of a second later.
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
