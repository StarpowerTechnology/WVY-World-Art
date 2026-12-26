# Harp seal pup on the ice: scene and camera

A fluffy white harp seal pup with huge black eyes and a black nose lies on snowy pack ice beside a breathing hole. Its mother, silver with a dark face and a dark harp shape on her back, rises from the blue-green water below. The underside of the ice glows blue, with threads of light and silver bubbles under the hole. The sun sits low in a sky of baby blue, cream and soft coral brush strokes.

![Preview](harp-seal-pup-on-the-ice-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Harp seal pup | One, about 1 long, lying 2 units to the right of the hole |
| Harp seal mother | One, 2.6 long. She swims up from 4 units below and leans on the rim |
| Breathing hole | An oval 2.2 by 2, 1.2 deep |
| Underside of the ice | A second knitted surface below, glowing blue, with 26 beams of light through the hole |
| Ice blocks | Up to 34, 4 to 19 from the hole |
| Bubbles | 150, rising round the mother |
| Falling snow | 620 flakes in a box that moves with the camera |
| Sun | At -15, 17, -70, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 3.1 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| milk | `#fffefa` `#fbf7ef` `#fff9ee` `#f7f3ec` |
| silver | `#c3c8cf` `#b4bac3` `#d0d4d9` `#a8afb9` |
| char | `#33363f` `#3d414b` `#2a2d35` |
| belly | `#dfe1e4` `#e9e9e8` |
| jet | `#0b0a0d` `#141216` |
| rosy | `#d98f8a` `#c97b78` |
| drift | `#ffffff` `#f3f7fd` `#e6eff9` `#faf4f3` |
| blue | `#8fd6ec` `#a9e2f2` `#6fc3e2` `#bfeaf5` `#58aed4` |
| glass | `#3b93bd` `#4aa3c9` |
| Sky, horizon to top | `#ffb9a3` `#ffd3bd` `#fff0d8` `#cfe9f3` `#9ccdee` `#74b3e2` |
| Sky near the sun | `#fff6e0` `#ffd9bd` |
| Accent strokes | `#ffd0c0` `#a9d8f2` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#fff0dd`, intensity 2.9, from (-6,8,-1.5), 2048 px soft shadows |
| Fill light | `#e6efff`, intensity 1.35, from (4,4,8), no shadow |
| Sky and ground light | `#d6eafa` above, `#dfe2ee` below, intensity 1.75 |
| Fog | `#dfe6ea`, from 14 to 70 units. The sun ignores it |
| Under water | Everything sinks into `#0d6a86` with distance, 0.2 per unit |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Mother:** turns slowly up out of the dark, comes up in the hole at 8 seconds, breathes, and leans out onto the ice at 19.
- **Noses:** they touch twice, from 23.6 and from 46 seconds, and both close their eyes a little.
- **Pup:** wriggles, rolls right over at 34 to 41 seconds, and pats the snow so that chips fly.
- **Leaving:** she slides back at 55 and dives at 57 with a splash.
- **Water:** drops and ripples at each entry, bubbles below.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. It begins 3.7 metres under the ice, looking up at the hole as the mother swims past, rises through the water beside her, and comes out next to the pup at 14 seconds. They touch noses at 25 and again at 48. In between the pup wriggles, rolls right over at 35 and pats the snow at 42. At 57 the mother slips back and the camera follows her down.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.3, -3.7, 1.5 | Breathing hole | Mother seal | 44° |
| 5 s | 0.94, -2.69, 1.05 | Breathing hole | Mother seal | 46° |
| 9.2 s | 0.54, -1.34, 0.43 | Glow in the sky | Mother's face | 52° |
| 12 s | 0.55, 0.09, 0.49 | Glow in the sky | The sun | 50° |
| 14.4 s | 0.94, 0.62, 1.55 | Pup | Pup | 38° |
| 18 s | 1.47, 0.49, 1.5 | Pup's face | Pup's face | 28° |
| 24.5 s | 1.15, 0.49, 2.16 | Both noses | Both noses | 26° |
| 31 s | 1.2, 0.47, 1.75 | Both noses | Both noses | 20° |
| 35.5 s | 2.06, 0.63, 2.21 | Pup | Pup | 30° |
| 43 s | 1.25, 0.41, 1.56 | Pup's face | Pup's eye | 24° |
| 48 s | 0.96, 0.45, 1.95 | Both noses | Both noses | 22° |
| 54 s | 1.1, 0.61, 2.31 | Both noses | Both noses | 28° |
| 58 s | 1.01, 0.76, 1.51 | Breathing hole | Mother seal | 42° |
| 60.6 s | 0.5, 0.11, 0.5 | Mother seal | Mother seal | 50° |
| 62.4 s | 0.85, -1.7, 0.75 | Mother seal | Mother seal | 50° |
| 66 s | Back to the start | Breathing hole | Mother seal | 44° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at mother's face (16.2 s), mother's face (21.2 s), pup's eye (28 s), pup's tail (39 s), the sun (45.2 s), mother's face (51 s). The head turns first and focus follows about a third of a second later.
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
