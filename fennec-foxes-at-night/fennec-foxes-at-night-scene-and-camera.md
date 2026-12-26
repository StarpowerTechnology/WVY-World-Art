# Fennec foxes at night: scene and camera

Two yarn fennec foxes play outside their den in the Sahara. They have small cream bodies, black shining eyes and huge ears lined with long white hairs, and their tails end in black. One bows with its chest on the sand and its rear in the air, wiggles, then pounces with a high arc. It misses and lands nose first in the sand. The other has already jumped clear, and gallops a ring and a half around it. Then they swap ends and play it back. Their ears turn on their own to small sounds. Around them are smooth blue dunes with fine wind ripples, dry grass, thorny shrubs with pale flowers, and the den, a dark round hole under a little rise. The sky is indigo, teal and pale violet.

![Preview](fennec-foxes-at-night-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Two fennec foxes | One pounces from side to side at the middle, one runs a ring 1.4 wide around it. About .75 at the back, 1.2 with the ears. 10,722 stitches, about 8,000 hairs and 27 joints each |
| Dunes | 32,967 stitches in blues: ripples near the foxes, smooth dunes behind |
| Den | A small rise at -2.55, -1.75 with an arched door .72 wide |
| Dry grass | 97 clumps, 3,875 blades in all |
| Thorny shrubs | Five, with small pale flowers |
| Small stones | 110 |
| Thrown sand | 420 grains and 9 soft puffs |
| Moon | At 5, 17, -78, scaled 10.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#efd9b0` `#f5e4c2` `#e8cfa2` `#f8ebd0` |
| Back | `#d3a974` `#c99c66` `#ddb888` |
| White fur | `#fffaf0` `#f7f0e2` |
| Nose and tail tip | `#1b1518` `#262024` |
| Inside ears | `#e2ae9c` `#d79c8a` |
| Face marks | `#a9794c` `#9a6c42` |
| Eyes | `#2a1712` |
| Claws | `#4a3a34` |
| Sand | `#6f82cc` `#6579c4` `#7a8dd6` `#5d70ba` |
| Light sand | `#9aabec` `#8b9de2` |
| Shaded sand | `#5262ac` `#4a59a0` |
| Inside the den | `#0e1030` `#0a0b24` |
| Edge of the den | `#3c4888` `#465398` |
| Dry grass | `#9fb7b2` `#86a2a6` `#b5cbbb` `#7391a0` |
| Shrub twigs | `#5a5470` `#6a6480` |
| Night flowers | `#efe6ff` `#d9ccff` |
| Flower hearts | `#ffe79a` |
| Sky, horizon to overhead | `#cdb6f0` `#8f9fdc` `#2f86a0` `#33409c` `#241c6c` |
| Round the moon | `#efe6ff` `#b4d3ee` |
| Odd strokes | `#c9b0f4` `#4b47b8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#dfe6ff`, intensity 5.2, from (1.2, 5, -6.5), 2048 px soft shadows in a 12 unit box |
| Fill | Directional, `#c4ccff`, intensity 2.1, from (-3, 3.2, 7), no shadow |
| Sky and ground light | Hemisphere, `#93a6f0` above and `#4a56a0` below, intensity 1.5 |
| Fog | `#7d88cf`, from 16 to 88 units. The moon and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **The game:** a 12 second round. Bow and wiggle, pounce at 4.25 seconds, miss, dig the nose in the sand, shake.
- **The runner:** hops aside and runs one and a half rings around the other.
- **Swap:** then they change ends and play it again as a mirror image, so the loop is 24 seconds.
- **Ears:** each ear turns by itself to small sounds, and both lie flat in a run or a leap.
- **Tails:** wag in the bow and stream in the run.
- **Sky:** strokes circle the moon and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.95, 0.24, 3.8 | Both foxes | The pouncer's face | 38° |
| 7 s | -0.4, 0.2, 3.6 | Both foxes | Both foxes | 42° |
| 13.5 s | 1.1, 0.3, 2.05 | The pouncer's face | The pouncer's face | 34° |
| 16.4 s | 0.45, 0.2, 2.75 | Both foxes | The pouncer | 40° |
| 21 s | 0.7, 0.22, 3.5 | Both foxes | Both foxes | 40° |
| 26.5 s | -1.2, 0.42, 1.85 | The pouncer's face | The pouncer's face | 30° |
| 31 s | -0.8, 0.24, 3.3 | Both foxes | Both foxes | 42° |
| 36 s | 2.35, 0.45, 1.45 | The runner's face | The runner's face | 30° |
| 40.3 s | 0.55, 0.2, 3.2 | Both foxes | The pouncer | 42° |
| 45 s | 0.3, 0.18, 4.6 | Both foxes | Both foxes | 40° |
| 51 s | 0.2, 0.24, 3.5 | The place of the game | Both foxes | 42° |
| 58 s | -1.5, 0.26, 3.1 | Both foxes | Both foxes | 42° |
| 65 s | -0.75, 0.2, 3.7 | Both foxes | The pouncer | 42° |
| 72 s | -0.95, 0.24, 3.8 | Both foxes | The pouncer's face | 38° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (The runner's face, Den, Moon, Far dunes, The pouncer's face). The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, footsteps while the camera travels, and small eye movements that jump and then rest.
- **Depth of field:** 43 samples per pixel from true depth, with a limit so the blur never gets too strong.
- **Phones:** tall screens get a wider lens by themselves.

## Free camera

| Input | Action |
| --- | --- |
| Click and drag | Look around, never inverted |
| Hover | Focus moves smoothly to whatever is under the pointer, even while the film plays. Open sky focuses far away |
| Scroll, or pinch on a trackpad | Zoom from 17 mm to 340 mm telephoto; the camera stays where it is |
| Shift + scroll | Aperture from f/1.2 to f/22 |
| W A S D or arrows, Q, E | Move, down, up; hold Shift to go faster |
| Touch | Tap to focus, drag to look, pinch to zoom, two fingers to move |

After 3 seconds without input, or when the mouse leaves the window, the film takes over again from its nearest shot with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
