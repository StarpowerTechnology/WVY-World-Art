# Swans and cygnets at dawn: scene and camera

Two pure white stitched yarn swans glide on a misty lake at dawn with five gray cygnets. The swans have orange bills, black face marks and long curved necks. They face each other and touch bills, so their necks form a heart. Then they turn and lead the family away. Four cygnets swim behind their mother, and one rides between her wings. Water lilies, reeds and lilac woods stand around the calm water. The sun hangs low in a sky of pale lilac, rose and cream brush strokes.

![Preview](swans-and-cygnets-at-dawn-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Father swan | One, scaled 1.12. He meets his mate at the middle and later swims the outer path |
| Mother swan | One, on the inner path, with a cygnet on her back |
| Gray cygnets | Five. Four swim behind her, 0.47 apart, one rides |
| Water lilies | Up to 120 pads and their flowers in ten patches |
| Reeds | Eleven clumps round the edge |
| Lake | Knitted water, nearly flat, 60 units in radius |
| Mist | 150 soft patches that drift just above the water |
| Lilac woods | 150 round trees 26 to 36 away and a far ridge at 50 |
| Sun | At -21, 11.5, -58, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 5.1 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| white | `#ffffff` `#fbf9fb` `#f6f2f8` `#fffcf4` |
| milk | `#f4ecf6` `#ece2f1` `#fff6ee` |
| orange | `#f58a35` `#ee7c26` `#fb9a4a` |
| jet | `#18161c` `#232028` |
| ash | `#cdc8d2` `#bdb8c5` `#dcd8e0` `#aeaab8` |
| pearl | `#f3eff4` `#e8e3ec` |
| padC | `#7fae83` `#93bf90` `#6d9c7c` `#a7c998` `#b28fa0` |
| petal | `#fff3f6` `#ffd9e4` `#ffc3d6` `#fffaf2` |
| heartC | `#ffcf4d` `#ffbe35` |
| reedC | `#b7b48a` `#a3a87f` `#cdbf97` `#94a08a` |
| shore | `#a996bf` `#b7a2c6` `#9a8bb6` `#c3abc8` |
| Sky, horizon to top | `#fff0d6` `#fbdcd0` `#f3bfcd` `#dcb9dc` `#bfaee0` `#a79bd6` |
| Sky near the sun | `#fff6dc` `#ffe2b6` |
| Accent strokes | `#ffeede` `#d3bdea` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe6cc`, intensity 2.5, from (-5,7,5), 2048 px soft shadows |
| Fill light | `#e2ccff`, intensity 1.4, from (6,4,-3), no shadow |
| Sky and ground light | `#ead9f2` above, `#a78fb4` below, intensity 1.55 |
| Fog | `#e6cfdf`, from 9 to 52 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Meeting:** both swans glide in and turn to face each other; from 13 to 25 seconds their bills touch and their necks form a heart.
- **Leaving:** at 27 they turn away and lead the family once round the lilies.
- **Cygnets:** paddle in a loose line, dip their bills in turn at 16, 18, 20 and 23, and stretch up to peep.
- **Rider:** sits between its mother's wings, looks around, and dozes from 50 to 60.
- **Wakes:** a V spreads behind each swimmer, stronger when it swims faster.
- **Mist:** drifts in a slow circle.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera comes in low through the mist while the swans glide together, and holds on the heart from 13 to 25 seconds, with the reflections in the lower half. It then travels with the family, close to the riding cygnet at 40 and the swimming ones at 46, and ends with the father passing in front.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.9, 0.62, 6.2 | Both swans | Father's head | 44° |
| 7 s | -0.34, 0.42, 4.19 | Both swans | Both heads | 42° |
| 13.5 s | 0.06, 0.41, 2.76 | Both swans | Both heads | 38° |
| 19 s | -0.09, 0.52, 1.94 | Both heads | Both heads | 30° |
| 24.5 s | 0.31, 0.41, 2.71 | Both swans | Both heads | 38° |
| 30.5 s | -0.18, 0.51, 3.1 | Both swans | Mother's head | 42° |
| 36 s | 1.02, 0.81, 0.43 | Riding cygnet | Riding cygnet | 34° |
| 40.5 s | 1.41, 0.79, -0.61 | Riding cygnet | Riding cygnet | 27° |
| 46 s | 2.42, 0.3, -0.37 | Swimming cygnets | A cygnet | 34° |
| 51.5 s | 1.49, 0.54, 3.1 | Mother and cygnets | Mother's head | 44° |
| 57 s | 1.29, 0.44, 5.2 | Father swan | Father's head | 38° |
| 62 s | -0.61, 0.51, 6 | Father swan | Father's head | 42° |
| 66 s | Back to the start | Both swans | Father's head | 44° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the sun (3.2 s), water lily (10.2 s), the sun (21.8 s), a cygnet (32.8 s), mother's head (43 s), the sun (54 s). The head turns first and focus follows about a third of a second later.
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
