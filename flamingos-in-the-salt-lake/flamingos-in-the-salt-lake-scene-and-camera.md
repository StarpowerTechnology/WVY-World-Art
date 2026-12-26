# Flamingos in the salt lake: scene and camera

Twelve stitched yarn flamingos wade in a shallow pink salt lake. They have coral and pale pink feathers, thin red legs and bent bills with black tips. Five sweep their bills upside down through the water, five march in a loose line and flick their heads left and right together, and two run and take off with black wing tips spread. The yarn water mirrors the birds and the sky and has white salt banks. Lilac hills stand far away. The sun hangs low in a sky of rose, lilac and gold brush strokes.

![Preview](flamingos-in-the-salt-lake-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Flamingos | Twelve: five that feed, five that march, two that run and fly |
| Lake | Shallow pink water with a mirror image, out to the horizon |
| Salt banks | Six long ones and 26 small lumps |
| Hills | Three knitted ranges 40, 48 and 58 away, in salt white, rose and lilac |
| Loose down | 14 small feathers that sink through the air |
| Glints | 60 small lights on the water |
| Sun | At -9, 12.5, -62, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 5.7 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| coral | `#f58d74` `#f9a48d` `#ee7663` `#fb9a80` |
| blush | `#ffd0c6` `#fbbdb3` `#ffdcd2` `#f7aca4` |
| rouge | `#e8505f` `#d94058` `#f0656c` |
| shank | `#e9585f` `#dd4757` `#f26f6c` |
| jet | `#17131a` `#211b24` |
| bone1 | `#fffaf0` `#fdf0e2` `#fff6ea` |
| salt | `#fff9f4` `#ffeee8` `#fbe4e2` `#fffdfb` |
| haze | `#c9a0c8` `#b98fc4` `#d6b0cf` `#a985bd` |
| rosy | `#f0b3b8` `#e9a2b0` |
| Sky, horizon to top | `#ffd489` `#fdc293` `#f6a6a5` `#e39dbd` `#b99bd3` `#9a90cc` |
| Sky near the sun | `#fff0b4` `#ffd98e` |
| Accent strokes | `#ffe0b8` `#d3a6d8` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe6c4`, intensity 2.7, from (-6,7,6), 2048 px soft shadows |
| Fill light | `#e6c0ec`, intensity 1.4, from (7,4,4), no shadow |
| Sky and ground light | `#f2cfe0` above, `#d08fa4` below, intensity 1.75 |
| Fog | `#f0bcc0`, from 15 to 75 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Feeding:** necks fold down and bills sweep from side to side. One bird after another lifts its head to look round.
- **March:** five birds walk close together on a long oval and flick their heads left and right in time.
- **Take-off:** at 37.5 seconds two start to run, kicking up splashes. They leave the water at 43 and fly over the flock.
- **Water:** ripples follow every step and every bill.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera skims over the water between the legs, stops beside a bill sweeping upside down at 16 seconds, then joins the march at 26. At 37 two flamingos start to run, and at 43 they leave the water. The camera follows them up, rises above the flock at 54 and comes back down to the water.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.35, 0.21, 5.39 | Across the lake | A feeding bill | 46° |
| 6 s | 0.06, 0.13, 2.77 | Across the lake | Legs | 44° |
| 11 s | -0.03, 0.19, 1.2 | Another feeding bill | Another feeding bill | 36° |
| 16 s | -0.06, 0.16, 2.8 | A feeding bill | A feeding bill | 30° |
| 20.8 s | -0.46, 0.13, 2.59 | A feeding bill | Eye of a feeding bird | 27° |
| 26 s | 1.3, 1.06, -0.91 | The marching group | Leader of the march | 34° |
| 31 s | 0.6, 1.21, -1.1 | The marching group | Face of a marching bird | 26° |
| 33.6 s | -2.41, 2.49, 3.2 | The running flamingo | Face of a marching bird | 40° |
| 37 s | -5, 0.79, 7.49 | The running flamingo | The running flamingo | 36° |
| 40.5 s | -1.98, 0.51, 7.29 | The running flamingo | Its face | 36° |
| 43.6 s | 2.59, 0.7, 7.61 | The running flamingo | Its face | 36° |
| 48 s | 3.41, 2.21, 7.8 | The running flamingo | The running flamingo | 38° |
| 54 s | 1.6, 6.42, 4.61 | The flock | The flock | 46° |
| 60 s | 0.6, 4.6, 6.18 | The flock | Leader of the march | 42° |
| 66 s | Back to the start | Across the lake | A feeding bill | 46° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun (3 s), a feeding bill (8.6 s), the sun (23.4 s), leader of the march (28.6 s), the sun (56.6 s), third feeding bird (51 s). The head turns first and focus follows about a third of a second later.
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
