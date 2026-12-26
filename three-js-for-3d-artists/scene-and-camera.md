# Three.js for 3D artists: scene and camera

This describes the opening film. Four simple shapes stand on rippled sand as monuments: a malachite sphere, a black marble cube with gold veins, a yellow yarn ring and a tall cone of brain coral. A yarn ball lies in front, and its thread runs over the sand to the ring. Behind them a houndstooth cloth waves between two poles. Wool clouds drift under a sky that is painted live, stroke by stroke. The sun is low and behind everything, so each shape has a bright edge and a long shadow.

![Preview](preview.jpg)

All lengths are in metres. y is up. The camera mostly stands on the +z side and looks toward −z.

## Scene

| Part | Details |
| --- | --- |
| Malachite sphere | Radius 2.5 at (−5.6, 2.45, −1). Rings from the distance to scattered points, polished with a clear coat |
| Marble cube | 4 on each side with 0.16 round edges, at (0.6, 2.82, −2.4), balanced on one edge. Gold veins, slightly sunken and glowing a little |
| Yarn ring | Ring radius 1.75, roll radius 0.62, at (3.1, 2.1, 1.2), 46 twisted strands. Turns once in about 52 seconds |
| Brain coral cone | 6.4 high, 2.7 radius at the foot, at (7, 0, −4.5). Ridges 0.07 high |
| Yarn ball | Radius 0.8 at (−3, 0.75, 9.6) |
| Thread | 0.2 thick, wanders over the sand from the ring toward the viewer |
| Cloth | 9.2 by 6.2, teal and cream houndstooth, at z = −9 between two brushed steel poles 9 high. Two waves, with the sun shining through |
| Pebbles | Up to 420 stones in six colours, many small and few large |
| Wool clouds | 11 clouds of 34 balls each, 62 to 110 away and 17 to 38 high. Each ball is one thread wound nine times. They sway sideways slowly |
| Sand | Flat in the middle, dunes from about 9 to 40 out, wind ripples 0.05 high, warm haze in the distance |
| Sky | A canvas that is never cleared, with 160 strokes being pulled at any time. Orange at the horizon, peach, green-blue, deep teal above. Strokes circle the sun |

There are no downloaded models or image files. All shapes and surfaces are code.

## Light

| Light | Details |
| --- | --- |
| Sun | Warm orange, about 16 degrees high, behind and to the left. Casts the shadows |
| Sky fill | Pale blue-green from above, peach from the sand below |
| Front fill | A weak pink light from the camera side, so the near faces don't go black |
| Reflections | The painted sky itself, with a bright lamp where the sun is |

## Film

Seven shots, 61 seconds, then it repeats.

| Shot | Seconds | Lens | What it does |
| --- | --- | --- | --- |
| 1 | 10 | 46° | Wide opening. Slides right and sinks. Focus goes from the yarn ball to the cube |
| 2 | 8 | 34° | Moves in on the malachite sphere |
| 3 | 8 | 38° | Low over the sand. Focus goes from the yarn ball along the thread to the ring |
| 4 | 8 | 36° | Close to the ring. Focus goes from the yarn to the cloth behind it |
| 5 | 9 | 48° | Slides left between the shapes. Focus goes from the cloth to the clouds |
| 6 | 8 | 34° | Rises along the coral cone |
| 7 | 10 | 40° | Pulls back and rises until the clouds fill the sky. Focus goes from the cube to the clouds |

The camera has handheld shake from smooth noise, a look point that trails a little behind, and a slow push on the lens. The angles are vertical. On tall screens the lens is 35 % wider.

## Free camera

| Input | What it does |
| --- | --- |
| Drag | Look around, not inverted |
| Right-drag | Slide |
| Scroll | Zoom, from a wide 75° to a long 5° lens |
| Shift + scroll | Aperture |
| Pointer over something | Focus there |
| W A S D, Q, E | Fly, down, up. Shift is faster |
| Touch | Drag to look, pinch to zoom |

After three seconds without input, or when the pointer leaves the window, the camera glides back into the film over 2.4 seconds. On the website, the film plays by itself until you press “Fly through the film”.

## Picture

The background blur is a spiral of up to 84 samples, sized by the distance from the focus point. Then come a light bloom, slightly darker corners and film-like tone mapping (ACES). On a slow device the film draws fewer pixels.
