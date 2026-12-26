# Orcas beside the mountains: scene and camera

A family of four yarn orcas surfaces in a cold fjord: a bull with a tall straight fin, two cows with shorter curved fins, and a calf. They are glossy black with white eye patches, white bellies and a gray saddle behind the fin. One after another they rise, blow a tall misty puff, arch their backs and slide under. At about 32 seconds one cow lifts her head straight up out of the water and slowly turns to look around, then sinks back with a ring of white threads. Snowy knitted mountains and more than five hundred dark pines line the water, and the sea carries their dim reflection. The sky is blue-gray, peach and white brush strokes round the sun.

![Preview](orcas-beside-the-mountains-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Bull | Seven units long at size 1.1, with a straight fin that stands two units above his back |
| Cows | Two, at size 0.95 and 0.88, with shorter curved fins |
| Calf | One, at size 0.52, close behind the first cow |
| Mountains | Knitted slopes on both sides and across the end, up to about 23 units high, snow above and dark scrub below |
| Pines | Up to 560, along the shore on both sides, a few with frost |
| Mist | A puff of 110 soft dots for each animal |
| Sea | Knitted rows with four gentle waves |
| Sun | At -7, 19, -72, enlarged 6.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.1 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Black skin | `#14171c` `#0f1216` `#1a1e24` |
| White skin | `#f7f8f6` `#eef0f0` `#ffffff` |
| Saddle | `#78818c` `#6b747f` `#868f99` |
| Ink | `#050608` |
| White | `#ffffff` |
| Cliff | `#6f7c8c` `#647182` `#7c899a` `#5a6778` |
| Snow | `#f6f8fb` `#eaf0f7` `#ffffff` `#dfe8f2` |
| Snow in shade | `#c3d2e6` `#b5c7de` |
| Low slopes | `#3f5b52` `#385249` `#48655a` |
| Needles | `#1f3d33` `#26483b` `#1a332b` `#2d5244` |
| Frosted | `#d7e4e6` `#c4d6da` |

The colours of the sky are set as one formula from the bottom to the top of the view. It is warm peach at the horizon, then a pale rose gray, then blue gray, and a deeper slate blue overhead. White and gray blue accent strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe2cc`, intensity 3, from -5, 8, -5, with soft 2048 px shadows |
| Fill light | Directional, `#eef2ff`, intensity 1.6, from 4, 4, 9, no shadow |
| Sky and ground light | Hemisphere, `#c6d4ea` above and `#55707e` below, intensity 1.6 |
| Fog | Fades into the painted colours behind it, from 26 to 150 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Family:** each rises, blows, arches and slides under in a round of 12 seconds, one after another. The bull is up at 0, 12, 24, 36 and 48 seconds
- **Looking around:** at 32 seconds one cow lifts her head straight up out of the water, turns slowly, and sinks at about 41 seconds
- **Mist:** shoots up from the blowhole, spreads and drifts away over about six seconds
- **Bodies:** bend up and down from the tail, never sideways, because whales and dolphins swim that way
- **Water:** rings of foam open where a back or a head breaks the surface
- **Sky:** strokes circle the sun and run sideways further away

## Film

It glides at water level toward the tallest fin, rising and falling with the swell. It passes close along the bull's back, turns to the cow as she looks around, then lifts a little for the whole valley and drifts back to the start. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 5.6, 0.95, 11.5 | The whole family | The bull's tall fin | 42° |
| 9 s | 4.2, 0.66, 8.4 | The bull's tall fin | The bull's tall fin | 40° |
| 17 s | 2.7, 0.55, 5.4 | The bull's tall fin | The bull's tall fin | 40° |
| 24 s | -0.8, 0.7, 5.2 | The whole family | The bull's tall fin | 44° |
| 31 s | 2.6, 0.7, 6.3 | The cow that looks around | The cow that looks around | 38° |
| 37 s | 3.9, 0.95, 5.3 | The cow that looks around | The cow that looks around | 34° |
| 43 s | 3.2, 0.8, 6.2 | The whole family | A cow | 42° |
| 51 s | -3.6, 2.2, 10.5 | The valley | The bull's tall fin | 46° |
| 60 s | 5.6, 0.95, 11.5 | The whole family | The bull's tall fin | 42° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the left mountains, the calf, the right mountains, the bull's tall fin. The head turns first and focus follows about a third of a second later.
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
