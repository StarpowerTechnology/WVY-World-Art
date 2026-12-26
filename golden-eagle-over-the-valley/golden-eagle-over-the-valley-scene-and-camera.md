# Golden eagle over the valley: scene and camera

A yarn golden eagle soars over a deep mountain valley. It has dark brown wings with seven spread fingers at each tip, a golden hackle, a hooked bill and yellow feet folded under its tail. It rides in wide climbing circles, tilting into each turn, with its fingertip feathers bending and fluttering one by one, and now and then gives two slow flaps. Its shadow slides over the pine slopes and meadows and out across the lake at the bottom. Snowy peaks stand all round with thin mist at their feet. The sun is stitched yarn. The sky is brush strokes in amber, blue and soft violet.

![Preview](golden-eagle-over-the-valley-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Eagle | About 4 units across the wings. It circles between 1 and -6, some 15 to 25 units above the ground |
| Lake | At 10, -23, -8, about 26 by 16 units, with ripples and a mirror picture |
| Valley | Meadows by the water, pine slopes above, rock and grass higher up, a stream |
| Pines | Up to 1,900 from two patterns |
| Mountains | Seventeen peaks all round, up to 47 units high |
| Shadow | A soft dark shape laid over the ground and water below the eagle |
| Mist | 46 thin wisps at the foot of the slopes |
| Sun | At -31, 45, -45, enlarged 8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.5 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Brown | `#4a3324` `#57402d` `#3e2a1e` `#5f4632` |
| Dark | `#2e2019` `#38281f` `#281b15` |
| Gold | `#d99a3c` `#e8b050` `#c4832c` `#f0c068` |
| Tawny | `#8a6238` `#9c7244` `#77532f` |
| Pale | `#b99a72` `#a88860` `#c9ad84` |
| Bill | `#3a3a42` `#2e2e36` |
| Cere | `#f0c02c` `#e4b020` |
| Feet | `#eab92e` `#d8a624` |
| Claw | `#1c1a1e` `#262329` |
| Pine | `#3f6a4c` `#4a7a56` `#356042` `#588a60` |
| Glade | `#9ab05c` `#a8bd68` `#8aa250` `#b8c878` |
| Rock | `#8d8a9a` `#7d7a8c` `#9c99a8` `#706d80` |
| Warm r | `#a8907c` `#988070` |
| Snow | `#fdfbff` `#f1effb` `#f8f6ff` |
| Sand | `#d8c8a0` `#c8b68c` |
| Far pine | `#5a7f6c` `#678e78` `#4f7362` |
| Sky, horizon to top | `#ffcf86` `#f7e2c4` `#a9b4e6` `#7fa6e2` `#9a86d0` |
| Around the sun | `#fff2cf` `#ffc873` |
| Accent strokes | `#ffbd62` `#b49be4` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe6b8`, intensity 3.6, from -7, 9, -5, with soft 2048 px shadows |
| Fill light | Directional, `#cdd6ff`, intensity 2, from 5, 2, 8, no shadow |
| Sky and ground light | Hemisphere, `#dfe6ff` above and `#b89a78` below, intensity 2.1 |
| Fog | `#cdc8e2`, from 30 to 118 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Flight:** three climbing circles and a glide back, once a minute. The body leans into each turn
- **Flaps:** two slow beats at 2, 17, 28, 40 and 52 seconds
- **Fingers:** ten outer feathers on each side are moved one by one, so they spread, bend up and flutter
- **Shadow:** follows the ground and folds with the wings
- **Lake:** ripples and mirrors the mountains

## Film

Flies beside the wingtip, closes in on the head, then rises above the eagle to watch its shadow cross the pines and the lake. From 34 to 46 seconds it drops underneath, so the eagle passes against the sun with light coming through its feathers. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.05, 0.5, -3.3 | Eagle | Eagle | 40° |
| 6 s | 1.7, 0.32, -2.75 | Eagle’s face | Eagle’s face | 32° |
| 11 s | -1.2, 4.6, -1.4 | The valley below | Its shadow | 46° |
| 16 s | -1.6, 0.75, -2.6 | The air ahead | Left wingtip | 44° |
| 19 s | -3, 3.6, -1 | Between eagle and shadow | Eagle | 46° |
| 25.5 s | -1.2, 4.4, 1.2 | Between eagle and shadow | Its shadow | 48° |
| 31 s | 0.9, -1, 3.3 | Eagle | Eagle | 40° |
| 36 s | 4.3, 0.7, 0.3 | Eagle against the sun | Eagle | 46° |
| 43 s | 4.1, -0.6, 0.4 | Eagle against the sun | Eagle | 46° |
| 49.5 s | 2.7, -0.25, -1.5 | Eagle’s face | Eagle’s face | 32° |
| 55 s | 1.9, 0.9, -3 | Eagle | Eagle’s face | 38° |
| 60 s | 1.05, 0.5, -3.3 | Eagle | Eagle | 40° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the lake, the mountains, the its shadow, the sun, the right wingtip. The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
