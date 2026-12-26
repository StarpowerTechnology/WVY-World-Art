# Alligator in the cypress swamp: scene and camera

A stitched yarn alligator drifts through a cypress swamp at dusk. It has dark ridged armor, a broad rounded snout and gold eyes just above the water. Its tail sweeps slowly from side to side. A small striped turtle rides on its back, stretches its neck and looks around. Duckweed parts in front of the snout and closes again behind the tail. Tall cypress trees with flared roots and hanging Spanish moss stand in the water, and fireflies glow. The sun hangs low in a sky of olive, orange and violet brush strokes.

![Preview](alligator-in-the-cypress-swamp-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Alligator | One, 5.5 long. It swims a circle of radius 6.5 in 66 seconds |
| Turtle | One, on its back behind the shoulders |
| Cypresses | Fourteen near ones and up to 26 in the haze |
| Cypress knees | Up to 120 small stumps in the water round the trunks |
| Fallen logs | Two, with moss |
| Duckweed | Up to 27,000 single leaves |
| Fireflies | 46 small lights |
| Far woods | A low hazy wall 46 away |
| Sun | At 3, 11, -60, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 10.2 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| hide1 | `#4a573c` `#58654a` `#3d4933` `#66714f` `#4f5d46` |
| plate | `#2c3522` `#38412d` `#232b1c` `#454e36` |
| cream | `#d8cb98` `#c9ba86` `#e4d9ac` |
| ivory | `#fff6da` `#f2e6bf` |
| gold | `#ffc422` `#ffb212` `#ffd84a` |
| maw | `#d98f7c` `#c97a6a` `#e3a490` |
| soot | `#14120f` `#1f1b17` |
| shellC | `#4f5f33` `#5d6e3c` `#42512b` |
| stripe | `#e6c04a` `#d8ac38` `#f2d568` |
| skinT | `#4d6a3c` `#5b7a45` |
| rouge | `#d8412c` `#e8553a` |
| weedC | `#8fb63f` `#a4c84e` `#7ba235` `#b9d565` `#6b9030` |
| barkC | `#7d6a58` `#6b5a4a` `#8f7b66` `#5c4d42` |
| mossT | `#6f8040` `#82924c` |
| beard | `#a9ad86` `#9aa07c` `#bcbd98` `#8b9170` |
| needle | `#7f8f45` `#94a04e` `#6c7d3c` `#b08a45` |
| haze | `#8d7a64` `#9c8468` `#7c7060` |
| Sky, horizon to top | `#ff9a4e` `#fbab58` `#d79a58` `#96915a` `#7d7180` `#7a5c9c` `#533f80` |
| Sky near the sun | `#ffdc92` `#ffb557` |
| Accent strokes | `#ffbe74` `#8d6aa8` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffd09a`, intensity 3.4, from (-4,7,-6), 2048 px soft shadows |
| Fill light | `#c3a9dc`, intensity 2, from (5,5,7), no shadow |
| Sky and ground light | `#c9b2c0` above, `#5a5a3a` below, intensity 2.2 |
| Fog | `#c79a78`, from 13 to 58 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Alligator:** glides on, tail and body in one slow wave, opens its jaws at 8.6 and 57 seconds, and sinks lower at 44.
- **Turtle:** looks round, stretches at 22, and pulls in its head when the water comes close.
- **Duckweed:** opens in a V in front of the snout and closes again far behind.
- **Moss:** hangs and swings.
- **Fireflies:** wander and glow in turn.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop, one slow round through the trees. The camera floats backward in front of the snout, sees the jaws open at 10 seconds and comes level with a gold eye at 13. It visits the turtle from 24 to 32, follows the ridged tail at 36, rises above the parting duckweed at 48, and drops back in front of the snout for the end.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 6.1, 0.42, 3.8 | Over the alligator | Both eyes | 44° |
| 7 s | 2.99, 0.3, 6.24 | Head at the water line | Both eyes | 36° |
| 13 s | -0.55, 0.43, 6.26 | Right eye | Right eye | 27° |
| 18.5 s | -3.05, 0.56, 4.67 | Right eye | Right eye | 34° |
| 24 s | -4.07, 0.59, 3.54 | Turtle | Face of the turtle | 30° |
| 30 s | -5.68, 0.52, 0.93 | Turtle | Face of the turtle | 24° |
| 36 s | -4.57, 1.36, -0.42 | Tail | Back plates | 44° |
| 42 s | -7.21, 1.49, -1.16 | Back plates | Tail | 46° |
| 48.5 s | -1.05, 3.71, -4.73 | Middle of the body | Middle of the body | 50° |
| 54.5 s | 7.12, 1.15, -5.31 | Head at the water line | Both eyes | 42° |
| 60 s | 7.8, 0.3, -0.85 | Head at the water line | Both eyes | 38° |
| 66 s | Back to the start | Over the alligator | Both eyes | 44° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun (3 s), turtle (10 s), hanging moss (20.6 s), right eye (33.3 s), duckweed (39 s), cypresses (51.5 s), the sun (62.4 s). The head turns first and focus follows about a third of a second later.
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
