# Meerkats on lookout: scene and camera

Six yarn meerkats stand upright round their burrow in short dry grass, propped on their long hind feet and thin tails. They have sandy fur with darker bars across the back, dark eye patches, small round ears and black claws. Each one scans the horizon at its own pace, breathing and shifting its weight. Every 12 seconds all six heads snap the same way together, and the pup, which has popped out of the hole to look round, ducks back in. The burrow is a mound of stitches pulled up into a rim and down into a dark shaft. The early sky is pale lemon and light blue.

![Preview](meerkats-on-lookout-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Six meerkats | In a ring round the burrow from x -3.05 to 3.2, sizes .93 to 1.08, about 1.4 tall. 8,542 stitches, 2,300 hairs and 16 joints each |
| Pup | The same model at .56, in the hole |
| Burrow | A ring-shaped mound .34 high round a hole .72 wide and 1.3 deep. 704 stitches line the shaft, 70 small roots hang in it |
| Sand | 19,263 stitches, very small near the burrow |
| Grass and stones | About 10,200 blades of dry grass and 90 small stones |
| Trees | Five low flat trees 27 to 46 units away |
| Sun | At -24, 13, -74, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#c9a878` `#d5b586` `#bd9a6a` `#ccad7e` |
| Belly and face | `#efe2c4` `#e6d6b4` `#f5ebd2` |
| Back stripes | `#8a6a48` `#9a7853` |
| Eye patches and tail tip | `#3a281d` `#45301f` `#2f2018` |
| Nose | `#2a1a14` |
| Claws | `#3b2c22` |
| Eyes | `#4a2c18` |
| Warm belly | `#e2c2a6` |
| Sand | `#d9b47c` `#cfa76d` `#e2c08c` `#c69c62` `#dcb886` |
| Damp sand | `#8f6a45` `#7f5c3a` `#9c774f` |
| Inside the hole | `#2a1c14` `#1f140e` |
| Dry grass | `#e6cb88` `#d9ba72` `#f0dca4` `#cbaa61` |
| Stones | `#c9b79f` `#bba88e` `#d8c9b3` |
| Tree bark and roots | `#8a7259` `#78614b` |
| Tree leaves | `#93995a` `#82894c` `#a5a968` |
| Sky, horizon to overhead | `#fff2b8` `#fbf0c0` `#dcecdc` `#a6d6ee` `#74b8e6` |
| Round the sun | `#fffbd6` `#ffee9e` |
| Odd strokes | `#ffffff` `#bfe3f2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0c4`, intensity 3.4, from (-5, 6, -4), 2048 px soft shadows in a 9.2 unit box |
| Fill | Directional, `#fff4e4`, intensity 2, from (3, 3, 8), no shadow |
| Sky and ground light | Hemisphere, `#cfe8f5` above and `#c9a56a` below, intensity 1.8 |
| Fog | `#f1e7c4`, from 9 to 70 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **On watch:** each meerkat looks somewhere new every second or two, in quick turns with pauses between.
- **The snap:** at 8 seconds of every 12, all heads turn the same way within a sixth of a second.
- **Stretch:** they rise a little taller at that moment, and one gives a short bark.
- **Pup:** peeks at 1.2 seconds, comes up at 2.7, and drops out of sight at the snap.
- **Small things:** tails shift, paws rub together, ears flick, bellies breathe.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -4.4, 1.4, 2.05 | First meerkat | First meerkat | 34° |
| 6 s | -3, 1.42, 2.3 | Second meerkat | First meerkat | 33° |
| 12 s | -1.5, 1.4, 2.2 | Third meerkat | Third meerkat | 32° |
| 18 s | -0.35, 1.1, 1.75 | Pup | Pup | 34° |
| 27 s | 0.1, 0.98, 1.55 | Pup | Pup | 32° |
| 34 s | 1.5, 1.4, 2.1 | Fourth meerkat | Fourth meerkat | 33° |
| 41 s | 3.1, 1.45, 2.3 | Fifth meerkat | Fifth meerkat | 33° |
| 48 s | 4.9, 1.3, 2.7 | The whole group | Sixth meerkat | 38° |
| 56 s | 1.2, 0.5, 5.7 | The whole group | The whole group | 40° |
| 64 s | -2.4, 0.45, 5.2 | The whole group | Pup | 40° |
| 72 s | -4.4, 1.4, 2.05 | First meerkat | First meerkat | 34° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 10 quick glances (Sun, Third meerkat, Far trees, Burrow, Sixth meerkat, Pup, Second meerkat). The head turns first and focus follows about a third of a second later.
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
