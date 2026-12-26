# Scorpion under the stars: scene and camera

A yarn scorpion walks over cracked desert earth at night, glowing blue-green the way real ones do under ultraviolet light. Its armour is stitched one plate at a time, with bright edges. Two pincers are held wide and open, eight legs with four joints each step in a wave from front to back, and the tail curls over its back with a dark sting whose tip bobs. Every foot stays planted where it lands and bends to reach uneven ground. It climbs over a round pebble, stops on top and raises both claws, opening and closing them, then walks on. Its glow lights the earth beneath it. The ground is split into curled plates with deep gaps, and small dry plants throw long shadows in the moonlight. The sky is dark violet and electric blue, with knots of white thread for stars.

![Preview](scorpion-under-the-stars-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Scorpion | At 0, 0, 0 facing right, about 1.1 long to the claws, tail curled over the back. 19,042 stitches, 420 fine hairs and 50 joints. Two small lamps travel with it |
| Cracked earth | A belt that wraps round, 149,572 stitches, the most of any scene. Plates about .46 wide with gaps .075 deep |
| Pebble | A flat stone .19 high in its path, one in each round, 12,060 stitches for all of them |
| Small stones | 484 |
| Dry plants | 136, some with seed heads and some tangled |
| Yarn stars | 325 knots of three crossed threads |
| Moon | At -52, 25, -54, scaled 8 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Glowing plates | `#19cfc0` `#22dccb` `#14bfc4` `#30e8c8` |
| Darker plates | `#1597c8` `#1a86bd` `#128fae` |
| Bright edges | `#8affdf` `#74f7e6` `#a6ffe8` |
| Claw and tail tips | `#0f5f8f` `#125480` |
| Eyes | `#05060f` `#0a0c1a` |
| Sensing hairs | `#9dffee` `#6ff0e8` |
| Earth plates | `#5a56a8` `#645fb4` `#4f4b9a` `#6f69c0` |
| Plate edges | `#8b88dc` `#7d7acf` |
| Cracks | `#171444` `#1d1950` `#120f38` |
| Pebbles | `#6d6ac2` `#5b58ae` `#8582d6` `#4c4898` |
| Dry stalks | `#8d8ad0` `#7673ba` `#a09de0` |
| Seed heads | `#b9b6f0` `#a4a1e2` |
| Sky, horizon to overhead | `#3f7dff` `#2f5cf2` `#3a35b8` `#33208a` `#1d1052` |
| Round the moon | `#cfe4ff` `#6fa4ff` |
| Odd strokes | `#5aa0ff` `#5b2fb0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#d6e2ff`, intensity 7, from (-3.6, 2.7, -3.7), 2048 px soft shadows in a 6.8 unit box |
| Fill | Directional, `#8fa2ff`, intensity 0.8, from (3, 2.4, 4), no shadow |
| Sky and ground light | Hemisphere, `#6f7cf0` above and `#3a2f7a` below, intensity 1.05 |
| Fog | `#33309c`, from 7 to 44 units. The moon and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** .17 units a second. Eight legs step in a wave, and each foot stays where it lands.
- **The pebble:** every 24 seconds it climbs a stone, stops on top from 10.4 to 16.6 seconds, raises both claws and moves on.
- **Tail:** curled over the back, the tip always bobbing.
- **Claws:** open slowly and snap shut quickly.
- **Light:** the glow on the ground travels with it.
- **Sky:** strokes circle the moon and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.75, 0.075, 1 | Whole scorpion | Eyes | 40° |
| 7 s | 1.55, 0.07, 0.9 | Whole scorpion | Eyes | 40° |
| 11.6 s | 1.42, 0.06, 0.72 | Both claws | Eyes | 46° |
| 16.5 s | 1.3, 0.06, 0.86 | Both claws | Eyes | 44° |
| 23 s | 0.55, 0.055, 1.35 | Body | Legs | 40° |
| 30 s | -0.05, 0.06, 1.12 | Legs | Legs | 40° |
| 35.4 s | 1.35, 0.06, 0.95 | Both claws | Left claw | 44° |
| 41 s | 1.15, 0.12, 0.95 | Both claws | Eyes | 36° |
| 47 s | 0.45, 0.42, 1.75 | Body | Body | 42° |
| 53.5 s | -0.05, 0.3, 1.15 | Tip of the tail | Tip of the tail | 36° |
| 60 s | 1.25, 0.05, 1.1 | Both claws | Eyes | 46° |
| 65 s | 2, 0.06, 1.35 | Whole scorpion | Eyes | 38° |
| 72 s | 1.75, 0.075, 1 | Whole scorpion | Eyes | 40° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (Moon, The pebble, Dry plants, Stars, Tip of the tail). The head turns first and focus follows about a third of a second later.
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
