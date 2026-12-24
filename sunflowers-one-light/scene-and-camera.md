# Sunflowers, one light: scene and camera

A tall branching sunflower plant pushes up through bare dirt, opens its flowers and sways in a light wind. One hard light comes from the left, so the right side of everything falls into very deep shadow. A blue sky paints itself behind it in live brush strokes.

![Preview](preview.jpg)

## Scene

| Part | Details |
| --- | --- |
| Plant | 6.6 units tall, 5 main stems, 29 branches, 251 leaves, 29 open flowers, 5 buds. Positions read off the photo |
| Flower head | 38 petals in two rows, 620 florets in a golden-angle spiral, green cup with 31 bracts |
| Stems | Ridged and bristly, with purple patches; 24,864 bristles in total |
| Ground | Dirt to the horizon, a low mound at the roots, 210 large clods, 4,500 small clods, 1,400 bits of grit |
| Sky | Deep blue canvas, 160 brush strokes being painted at any moment, never cleared |
| Clouds | 6 wool clouds, about 200 units away, made of curled yarn locks |
| Dust | 420 specks drifting left to right |

Nothing else is in the scene: no buildings, no grass, no fence. There are no downloaded models or textures; all shapes and surfaces are code.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0d6`, intensity 6.4, from the left and slightly in front, about 25 degrees above the ground |
| Shadows | 4096 px map in an 18 by 14 unit box around the plant, soft edge radius 1.6 |
| Shadow lift | Hemisphere light at 0.17, blue `#a8c0ff` from above and brown `#8a6a50` from below. It keeps the dark side barely readable |
| Light through petals and leaves | Taken from the key light only, 0.55 for petals, 0.42 for leaves and 0.3 for bracts |
| Reflections | None |
| Fog | `#0d2a66`, density 0.0035 |

## Growth and wind

- The plant grows for about the first 11 seconds: stem tips first, then leaves, then heads, then petals. **G** plays it again.
- Gusts travel from left to right. The sway grows with height, and leaves, heads and petals add a smaller flutter.
- Shadows use the same movement as the plant.

## Film

The film is 67 seconds long and loops. Positions are x, y, z in scene units. The plant stands at 0, 0, 0 and the front is +z. Lens is the vertical field of view in degrees; each shot also zooms in by 6 percent.

| # | Time | Camera moves from → to | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- | --- |
| 1 | 0–12 s | (-1.4, 0.75, 4.2) → (0.6, 2.9, 11.3) | Roots, rising to the whole plant | Roots → low front flower | 43° |
| 2 | 12–21 s | (-2.3, 3.5, 4.6) → (0.5, 4.5, 4.2) | Slides across the middle flowers | Left flower → upper right flower | 30° |
| 3 | 21–30 s | 1.5 → 1.05 units in front of the main flower, slightly above | Main flower, close up | Main flower | 30° |
| 4 | 30–39 s | Ground level, (-1.5, 3.6) → (-0.7, 3.2) in x and z | Up through the lower leaves | Dirt clods → low flower | 52° |
| 5 | 39–48 s | (3.6, 5.6, 4.4) → (1.6, 6.3, 4.9) | The top flowers | Upper right → top flower | 36° |
| 6 | 48–57 s | (6.6, 4.2) → (5.4, 5.6) in x and z, 1.26 above the soil | The shadow side | Right-hand flower → plant centre | 46° |
| 7 | 57–67 s | (-3.4, 1.8, 9.8) → (-1, 3.2, 11.6) | The whole plant | Low flower → plant centre | 42° |

- **Handheld feel:** layered noise adds small tilt, pan, roll and height changes. The look point trails its target slightly.
- **Focus shifts:** each one happens between 38 and 66 percent of the shot.
- **Depth of field:** 84 samples per pixel from true depth, kept moderate so the subject stays readable.
- **Finish:** light bloom, soft vignette, ACES filmic colour at exposure 1.02.
- **Phones:** in portrait the lens widens by 35 percent.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Right-drag | Slide |
| Hover | Focus on that exact spot |
| Scroll | Zoom from wide (75°) to telephoto (4°) |
| W A S D, Q, E | Fly; hold Shift to go faster |
| Touch | Drag to look, pinch to zoom |
| G | Grow the plant again |

After 3 seconds without input, or when the pointer leaves the window, the film takes over again with a smooth move.
