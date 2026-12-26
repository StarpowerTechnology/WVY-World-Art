# Caracal leaping for a bird: scene and camera

A yarn caracal hunts in a dry rocky valley at first light. It has a plain copper coat, a white chin, black lines on its forehead and face, gold eyes, and tall black ears that end in long tassels. It crouches low in the dry grass, eyes on a sandgrouse pecking at the ground, and wiggles its hips. Then it springs straight up, body stretched, toes spread and claws out, as the bird bursts away between its paws and beats off safely over the valley. The cat turns over in the air, lands softly front feet first, and watches the bird go until it is a speck. Then it walks round through the grass and settles down again as another sandgrouse glides in. Thorn bushes, banded tan boulders and stepped cliffs stand around it. The sky is gold, pink and pale blue.

![Preview](caracal-leaping-for-a-bird-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Caracal | At 0, 0, 0 facing right. About .75 at the back and 1.1 to the tassels. 10,223 stitches, 8,600 hairs and 42 joints, with every toe and claw of the front paws on a joint of its own |
| Sandgrouse | At 1.06, 0, .06. 2,191 stitches, 164 long feathers and 330 short ones, 9 joints |
| Valley | 47,892 stitches: flat stony ground that climbs in three steps to cliffs 11 high, with bands of colour |
| Boulders | 17, with 20,430 stitches |
| Thorn bushes | 12, with 1,260 pieces of cord, 3,780 blades for thorns and 3,600 small leaves |
| Dry grass | 130 clumps, 7,300 blades |
| Pebbles | 620 |
| Dust | 26 soft puffs, half at the jump and half at the landing |
| Sun | At 31, 19, -67, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Coat | `#c4713a` `#d07f45` `#b9652f` `#da8d54` |
| Back | `#a6572a` `#994e24` |
| Inside of the legs | `#e6b684` `#eec79a` |
| White fur | `#fff8ec` `#f7ecda` `#fffdf6` |
| Black marks and tassels | `#1a1414` `#251c1b` |
| Backs of the ears | `#5a4d4a` `#6d5f5b` `#3a302f` |
| Nose | `#9c5a4a` `#8a4c3e` |
| Paw pads | `#4a302a` `#583a32` |
| Eyes | `#b9a24a` `#c7b158` `#a89040` |
| Inside the ears | `#e6b79c` `#d9a68a` |
| Claws | `#f3ead8` |
| Bird, sand colour | `#d8a965` `#e4ba7a` `#c99852` |
| Bird, brown bars | `#7a4e28` `#8c5c32` |
| Bird, black | `#231815` `#2e201b` |
| Bird, olive | `#b39a52` `#c4ab62` |
| Bird, white | `#fff6e2` `#f6e8c8` |
| Beak and feet | `#7d7a78` `#6a6766` |
| Bird, throat | `#e8963a` `#f2a548` |
| Ground | `#d9b283` `#cfa674` `#e4c094` `#c69a68` |
| Pale ground | `#efd2a8` `#f5ddb8` |
| Boulders | `#d3a878` `#c49766` `#e2bb8c` `#b98a5a` |
| Dark stone | `#a37548` `#946a40` |
| Dry grass | `#ecd18a` `#dfbe72` `#f7e3a6` `#cfab62` |
| Bush twigs | `#7a5c44` `#8d6c50` `#6a4e39` |
| Thorns | `#f6e6c6` |
| Small leaves | `#9aa862` `#86965a` `#b0bb78` |
| Sky, horizon to overhead | `#ffd56c` `#ffc07a` `#f7a9b4` `#c9c9ea` `#9fcdf0` |
| Round the sun | `#fff6cc` `#ffe08a` |
| Odd strokes | `#fff0c8` `#f9b6c6` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe6b8`, intensity 4.2, from (4, 5, -1.2), 2048 px soft shadows in a 12 unit box |
| Fill | Directional, `#ffe4dc`, intensity 1.55, from (-2.5, 3, 7), no shadow |
| Sky and ground light | Hemisphere, `#cfdcf6` above and `#b98556` below, intensity 1.55 |
| Fog | `#f0c6a2`, from 14 to 92 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **The stalk:** low in the grass, eyes on the bird, hips wiggling from 2.5 seconds.
- **The leap:** at 4.7 seconds. It rises 1.12 units with its paws spread, twists after the bird, and lands softly on its front feet.
- **Slow motion:** from 5.2 to 8.5 seconds time runs at about a twelfth of its speed, and the camera goes once round the cat.
- **The bird:** bursts up, beats away over the cliffs and is safe. Another one glides in for the next round.
- **After:** the cat watches it go, strolls in a circle back to its place and lies down again. A round lasts 24 seconds, and three rounds with different cameras make the film.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.75, 0.3, 1.55 | Cat and bird | Its face | 38° |
| 2.7 s | -1.25, 0.42, 1.35 | Hips | Hips | 38° |
| 4.3 s | circles the leap | The caracal | Its face | 44° |
| 9.3 s | circles the leap | The leap | The leap | 46° |
| 11.2 s | 1.5, 0.62, 1.15 | Its face | Its face | 34° |
| 12.7 s | 1.4, 0.66, 0.98 | Its face | Its face | 32° |
| 14.6 s | -1.25, 1, 1.15 | Its face | The bird | 44° |
| 16.8 s | 0.75, 0.45, 1.75 (rides with the animal) | The caracal | Its face | 38° |
| 20 s | 1.3, 0.35, 1.55 (rides with the animal) | The caracal | Its face | 38° |
| 22.6 s | -0.75, 0.42, 1.05 | The bird | The bird | 40° |
| 25.2 s | 1.55, 0.34, 0.62 | Its face | Its face | 34° |
| 28.3 s | circles the leap | The caracal | Its face | 44° |
| 33.3 s | circles the leap | The leap | The leap | 46° |
| 36 s | 1.35, 0.75, 0.75 | Its face | Its face | 30° |
| 39.5 s | -1.1, 0.35, 1.5 (rides with the animal) | The caracal | The caracal | 40° |
| 44 s | 1.6, 0.3, 1.1 (rides with the animal) | The caracal | Its face | 38° |
| 46.6 s | 2.2, 0.3, 1.25 | Cat and bird | The bird | 36° |
| 49.6 s | -0.7, 0.28, 1.35 | Its face | Its face | 36° |
| 52.3 s | circles the leap | The caracal | Its face | 44° |
| 57.3 s | circles the leap | The leap | The leap | 46° |
| 59.8 s | -0.9, 0.8, 1.6 | The caracal | The bird | 44° |
| 62.6 s | 1.5, 0.6, 0.7 | Its face | Its face | 30° |
| 67.5 s | 0.4, 0.5, 2.2 (rides with the animal) | The caracal | Its face | 40° |
| 72 s | 1.75, 0.3, 1.55 | Cat and bird | Its face | 38° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (The bird, Sun, Far cliffs, Thorn bush). The head turns first and focus follows about a third of a second later.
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
