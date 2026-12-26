# Arctic fox in the snow: scene and camera

A white Arctic fox with thick yarn fur, small round pink-lined ears, amber eyes and a tail as big as its body hunts on a rolling snowfield at twilight. The snow is soft blue and violet in the shadows, with dry willow twigs poking through and violet hills far away. The sun sits low over the hills in a sky of violet, turquoise and rose brush strokes. A few flakes drift by.

![Preview](arctic-fox-in-the-snow-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Arctic fox | One, about 1.7 long from nose to tail. It trots in from the left, stops at x 0 and lands at x 2.35 |
| Dug snow | A ring half a metre wide where it dives |
| Willow twigs | Nine clumps of 16 to 30 strands, round the path |
| Hills | A knitted ridge of violet snow 70 away |
| Falling snow | 900 flakes in a box that moves with the camera |
| Paw prints | Up to 90, left behind the fox as it goes |
| Sun | At -22, 13, -68, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 2.2 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| drift | `#ffffff` `#eef0ff` `#dfe3fb` `#f6ecf6` `#e6e2f7` |
| milk | `#fffdf9` `#f8f3f0` `#efeaf0` `#fbf6ee` |
| ash | `#d9d3de` `#cdc6d4` `#e2dce4` |
| ear | `#e8c4bd` `#d9aea8` |
| soot | `#1d1a20` `#2a262c` |
| snowy | `#ffffff` `#f4f7ff` |
| shade | `#b7bdf0` `#c6c4f0` |
| twig | `#8a6f6a` `#a4867a` `#6f5a60` |
| straw | `#d9b98e` `#c9a47c` `#e6cda6` |
| Sky, horizon to top | `#ff9fb6` `#f7a8c9` `#b9a2e6` `#6fc3d6` `#5f86d8` `#4b3f9c` |
| Sky near the sun | `#ffe0c8` `#ffb3bd` |
| Accent strokes | `#ffc3dc` `#58d0cf` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffdccb`, intensity 3.1, from (-8,4.6,-1.5), 2048 px soft shadows |
| Fill light | `#d4d8ff`, intensity 1.1, from (4,4,9), no shadow |
| Sky and ground light | `#c3ccff` above, `#a8a2da` below, intensity 1.5 |
| Fog | `#b9a3d2`, from 14 to 80 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Trot:** four legs in diagonal pairs, with a small bounce, a swinging tail and prints left in the snow.
- **Listening:** from 10 to 18 seconds the ears turn one after the other and the head tilts to one side, then the other.
- **The leap:** it crouches, wiggles its hips, and at 28 seconds jumps two units high with its back arched, then drops nose first.
- **In the snow:** only the hind legs and tail show, and they kick for seven seconds.
- **Coming up:** it pops out at 37 seconds with seven lumps of snow on its face, shakes from head to hips and looks into the camera.
- **Thrown snow:** 470 pieces fly up at the dive and the pop, and 90 smaller ones at the shake.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 60 second loop, level with the snow. The camera tilts down from the sun to find the fox trotting in. It listens with its head tilted one way and then the other (10 to 18 s), creeps, wiggles and leaps at 28 s while the lens tilts up with it. It dives nose first at 30 s, kicks its back legs and waves its tail until 37 s, pops up with snow on its nose and brow, shakes, looks at the camera and trots on, leaving paw prints.

The film is 60 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.6, 0.42, 4.1 | Sky | The sun | 34° |
| 6.5 s | -0.9, 0.33, 3.71 | Fox | Fox | 32° |
| 11.5 s | 1.5, 0.35, 2.49 | Face | Face | 22° |
| 18.5 s | 1.76, 0.43, 2.09 | Face | Face | 20° |
| 24 s | 2.21, 0.29, 4.11 | Fox | Face | 28° |
| 27.6 s | 2.39, 0.24, 4.01 | Fox | Fox | 32° |
| 30 s | 2.71, 0.24, 3.79 | Fox | Fox | 32° |
| 31.6 s | 2.75, 0.26, 2.71 | Hole in the snow | Hole in the snow | 26° |
| 36.6 s | 2.95, 0.28, 2.7 | Hole in the snow | Hole in the snow | 27° |
| 39 s | 3.58, 0.42, 2.21 | Face | Face | 23° |
| 43.5 s | 3.84, 0.5, 1.76 | Face | Face | 19° |
| 50.5 s | 3.9, 0.48, 1.85 | Face | Face | 20° |
| 56 s | 2.19, 0.41, 4.2 | Fox | Fox | 34° |
| 60 s | Back to the start | Sky | The sun | 34° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 4 quick glances, at willow twigs (8.6 s), open snow (20.2 s), open snow (33.4 s), tail (47 s). The head turns first and focus follows about a third of a second later.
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
