# Walruses on the floe: scene and camera

Four walruses with wrinkled cinnamon skin, thick straw-colored whiskers and long ivory tusks share a drifting ice floe. One lies on its side and scratches its chest with a flipper, one throws its head back and yawns, one dozes against the others, and the fourth swims beside the floe. Dark green yarn water rolls around the ice, throws foam against its edge and carries a real mirror image of the animals, the bergs and the sky. The sky is butter yellow, gray and soft blue brush strokes round the sun.

![Preview](walruses-on-the-floe-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Walruses | Four on or beside the floe. Three lie on it and the largest comes out of the sea at x 4.2 |
| Ice floe | An oval 7.1 by 5.1, half a unit above the water |
| Icebergs | Ten, 44 to 60 away |
| Brash ice | Up to 34 small pieces, 5 to 21 from the middle, bobbing on their own |
| Sea | Dark green knitted water with a mirror image |
| Sun | At -16, 15, -70, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.4 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| rust | `#b9764c` `#a8663f` `#c5875d` `#9c5c3a` `#b06f4a` |
| rosy | `#cf9478` `#c4866c` `#d8a288` |
| fold | `#7d4a33` `#86523a` |
| pad | `#d9ab86` `#cc9c77` `#e2b995` |
| ivory | `#fffbea` `#f6edd2` `#fff7dc` |
| quill | `#fff1c9` `#f0dcae` `#e6cf9c` |
| gum | `#e0607a` `#d65070` `#ec7b8c` |
| soot | `#1a1413` |
| snowy | `#ffffff` `#f1f7ff` `#e6f0fa` |
| ice | `#8ccbe6` `#a9dcf0` `#74b9dc` `#c3e8f4` |
| glass | `#3f8fb8` `#5aa6c9` |
| Sky, horizon to top | `#ffe79c` `#fbe2ae` `#cfd0cb` `#a5c6e0` `#7aa8d6` |
| Sky near the sun | `#fff0b8` `#ffdc8c` |
| Accent strokes | `#fff4d2` `#b8bfc4` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#fff0cf`, intensity 2.9, from (-7,8,-1), 2048 px soft shadows |
| Fill light | `#e4ecf2`, intensity 1.3, from (5,4,9), no shadow |
| Sky and ground light | `#cfe0ea` above, `#7f9d92` below, intensity 1.7 |
| Fog | `#cdd6d3`, from 16 to 85 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Scratching:** one lies on its side and combs its ribs with a front flipper, at 1 and again at 45 seconds.
- **Yawn:** the next one lifts its head and opens its mouth wide at 14.5 seconds.
- **Sleep:** the third lies with its chin on the ice and opens one eye when the floe shakes.
- **Hauling out:** at 27 seconds the largest surges up, hooks its tusks over the edge and pulls itself out in three heaves. The floe tilts and rocks back.
- **Back in:** at 57 seconds it slides into the sea again.
- **Water:** splashes and round ripples follow every heave, and water runs off its back for ten seconds.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop from half a metre above the water, with the camera rising and falling on the swell. The scratching comes at 1 to 13 seconds and the yawn at 18. At 27 the fourth walrus surges up, hooks its tusks on the edge and hauls out in three pulls, and the whole floe tilts under it, drops and rocks back. It settles into the pile, then slides back in with a big splash at 57 seconds.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.2, 0.64, 9.39 | Floe | Floe | 40° |
| 6 s | -3.58, 0.59, 6.23 | The scratching flipper | The one that scratches | 33° |
| 11.5 s | -3.9, 0.68, 4.87 | The one that scratches | The one that scratches | 25° |
| 16.3 s | 2.17, 1.63, 4.72 | The one that yawns | The one that yawns | 27° |
| 20.7 s | 1.79, 1.64, 4.64 | The one that yawns | The one that yawns | 22° |
| 24.5 s | 4.41, 0.43, 6.42 | The largest walrus | The largest walrus | 30° |
| 29 s | 4.5, 0.45, 6.31 | Edge | The largest walrus | 36° |
| 36.5 s | 3.8, 0.56, 6.4 | Edge | The largest walrus | 34° |
| 42.5 s | 0.82, 0.75, 8.2 | Floe | Floe | 36° |
| 49.5 s | -3.22, 0.85, 6.22 | The scratching flipper | The one that scratches | 30° |
| 55 s | 2.2, 0.59, 8.19 | Floe | The largest walrus | 40° |
| 60 s | 2.01, 0.52, 8.97 | Floe | The largest walrus | 42° |
| 66 s | Back to the start | Floe | Floe | 40° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun (2.6 s), the sleeper (9.3 s), the largest walrus (22.2 s), icebergs (39.2 s), the sleeper (45 s), the one that yawns (52.2 s), the sun (62.4 s). The head turns first and focus follows about a third of a second later.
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
