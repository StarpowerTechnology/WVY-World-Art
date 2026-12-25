# Dandelions, one light: scene and camera

Dandelions push up through bare dirt, open, and lose their seeds to a soft wind. One hard sun shines from the left. The right side falls into near black, and the only thing that lifts it is the same sunlight coming back off the inside of the sky dome. Clouds of knitted white yarn keep merging and splitting overhead.

![Preview](preview.jpg)

## Scene

| Part | Details |
| --- | --- |
| Plants | 10 stems from three close roots: 4 seed heads, 4 blooms, 2 buds, 46 leaves. The tallest head is 4.4 units high |
| Seed heads | About 180 seeds each, placed with the golden angle. Every seed has a ribbed body, a thread and 34 parachute hairs |
| Blooms | 170 toothed straps and 78 curled stigmas each, with two rings of green bracts |
| Loose seeds | 70 already on the wind, 18 lying on the dirt, 1 that the camera follows |
| Ground | The dirt from Sunflowers, one light: 210 large clods, 4,500 small clods, 1,400 bits of grit |
| Sky | Deep blue canvas, 160 brush strokes being painted at any moment, never cleared |
| Clouds | 7 living blobs of 13 balls each, knitted in white yarn, about 200 units away |
| Dust | 420 specks drifting left to right |

Nothing else is in the scene. There are no downloaded models or textures; all shapes and surfaces are code. The scene is about 7.3 million triangles including shadows.

## Light

| Light | Setting |
| --- | --- |
| Sun | Directional, `#fff0d6`, intensity 6.4, from (-1, .44, .04): left, 24 degrees up. 4096 px shadow map |
| Bounce | The same sunlight after it lands on the far side of the dome. It comes from (1, .42, -.04), has the sun's colour, and casts its own soft shadow (768 px map). At the starting setting it has 6.5 percent of the sun's strength |
| Soft part of the bounce | A small environment map of the lit dome: bright where the sun lands, black below the horizon, no blue |
| Fill light | None |
| Light through fluff | Fades along its path through each seed head, from the sun and from the bounce |
| Light through thin parts | Petals .5, leaves .38, bracts .28, seed hairs .62, stems .16 |
| Fog | `#0d2a66`, density 0.0035 |

The slider at the bottom right sets how much light the dome gives back, from **No bounce: perfect black** to **Mirror dome**. A shadowed leaf measures about RGB 2, 1, 0 at the lowest setting, 9, 7, 1 at the start and 36, 32, 6 at the highest.

## Wind

One turbulence field drives everything. It follows Blender's Noise texture: 3 octaves of detail, roughness .55, distortion .45, scale .42. Its Y input is `#frame/50` at 24 frames per second, and that axis lies along the wind, so gusts travel from left to right.

- **Stems** are damped springs. Tall ones swing slowly, short ones quickly.
- **Seeds** let go when a gust is strong enough, in patches. They then take on the speed of the air, which swirls (curl noise), and swing under their parachutes.
- **Petals** are heavier. They tumble, fall and stay on the dirt.
- **Regrowth:** a lost seed or petal grows back a few seconds after its flight ends.

## Film

The film is 67 seconds long and loops. Positions are x, y, z in scene units. The front is +z. Lens is the vertical field of view in degrees; each shot also zooms in by 6 percent.

| # | Time | Camera moves from → to | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- | --- |
| 1 | 0–12 s | (-1.3, .7, 4) → (.3, 2.6, 10.6) | Roots, rising to all the plants | Roots → tallest head | 41° |
| 2 | 12–21 s | (-3.3, 3.2, 3.9) → (-.5, 4.3, 4.3) | Slides from the left head to the tallest | Left head → tallest head | 32° |
| 3 | 21–30 s | 2.8 → 2.1 units in front of the tallest head | The fluff, close up | Front of the fluff | 34° |
| 4 | 30–39 s | Travels beside one flying seed, about 1.8 units away | The seed | The seed | 32° |
| 5 | 39–48 s | 2.4 → 1.7 units from the front bloom, from above | The front bloom | Small seed head → bloom | 36° |
| 6 | 48–57 s | Near the dirt on the right, (5.4, 3) → (4.2, 4.6) in x and z | Up at the dark side | Right head → tallest head | 50° |
| 7 | 57–67 s | (-3.2, 1.4, 9.2) → (-.6, 2.8, 10.8) | All the plants | Small seed head → tallest head | 42° |

- **Handheld feel:** layered noise adds small tilt, pan, roll and height changes.
- **Focus shifts:** each one happens between 38 and 66 percent of the shot.
- **Depth of field:** 84 samples per pixel from true depth, kept moderate.
- **Finish:** light bloom, soft vignette, ACES filmic colour at exposure 1.02.
- **Phones:** in portrait the lens widens by 35 percent.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Right-drag | Slide |
| Hover | Focus on that exact spot |
| Scroll | Zoom from wide (75°) to telephoto (4°) |
| Shift and scroll | Aperture |
| W A S D, Q, E | Fly; hold Shift to go faster |
| Touch | Drag to look, pinch to zoom |
| G | Grow the plants again |

After 3 seconds without input, or when the pointer leaves the window, the film takes over again with a smooth move.
