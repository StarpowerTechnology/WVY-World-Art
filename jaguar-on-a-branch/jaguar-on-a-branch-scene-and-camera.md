# Jaguar on a branch: scene and camera

A yarn jaguar rests along a thick mossy branch at night. The golden coat carries black rosettes with small dots inside. One front leg and the tail hang down, the tail swings slowly from its fold over the branch, and the ribs rise and fall. Half a minute in, the heavy lids open and the eyes shine green in the moonlight. Orchids and red bromeliads grow on the branch, hanging moss trails under it, and dark trees stand layer behind layer. The sky is brush strokes in deep blue and emerald, and the moon is stitched from white yarn with a black outline.

![Preview](jaguar-on-a-branch-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Jaguar | Lies belly down on the branch at height 4.6, nose toward +x, about 1.6 long without the tail. 38,146 stitches in two sizes, finer on the face |
| Branch | About 11 long and 0.45 thick, mossy above and bark brown below, with four side boughs, 5,200 moss tufts and 420 hanging threads |
| Orchids | Seven sprays in violet, ivory, lilac and rose |
| Bromeliads | Six rosettes with red or pink hearts |
| Ferns | Six clumps growing out of the branch |
| Trees | Four mossy trunks close by, 24 rounder trees behind them and 26 bushes. A gap is left for the moon |
| Vines and leaves | Six leafy vines and five plants with broad leaves in the middle distance |
| Moon | At -13, 21, -74, enlarged 6.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 5.3 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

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
| Bromeliad red | `#d2332f` `#e4503a` `#b8252c` |
| Bromeliad pink | `#e05a8a` `#f07fa6` `#d1477a` |
| Golden coat | `#dc9a35` `#d08d2c` `#e5a843` `#c98529` |
| Rosette centres | `#b9711f` `#ad681b` `#c27a28` |
| Pale gold | `#f3d9a2` `#eccd90` `#f8e3b6` |
| White | `#fdf5e4` `#f6ead2` |
| Rosettes | `#15100e` `#1d1512` `#0f0b0a` |
| Nose | `#b8705f` `#a9604f` |
| Branch moss | `#6f9a35` `#83ad42` `#5b8430` `#97bd50` |
| Violet orchid | `#c05ad0` `#d57ae0` `#a948bd` |
| Ivory orchid | `#fff6ec` `#fbeede` `#ffffff` |
| Orchid lips | `#a01850` `#c02a66` |
| Lilac orchid | `#b9a0f2` `#cfbcfa` |
| Sky, horizon to top | `#0b4a3c` `#0c5648` `#0c3d58` `#101f62` `#070c36` |
| Around the moon | `#38a88a` `#1f6c94` |
| Accent strokes | `#22876a` `#1b3180` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#c4dcff`, intensity 4.6, from -5, 9, 1.5, with soft 2048 px shadows |
| Fill light | Directional, `#ffd9a0`, intensity 0.62, from 5, 2, 9, no shadow |
| Sky and ground light | Hemisphere, `#5a7fd8` above and `#123c30` below, intensity 1.35 |
| Fog | `#0c2f3c`, from 7 to 40 units. The moon and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Breath:** one breath every 4.6 seconds; the ribs widen and rise, and the head rides on them
- **Tail:** ten bones hang from the fold over the branch and swing like a slow rope, with the tip curling last
- **Eyes:** shut until 30.5 seconds, wide open by 32.6, two blinks, shut again by 52.5. The green glow follows the lids
- **Head and ears:** the head turns to the viewer as it wakes; ears flick now and then
- **Hanging paw:** drifts a little, elbow first and paw last
- **Sky:** strokes circle the moon and run sideways further away

## Film

It travels along the branch from the tail to the face: the swinging tail tip, the fold over the branch, the ribs, the shoulder, and then the sleeping face just before the eyes open. It holds there for a quarter of a minute, then backs away to show the whole branch with the moon behind. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | The jaguar, plus -1.75, -0.62, 1.75 | The tail tip | The tail tip | 34° |
| 6 s | The jaguar, plus -1.55, -0.1, 1.6 | The tail’s fold over the branch | The tail’s fold over the branch | 34° |
| 13 s | The jaguar, plus -0.75, 0.55, 1.7 | The ribs | The ribs | 32° |
| 20 s | The jaguar, plus 0.35, 0.35, 1.75 | The shoulder | The shoulder | 32° |
| 27 s | The jaguar, plus 1.55, 0.42, 1.45 | The eyes | The eyes | 27° |
| 33.5 s | The jaguar, plus 1.75, 0.44, 1.12 | The eyes | The eyes | 25° |
| 40 s | The jaguar, plus 1.95, 0.5, 0.95 | The eyes | The eyes | 27° |
| 48 s | The jaguar, plus 0.7, 0.35, 4.6 | The jaguar and the moon | The eyes | 37° |
| 54 s | The jaguar, plus -0.9, 0.05, 4 | The jaguar and the moon | The tail’s fold over the branch | 37° |
| 60 s | The jaguar, plus -1.75, -0.62, 1.75 | The tail tip | The tail tip | 34° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the bromeliad, the tail tip, the shoulder, the hanging paw, the orchids, the moon, the eyes. The head turns first and focus follows about a third of a second later.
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
