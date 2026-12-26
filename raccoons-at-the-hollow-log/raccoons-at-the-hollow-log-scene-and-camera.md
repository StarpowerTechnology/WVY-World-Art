# Raccoons at the hollow log: scene and camera

Three yarn raccoons are out at night around a hollow log beside a forest pool. They have grizzled gray coats, black masks, long dark fingers and ringed tails. One sits at the edge and rolls a berry between its hands in the water, then lifts it to nibble. One leans out of a broken window in the side of the log and looks around, ducks, and comes back. One walks along the mossy top, wobbles with its tail swinging, looks down at the washer, looks up at the moon and turns round. Every dip sends rings over a knitted pool that mirrors the log, the trees and the sky. Shelf mushrooms, cattails, water lilies, ferns and fireflies fill the bank. The moon is stitched yarn. The sky is blue-black brush strokes with streaks of lilac.

![Preview](raccoons-at-the-hollow-log-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Washing raccoon | Sits at the edge of the pool and rubs a red berry in the water |
| Raccoon in the window | Looks out of a round hole in the side of the log and ducks once |
| Raccoon on top | Walks along the log, wobbles, looks down the end and turns back |
| Hollow log | 5.5 units long and one in radius, open at both ends, with moss and shelf mushrooms |
| Pool | A mirror for the moon, with lily pads, reeds and stones |
| Air | 26 fireflies and low mist |
| Wood | 28 dark trees and ferns |
| Moon | At 9, 27, -66, enlarged 7.6 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 7.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Gray | `#8a8a92` `#7c7c86` `#9a9aa1` |
| Char | `#3a3a42` `#2f2f37` `#45454e` |
| Cream | `#e6e0d4` `#d8d1c4` `#efeae0` |
| Black | `#1b1a20` `#232229` `#151419` |
| Buff | `#a79a8a` `#988b7c` `#b5a897` |
| Nose | `#121015` `#1a181d` |
| Tongue | `#b8606c` |
| Inner | `#b8a7a0` `#a5948e` |
| Finger | `#34323a` `#28262d` |
| Bark | `#6a5648` `#5c4a40` `#78624f` `#503f38` |
| Furrow | `#2c2430` `#38303a` |
| Wood | `#9a7450` `#a9835c` `#86643f` `#b8926a` |
| Rot | `#5a4030` `#6b4c38` `#4a3428` |
| Moss | `#4f7a56` `#5d8a5e` `#426a50` `#78a068` `#6b9862` |
| Soil | `#3d3850` `#484260` `#332f45` |
| Stone | `#6a6f92` `#7b80a4` `#595e80` |
| Water | `#2c3a86` `#34479a` `#24306f` `#4258ac` |
| Pad | `#4a8a66` `#5c9c70` `#3d7758` |
| Reed | `#6f9a78` `#86ae84` `#5a8468` `#9ab98a` |
| Shelf | `#d8a56a` `#c68f55` `#e8c08a` |
| Fern | `#5b946a` `#6fa878` `#4a7f5e` |
| Leaf | `#3c6a5c` `#4a7c68` `#2f584e` `#5b8f74` |
| Tube | `#5a3a2c` `#6b4634` |
| Sky, horizon to top | `#5d5796` `#23265c` `#3f3878` `#10122f` `#070818` |
| Around the moon | `#e6dcff` `#a99be6` |
| Accent strokes | `#cdb0ff` `#a58ff0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#dfe4ff`, intensity 3.4, from 3, 10, -5, with soft 2048 px shadows |
| Fill light | Directional, `#c9c2ff`, intensity 2, from 3, 5, 9, no shadow |
| Sky and ground light | Hemisphere, `#9aa2ee` above and `#34305c` below, intensity 1.9 |
| Fog | `#262a5e`, from 11 to 62 units. The moon and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Washing:** the two hands rub in opposite circles, and rings spread from them. At 24 and 50 seconds it eats
- **Window:** a slow look left and right, and a quick duck at 38 seconds
- **Walking:** careful steps with three wobbles. The tail swings against each one
- **Camera:** passes through the inside of the log
- **Fireflies:** drift, brighten and fade

## Film

Starts inside the log, looking past the raccoon at the window and out to the pool. It comes out beside the washer's busy hands, then turns back to the face in the window, follows the one on top as it wobbles, and ends across the water with all three. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -3, 1.12, -0.32 | Pool from inside the log | Washing raccoon | 44° |
| 9 s | 0.3, 1.18, -0.42 | Pool from inside the log | Washing raccoon | 42° |
| 14 s | 2.5, 1.12, 0.45 | Its hands | Its hands | 38° |
| 18.5 s | 3.1, 0.75, 2.1 | Washing raccoon | Its hands | 32° |
| 24.5 s | 3.75, 0.4, 2.5 | Washing raccoon | Washing raccoon | 30° |
| 31 s | 2.4, 1.2, 4.3 | Raccoon in the window | Raccoon in the window | 28° |
| 37 s | 1.5, 1.55, 3.9 | Raccoon in the window | Raccoon in the window | 27° |
| 43 s | 0.4, 1.9, 4.9 | Top of the log | Raccoon on the log | 32° |
| 49.5 s | 3.7, 1, 7.2 | Two raccoons | Near bank | 40° |
| 56 s | 4.5, 1.6, 7.9 | Log | Moon | 42° |
| 59.99 s | 4.5, 1.6, 7.9 | Log | Moon | 42° |
| 60 s | -3, 1.12, -0.32 | Pool from inside the log | Washing raccoon | 44° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the raccoon in the window, the water lilies, the washing raccoon, the moon. The head turns first and focus follows about a third of a second later.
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
