# Cherry blossom, one light: scene and camera

A pink cherry tree stands alone on bare dirt. A white star, the Starpower logo, hangs low on the left as the sun. Its light is the only light. It glows through the petals and throws the shadow of the whole tree across the ground to the right. Petals keep falling and collect on the dirt. Behind it all, a painted sky runs from purple at the horizon to black overhead, and the brush never stops.

![Preview](preview.jpg)

## Scene

One unit is one metre. The front is +z and the trunk stands at the centre.

| Part | Details |
| --- | --- |
| Tree | About 7 units high, 10 wide. 1 trunk, 9 roots, 6 limbs, 42 branches, 210 smaller branches, 630 twigs |
| Bark | Dark red-brown, slightly shiny, with pale rough bands and cracks near the ground |
| Blossom | 21,000 five-petal flowers around 8,567 places on the thin branches (9,500 larger flowers on phones) |
| Petals in the air | 620, drifting right and toward the camera |
| Petals on the dirt | 6,500, thickest under the crown |
| Ground | One sheet of dirt with a low mound under the tree, gentle waves, and hills in the distance |
| Loose dirt and stones | 900 clods and 170 granite stones |
| Sun | The logo as supplied, with bloom and a soft pink glow. It rocks and breathes slightly |
| Sky | 8192 × 2048 canvas, 11,000 strokes to start, then about 300 new ones per second |
| Clouds | 7 clouds of stitched lilac wool, 65 balls in all, about 145 units away |

There are no downloaded models or textures. The logo is the only image; everything else is code.

## Light

| Light | Setting |
| --- | --- |
| Sun | Directional, colour (1, .91, .83), intensity 7.5, from 53° left of straight ahead and 32° up. 4096 px shadow map |
| Logo | Drawn 50° left and 21.5° up, a little lower than the light, so the star and the tree's shadow both fit in the picture |
| Fill, ambient, sky light | None |
| Bounced light | 470 small lamps, placed where the sun lands on dirt and blossom. Each one sends that light on, brown from the dirt and pink from the petals. Worked out once at the start |
| Light through petals | Up to 95 percent for flowers and falling petals, 70 percent for petals on the ground |
| Shadows | Sharp near the object, softer with distance |
| Fog | Dark purple, from 13 to 120 units |

## Movement

One wind function moves the wood and the flowers together. Falling petals are a function of time only, so any second can be drawn on its own. Clouds breathe. The sky keeps being painted.

## Film

The opening film is 32 seconds long. Positions are x, y, z. Lens is the vertical field of view.

| # | Time | Camera moves from → to | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- | --- |
| 1 | 0–9 s | (1.5, .75, 16.5) → (.5, 1.5, 13.6) | Tree on the right, sun on the left | Petals on the dirt → tree, at 2.6 s | 50° |
| 2 | 9–16 s | (-3.1, 2.7, 5.6) → (-3.5, 3, 5) | The star, with blossom at the edge | Blossom → star, at 3.4 s | 34° |
| 3 | 16–23 s | (-2.6, .55, 4.6) → (-1, .95, 5.1) | Roots, then up the trunk | Near petals → trunk, at 1.8 s | 44° |
| 4 | 23–32 s | (5.5, 5.6, 12.5) → (.8, 2.5, 14.6) | Down from the crown to the full view | Crown → tree, at 4 s | 50° |

- **Handheld feel:** slow noise adds small movements and turns.
- **Focus shifts:** each takes 1.5 seconds.
- **Depth of field:** from true depth, moderate, with a wide sharp zone. The far sky and the star stay almost sharp.
- **Finish:** bloom, soft vignette, light grain, filmic roll-off that keeps the pinks true.
- **Phones:** in portrait, shots 1 and 4 move to the right so the star and the tree line up, and the lens widens.

## Free camera

A click, a scroll or a movement key skips the film.

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Point | Focus on that spot |
| Scroll | Zoom, from 78° wide to 5° telephoto |
| Shift and scroll | Aperture |
| W A S D, Q, E | Move, down and up; hold Shift to go faster |
| Touch | Drag to look, stick to move, pinch to zoom, tap to focus |

After 3 seconds without input, or when the pointer leaves the window, the camera walks by itself. It looks around like a person, goes up to things that stand out, circles them, zooms in and shifts focus.
