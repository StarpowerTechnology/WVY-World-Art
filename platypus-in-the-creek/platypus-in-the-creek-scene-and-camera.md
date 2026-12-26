# Platypus in the creek: scene and camera

A stitched yarn platypus dives in an Australian creek at night. It has thick brown fur, a soft gray bill, webbed front feet with pale claws and a flat tail. It paddles down with its eyes shut and sweeps its bill from side to side over the pebbles. It finds a small blue and orange crayfish, floats back up and chews it at the surface. Silver bubbles stream from its fur. Tree ferns lean over the bank, pale gum trees stand behind them, and fireflies glow. The moon hangs in a sky of navy, moss green and lavender brush strokes.

![Preview](platypus-in-the-creek-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Platypus | One, scaled 1.18, about 1.8 long |
| Crayfish | One, 0.25 long, caught at 32.6 seconds |
| Creek | Clear knitted water, about seven units wide and 1.25 deep |
| Creek stones | More than 400 on the bed and along the banks |
| Water weed | 46 tufts |
| Sunken log | One, on the far side |
| Tree ferns | 13 leaning over the banks, and 70 small ferns below them |
| Gum trees | Up to 22 pale trunks behind |
| Fireflies | 26 small lights |
| Far woods | A dark blue ridge 44 away |
| Moon | At -13, 17, -58, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 9.3 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| brown | `#6b4a35` `#7c573e` `#5a3d2b` `#8c6549` `#4d3324` |
| belly | `#c7a67c` `#b8966c` `#d8ba90` |
| grayB | `#8f95a6` `#a0a6b6` `#7d8394` `#aeb3c0` |
| grayD | `#5f6476` `#6c7183` |
| web | `#4d4650` `#5b535e` `#413b45` |
| claw | `#b7a78e` `#a3937c` |
| milk | `#f3e6cc` |
| shellC | `#4f86a0` `#5f98ae` `#3f7590` |
| rust | `#d87a48` `#e08c58` `#c96a3c` |
| sandC | `#8b8f94` `#9ea09e` `#7a7f8a` `#b1ad9f` `#6c727f` |
| damp | `#4a4a44` `#5a5748` |
| turf | `#4f7a4c` `#5d8a55` `#416a44` `#6e9a5e` |
| weedC | `#3f7a5c` `#55936c` `#2f6650` |
| frondC | `#4f8f5a` `#61a267` `#3f7a4d` `#78b878` |
| pale | `#b9b6c9` `#a5a3ba` `#cbc8d8` |
| Sky, horizon to top | `#a99ad8` `#8f86c6` `#6a7a86` `#4f6a5c` `#33446e` `#1e2752` |
| Sky near the moon | `#d9d2ff` `#b3aaf0` |
| Accent strokes | `#8fa07a` `#b9a6e6` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#e4e8ff`, intensity 3.1, from (-4,8,4), 2048 px soft shadows |
| Fill light | `#b9a4ee`, intensity 1.5, from (6,4,-4), no shadow |
| Sky and ground light | `#96a4dc` above, `#3f5a4c` below, intensity 2.1 |
| Fog | `#5b6794`, from 11 to 46 units. The moon ignores it |
| Under water | Everything sinks into `#1d5064` with distance, 0.12 per unit |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Floating:** it rocks at the surface, then arches its back and dives at 8.4 seconds.
- **Searching:** from 15 to 32 it sweeps its bill over the stones with its eyes shut.
- **Catch:** at 32.6 it takes the crayfish, which has raised its claws.
- **Eating:** from 40 to 55 it floats and chews. The crayfish gets smaller.
- **Bubbles:** silver ones stream from its fur as long as it is under water.
- **Fireflies:** glow and fade, each in its own rhythm.
- **Sky:** strokes circle the moon and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The lens floats exactly in the water line, so the upper part of the picture is air and the lower part is under water. The platypus floats at the start, dives at 9 seconds, searches the bed from 16, catches the crayfish at 33, comes up at 39 and chews until 55.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.4, 0, 1.75 | Platypus | Its eye | 46° |
| 6 s | 0.24, 0, 1.26 | Platypus, near | Its eye | 44° |
| 10 s | 0.08, 0, 1.76 | Platypus | Platypus | 54° |
| 16 s | 0.79, 0, 1.95 | Platypus | Its bill | 56° |
| 22 s | 1.64, 0, 1.5 | Platypus, near | Its bill | 60° |
| 28 s | 2.3, 0, 1.35 | Platypus, near | Its bill | 60° |
| 33 s | 2.65, 0, 1.49 | Platypus, near | Its bill | 60° |
| 37 s | 2.7, 0, 1.5 | Platypus | Platypus | 56° |
| 41.5 s | 0.97, 0, 0.65 | Platypus, near | Its bill | 46° |
| 47 s | -0.1, 0, -0.05 | Platypus, near | Its eye | 38° |
| 53 s | -0.62, 0, 0.1 | Platypus, near | Its eye | 40° |
| 59 s | -0.47, 0, 1.15 | Platypus | Platypus | 50° |
| 66 s | Back to the start | Platypus | Its eye | 46° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the moon (3 s), tree ferns (13.6 s), crayfish (25.2 s), a second tree fern (44 s), the moon (56 s). The head turns first and focus follows about a third of a second later.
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
