# Giraffes at sunrise: scene and camera

A tall yarn giraffe stretches into an umbrella acacia and chews while her calf looks up at her and flicks its ears. Golden yarn grass sways around them. The sun is your logo in stitched yarn, a white face with a black edge and two tall oval eyes, and the whole sky is brush strokes that keep being painted.

![Preview](giraffes-at-sunrise-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Mother | At 0, 0, 0, facing right, about 4.7 tall. 10,265 stitches and 714 loose strands. Cream coat, chestnut patches, short tufted horns, dark tail tip. A few leaves in her mouth |
| Calf | At -2.7, 0, 1.9, turned slightly toward the camera, about 2 tall. 4,708 stitches and 714 loose strands |
| Main acacia | At 3.7, 0, -1.5, about 6 tall. Six branches, 30 leaf cushions, with a gap left in front of the mother's face |
| Far acacias | Three, at (-17, -26), (14, -34) and (-34, -44) in x and z, in bigger stitches |
| Leaves | About 12,400 short yarn strands on the main acacia |
| Ground | 12,430 stitches in rings, 95 units in every direction, flat in the middle and rising to low hills |
| Grass | 13,000 yarn blades, densest near the camera and the giraffes |
| Sun | At -11, 19, -74, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 3 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

| Part | Colours |
| --- | --- |
| Coat | Cream `#f4e2bd` `#efd9b0` `#f8e9ca`, chestnut `#734829` `#80522f` `#694025` `#8b5c39`, dark `#2a1812` `#35201a` `#3b2419` |
| Muzzle and ears | Tan `#b98d6a` `#a97d5c` `#c49a76`, pink `#d9a68c` `#cf9a82` |
| Acacia | Bark `#8f6d52` `#9c7a5c` `#7f5f47`, leaves `#6f8f3a` `#5d7d31` `#86a348` `#4d6b2a` `#9ab356` |
| Grass and ground | Gold `#e6bb62` `#d7a648` `#f0cf84` `#c69743` `#f6dfa2`, earth `#d6a862` `#cb9a55` `#e0b571` `#bf8d4b` |
| Sky | Orange and peach at the horizon, pale rose above it, then soft blue, then deeper blue overhead. Gold around the sun |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd2a0`, intensity 3.4, from behind on the left, the side the sun is on |
| Shadows | 2048 px map in a 16 by 14 unit box around the giraffes, soft edges |
| Front fill | Directional, `#ffe3c8`, intensity 1.5, no shadow |
| Sky and ground light | Hemisphere, blue `#a9c8f0` above and orange `#d99a5c` below, intensity 1.7 |
| Fog | Peach `#f7c9a0`, from 14 to 95 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Mother:** chews mostly sideways, swings her tail, flicks an ear now and then, and her neck and head drift slightly.
- **Calf:** looks around with its head raised, with quicker and wider ear flicks.
- **Grass and leaves:** bend from the root in a slow wave with a small shiver on top.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 60 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.7, 0.42, 6.4, low in the grass | Both giraffes | Grass close by | 36° |
| 5 s | -0.6, 0.55, 5.6 | Mother's chest | Mother's chest | 36° |
| 11 s | 1.2, 2.3, 4.4, rising | Mother's neck | Mother's neck | 34° |
| 17 s | 2.9, 4.35, 2.7 | Mother's face | Mother's face | 32° |
| 26 s | 3.4, 4.6, 1.8, closest | Mother's face | Mother's face | 30° |
| 32 s | -1, 1.9, 4.7 | Calf | Calf | 30° |
| 38 s | -1.6, 1.5, 5.4 | Calf | Mother's face | 34° |
| 45 s | -1.3, 1.7, 14, wide | Everything | Sun | 39° |
| 53 s | 0.9, 1.5, 13.5 | Everything | Mother's chest | 39° |
| 60 s | Back to the start | | | 36° |

- **Motion tracking:** faces are followed live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** ten quick glances, at the calf, the leaves, the far trees, the sun and her face. The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again from its nearest shot with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
