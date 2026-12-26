# Pika gathering flowers: scene and camera

A small round yarn pika with gray-brown fur, big round pale-edged ears and no tail to be seen gathers flowers among gray boulders in late summer. It nips purple and yellow daisies until a bunch sticks out on both sides of its mouth like a mustache, hops home from stone to stone, tucks the flowers into a hay pile kept dry under a big slab, pats it down, gives two sharp calls and runs off for more. Grass is turning gold and rust, orange lichen grows on the stones, seeds drift, and pale peaks stand behind. The sun is stitched yarn. The sky is brush strokes in light blue, cream and pink.

![Preview](pika-gathering-flowers-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Pika | About 0.6 long. It starts in the flower patch at -5, 0, 1.3 and carries flowers to 4.2, 0, -1.2 |
| Stepping stones | Eight gray boulders with flat tops between the patch and the pile, up to 1 unit high |
| Hay pile | At 5.05, 0, -1.6: 2,600 dry stalks and 120 flower heads under a wide slab |
| Boulders | Up to 92 more, with cracks and orange lichen |
| Flowers | Up to 760 plants, purple with yellow middles and yellow with brown middles, thickest in the patch |
| Grass | 33,000 blades in gold, green and rust |
| Background | Small firs, 26 pale mountains, drifting seeds and thin cloud |
| Sun | At 50, 21, -30, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 7.9 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Brown | `#8f7f6e` `#9e8d7a` `#7f7060` `#ab9a86` |
| Rust | `#b58a5e` `#a67c52` `#c49a6c` |
| Gray | `#8a8780` `#7a7872` `#99968e` |
| Pale | `#ece3d2` `#e0d5c2` `#f6eee0` |
| Dark | `#4a403a` `#3e3531` `#57493f` |
| Nose | `#2a2222` `#352a29` |
| Inner | `#d9b8a8` `#cba698` |
| Tongue | `#d97f88` |
| Paw | `#d8cab4` `#cbbba4` |
| Claw | `#3a3230` `#463c39` |
| Stone | `#a3a2a4` `#929195` `#b4b2b3` `#84848a` |
| Stone w | `#b5aca2` `#a49a90` |
| Crack | `#5c5a60` `#4f4d54` |
| Lich | `#d99a3e` `#c4b04c` `#a6b478` |
| Moss | `#8a9c4c` `#9cb058` |
| Gold g | `#d6bc62` `#c6a94e` `#e6d082` `#b89c46` |
| Green g | `#92a650` `#a4b860` `#80944a` |
| Rust l | `#c86a3e` `#b8552f` `#d88650` |
| Earth | `#a99068` `#98805a` `#b8a078` |
| Purp | `#8a5ad6` `#9a6ce4` `#7a4cc4` `#a87cec` |
| Yell | `#ffd23e` `#ffc42a` `#ffe066` |
| Disc y | `#f2b32c` `#e6a020` |
| Disc b | `#b8741e` `#a5641a` |
| Stem | `#7f9a4c` `#92ac58` |
| Hay | `#d8c47c` `#c8b268` `#e6d694` `#b8a45c` `#a8b070` |
| Fade | `#a884b8` `#c9a24e` `#9878a8` |
| Rock a | `#9a9cb0` `#8a8ca2` `#aaacc0` |
| Snow | `#ffffff` `#f6f2fa` `#eceaf6` |
| Pine | `#5c8068` `#4e7058` |
| Sky, horizon to top | `#ffd0d8` `#fff3de` `#a9d2f4` `#fbe6e6` `#86bdf0` |
| Around the sun | `#fffaf0` `#ffc9cf` |
| Accent strokes | `#f7b4c4` `#cfe6fb` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffedd2`, intensity 3.5, from 4, 9, 7, with soft 2048 px shadows |
| Fill light | Directional, `#d4e2ff`, intensity 2, from -7, 3, 4, no shadow |
| Sky and ground light | Hemisphere, `#eef0ff` above and `#a09a78` below, intensity 2.1 |
| Fog | `#e2dfe8`, from 16 to 95 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Gathering:** three nips at 1.3, 3.1 and 4.9 seconds. After each one another bunch sticks out of its mouth
- **Hopping:** nine hops home from 7 to 24.6 seconds and nine back from 37 to 50, with a crouch before each jump, a landing and two or three rests
- **Hay pile:** it pushes the flowers in three times, lets go at 28.3 seconds and pats the pile with its nose and paws
- **Call:** it turns round and calls twice, at 34 and 35 seconds
- **Small things:** ears flick, eyes blink, seeds float past and petals fall when it nips

## Film

Watches it fill its mouth at flower height, then follows from just behind as it hops over the rocks, swings round to its face, waits at the hay pile while it tucks the flowers in, and follows it out again. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -6, 0.44, 2.75 | Pika’s face | Pika’s face | 30° |
| 6.2 s | -6.15, 0.5, 2.6 | Pika’s face | Flowers in its mouth | 32° |
| 9.2 s | -1.85, 0.6, 0.4 | The way ahead of the pika | Pika | 44° |
| 14.5 s | -1.7, 0.55, -0.6 | The way ahead of the pika | Pika | 42° |
| 18 s | 0.9, 0.42, 1.35 | Pika | Pika’s face | 36° |
| 22 s | -1.6, 0.62, 0.8 | The way ahead of the pika | Pika | 44° |
| 25.6 s | 4.5, 0.5, 0.3 | Hay pile | Pika’s face | 38° |
| 31.4 s | 4.75, 0.55, 0.25 | Hay pile | Flowers in its mouth | 36° |
| 33.4 s | 3.6, 0.6, 0 | Pika’s face | Pika’s face | 32° |
| 36.4 s | 3.5, 0.66, 0.05 | Pika’s face | Pika’s face | 34° |
| 39.4 s | -1.8, 0.6, 0.4 | The way ahead of the pika | Pika | 44° |
| 45 s | -1.7, 0.55, -0.5 | The way ahead of the pika | Pika | 44° |
| 48.6 s | -1.6, 0.7, 0.7 | The way ahead of the pika | Pika | 44° |
| 52.5 s | -6.4, 0.55, 2.5 | Flower patch | Pika’s face | 34° |
| 60 s | -6, 0.44, 2.75 | Pika’s face | Pika’s face | 30° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the flower patch, the sun, the slab over the pile, the mountains. The head turns first and focus follows about a third of a second later.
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
