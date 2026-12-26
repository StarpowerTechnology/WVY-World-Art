# Orangutan in the canopy: scene and camera

An orangutan mother in yarn swings through the treetops with her baby holding on. She has long shaggy copper hair, very long arms and a soft gray face. Each hand reaches, grabs a vine and pulls, and her body swings like a pendulum between grips. The camera keeps pace at her height. After 25 vines she sits down on a branch, picks a purple fig, peels it in five strips and eats it while the baby watches. Fig trees with gray trunks and purple fruit fill the canopy. The sky is brush strokes in saffron, peach and pale green, and the sun is stitched from white yarn with a black outline.

![Preview](orangutan-in-the-canopy-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Mother | Swings at about height 7, facing right, about 1.1 from seat to crown, with arms 1.2 long. 19,590 stitches and 9,219 long hairs |
| Baby | Rides on her right side, a little more than half her size in the head. 4,880 stitches and 3,550 hairs |
| Vines | 25, one every 1.92 units, each hanging from 5.2 above the grip |
| Fig | One fruit that is picked, peeled and eaten; its skin opens in five strips |
| Resting branch | A mossy bough across her path, the same one at the start and the end |
| Fig trees | Nine gray trunks with leafy sprays and bunches of fruit, about 20 round trees and 176 treetops, repeated every 48 units |
| Mist | Thin and golden between the trees |
| Sun | At -24, 27, -72, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 7.1 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Leaf green | `#3f7a2c` `#4d8f33` `#5fa53c` `#347026` |
| Light green | `#86b83c` `#9ac74a` `#78aa34` |
| Deep green | `#245c33` `#2d6b3a` `#1f5130` |
| Blue green | `#2f7a58` `#3a8a63` `#276a4d` |
| Moss | `#5f7f2e` `#6f9136` `#4f6f2a` `#7da03e` |
| Bark | `#6b5138` `#7b5e42` `#5b442f` `#83694c` |
| Stems | `#8aa04a` `#7a9040` |
| Ruby | `#d2332f` `#e4503a` `#b8252c` |
| Rose | `#e05a8a` `#f07fa6` `#d1477a` |
| Copper coat | `#b4521a` `#c7641f` `#a5471a` `#d87a2c` `#93400f` |
| Dark red hair | `#8c3c10` `#7c340e` `#9a4413` |
| Gray face | `#857b77` `#91867f` `#7a706d` |
| Pale gray face | `#b3a59a` `#c0b2a6` `#a89a90` |
| Hands and feet | `#6a605d` `#776c68` `#5e5552` |
| Baby’s coat | `#e08a3a` `#ec9a48` `#d67c2c` `#f0a85c` |
| Baby’s face | `#dcbfa8` `#e6cbb4` `#d2b39c` |
| Mouth and nostrils | `#2c2220` `#382b28` |
| Fig skin | `#6a2a86` `#7a3498` `#5a2274` `#8a44a8` |
| Fig flesh | `#d8405a` `#e4546a` `#c83450` `#f07a82` |
| Fig bark | `#9a8a78` `#a89884` `#877868` `#b4a48e` |
| Sky, horizon to top | `#f7a83c` `#fbc05e` `#fcd3a8` `#cfe8bd` `#9ed3ae` |
| Around the sun | `#fff0b4` `#f9b055` |
| Accent strokes | `#ffe0c4` `#bfe3c0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffeac0`, intensity 3.7, from -4, 7, 6, with soft 2048 px shadows |
| Fill light | Directional, `#ffe2c0`, intensity 1.4, from 5, 1, 7, no shadow |
| Sky and ground light | Hemisphere, `#e6f2dc` above and `#a98a55` below, intensity 2 |
| Fog | `#f4dca6`, from 15 to 52 units. The sun and the sky ignore it |
| Light through leaves | Soft patches that drift over everything in the shade of the trees |
| Mist | `#fdebc4`, reaching 46 units, thicker near the ground |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Swing:** one grip every 1.32 seconds for 33 seconds. The body hangs from the holding hand and speeds up at the bottom of each arc
- **Hands:** the free arm drops, swings through and reaches up for the next vine. The vine she leaves keeps swinging and slowly comes to rest
- **Hair:** streams back when she is fast and hangs straight when she sits
- **Sitting:** picks the fig at 37 seconds, peels a strip every 2.35 seconds from 42, eats from 55 to 61, then reaches for the first vine again
- **Baby:** holds on, looks around, and leans over to watch the peeling
- **Sky:** strokes circle the sun and run sideways further away

## Film

The camera travels beside her at the height of the swing, drifts closer, visits the baby, drops back for the wide canopy, and stops when she stops. Then it comes near for the fig and her face, and pulls away as she reaches for the next vine. The film is 64 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.1, 7.35, 5.6 | The mother in the frame | The mother | 38° |
| 7 s | 1.9, 7.2, 5 | The mother in the frame | The mother | 38° |
| 14 s | 3.3, 7.3, 3.9 | The mother | Her face | 37° |
| 21 s | 0.9, 7.5, 3.5 | The mother | The baby | 34° |
| 28 s | -1.6, 7.1, 5 | The mother in the frame | The mother | 40° |
| 33 s | 1, 7.3, 4.8 | The mother in the frame | The mother | 38° |
| 38 s | 1.7, 7.7, 3.1 | Her face | The fig | 36° |
| 44 s | 1.6, 7.62, 1.75 | The fig | The fig | 34° |
| 50 s | 1.45, 7.7, 1.6 | Her face | The fig | 33° |
| 56 s | 1.5, 7.66, 1.5 | Her face | Her face | 31° |
| 60.5 s | 1.1, 7.5, 2.8 | The mother | The baby | 36° |
| 64 s | 1.1, 7.35, 5.6 | The mother in the frame | The mother | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the vines ahead, the sun, her hand, the canopy below, the baby, her face. The head turns first and focus follows about a third of a second later.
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
