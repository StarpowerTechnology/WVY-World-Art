# Beavers building a dam: scene and camera

Two stitched yarn beavers work on a stick dam across a forest stream. They have thick brown fur, orange front teeth, small hands and flat scaled tails. One swims in with a leafy aspen branch and leaves a V-shaped wake. The other sits on the dam, pats mud into place with its paws and slaps its tail. Water trickles down between the sticks to a lower stream. Yellow aspens stand around the pond, and their leaves drift down. The sun hangs low in a sky of teal, amber and pale pink brush strokes.

![Preview](beavers-building-a-dam-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Beavers | Two: a swimmer with a branch and a builder on the dam |
| Beaver dam | 11 long, about 1.2 high on the stream side |
| Aspen branch | 1.3 long with 64 leaves |
| Lodge | A heap of 120 long sticks over mud, standing in the pond at the right |
| Aspens | 44, in three shapes |
| Pond | Still water with a mirror image, 0.9 above the stream |
| Stream | A knitted sheet that flows away below the dam |
| Sun | At -12, 14, -62, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 8.5 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| brown | `#74482a` `#87562f` `#64391f` `#966538` `#5b341d` |
| tan1 | `#a87b4c` `#b98a58` |
| scale1 | `#4a3b35` `#574540` `#3e312c` `#63504a` |
| leather | `#5b463c` `#6b5347` |
| rust1 | `#f08a24` `#e67a18` |
| soot | `#130d0b` `#1b1310` |
| pale | `#c9ab7e` `#b8966a` `#d8bf95` `#a5835a` |
| barkC | `#7a5a42` `#8a6a4e` `#675040` `#9b7c5c` |
| mudC | `#5a3d2b` `#6b4a34` `#4c3324` `#75543c` |
| gnawed | `#f0d7a0` `#e8c98a` |
| gold | `#f9c83c` `#f3b42e` `#ffdb62` `#ee9f28` `#fbd04a` |
| birch | `#f3f0e6` `#e8e4d6` `#fbf9f2` |
| scar | `#2d2826` `#3c3532` |
| turf | `#8f9a4e` `#a2a656` `#7c8a45` `#b9b062` `#c9a94e` |
| damp | `#6d5138` `#7d6044` |
| flowC | `#3f8584` `#579c97` `#2f6f73` `#6fb0a8` |
| Sky, horizon to top | `#ffd3c8` `#ffcb94` `#f5bd8d` `#a9c8b4` `#5ba8a6` `#3a868f` |
| Sky near the sun | `#ffe9b0` `#ffcf80` |
| Accent strokes | `#ffe1c6` `#79b9b4` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe6bf`, intensity 2.8, from (-6,8,5), 2048 px soft shadows |
| Fill light | `#bfe0d2`, intensity 1.9, from (5,4,-6), no shadow |
| Sky and ground light | `#cfe0d4` above, `#9a7a4e` below, intensity 1.7 |
| Fog | `#d2c6a8`, from 13 to 58 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Swimmer:** comes in with the branch, a V-shaped wake behind it, climbs out at 26.5 seconds, lays the branch down and swims round again.
- **Builder:** pats a lump of mud with both hands in turn and slaps its tail at 8.4, 18.9, 19.6, 31.4, 48.6, 49.5 and 54.8.
- **Water:** trickles through the sticks and foams at the foot of the dam.
- **Aspens:** every leaf trembles on its own.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera swims in behind the first beaver, comes level with its face and the branch at 13 seconds, and reaches the dam at 27. It watches the second beaver pat the mud at 33, rises over the dam at 38 and looks down the stream. At 47 it turns back to see the water trickling through the sticks, then climbs over the pond to the start.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.9, 0.95, 10.89 | The dam ahead | Swimming beaver | 42° |
| 7 s | -0.19, 0.6, 7.17 | Swimming beaver | Swimming beaver | 38° |
| 13 s | -0.64, 0.21, 2.6 | Its face | Its face | 28° |
| 18 s | -0.56, 0.25, 0.36 | Its face | Its face | 24° |
| 23.5 s | -0.05, 0.61, 0.83 | The dam ahead | Building beaver | 36° |
| 28 s | 0.35, 0.54, -1.74 | Face of the building beaver | Face of the building beaver | 32° |
| 33 s | -0.06, 0.49, -2.36 | Its paws | Its paws | 26° |
| 38 s | -0.36, 1.3, -2.31 | The dam | Building beaver | 42° |
| 42 s | 0.51, 2.29, -4.7 | The stream below | The stream below | 48° |
| 46.5 s | 1.2, 0.54, -7.58 | Water over the dam | Water over the dam | 40° |
| 52 s | 0.21, 0.1, -6.92 | Building beaver | Building beaver | 34° |
| 57 s | 1.99, 2.39, -5.6 | Aspens | Aspens | 46° |
| 61.6 s | 1.28, 1.76, 3.41 | Over the dam | The sun | 46° |
| 66 s | Back to the start | The dam ahead | Swimming beaver | 42° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the sun (3.4 s), the lodge (10 s), building beaver (20.8 s), aspens (44.2 s), water over the dam (54.4 s). The head turns first and focus follows about a third of a second later.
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
