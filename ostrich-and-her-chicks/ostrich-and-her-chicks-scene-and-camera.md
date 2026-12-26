# Ostrich and her chicks: scene and camera

A yarn ostrich with soft gray-brown plumes leads eight striped, fluffy chicks over red earth. Her long bare neck has five joints and sways as she walks, she looks back at the brood, and her big lashed eyes blink. Every chick has its own stripes, size and path, and steps by the ground it has covered. The last one falls behind every 12 seconds, then sprints with its wing stubs beating and little puffs of dust behind it. Thorn bushes and pale stones line the path. The sky is turquoise fading to cream.

![Preview](ostrich-and-her-chicks-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Mother ostrich | At 0, 0, 0 facing right, about 2.25 tall. 8,638 stitches, 2,310 plumes, 1,424 fine hairs, 18 joints |
| Eight chicks | Behind her in a loose group from x -.95 to -3.3. 2,586 stitches, 928 tufts of down and 13 joints each, all with different stripes |
| Red earth | A belt 90 long that wraps round, 31,479 stitches |
| Pale stones | 88 along the edges of the path and 60 further out |
| Thorn bushes | 26 bushes of 13 crooked twigs, with 4,056 pale thorns and 4,056 leaves |
| Dry grass | About 4,100 blades in small tufts |
| Far hills | Three low hills, 1,105 large stitches |
| Sun | At 46, 23, -60, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Body down | `#8d7c6b` `#9b8a78` `#7e6e5e` `#a8978a` |
| Plumes | `#8b7866` `#9d8a77` `#786655` `#b3a18e` |
| Light plumes | `#d8cbb8` `#e6dccb` `#c9baa5` |
| Thighs | `#cda592` `#d9b3a0` `#c09784` |
| Shins | `#b98f7c` `#a87f6d` |
| Beak | `#b9907a` `#a98068` |
| Neck | `#b7a595` `#c9b9a9` `#a59384` |
| Eyes | `#3b2216` |
| Lashes | `#241812` `#32231a` |
| Claws | `#5a463c` |
| Chick down | `#d9b982` `#cba871` `#e6cb9a` |
| Chick stripes | `#4a3222` `#5b3f2b` `#3a261a` |
| Chick belly | `#f0dcae` `#e6cf9c` |
| Chick legs and beaks | `#c79a72` `#b88a63` |
| Red earth | `#a8593f` `#b9694f` `#96493a` `#c47a5c` `#b06048` `#8f5040` |
| Pale stones | `#e3d3bd` `#d6c3aa` `#efe3d0` `#c9b59c` |
| Thorn twigs | `#7d6350` `#6b5342` `#8f7461` |
| Thorns | `#efe2cd` |
| Thorn leaves | `#8fa05c` `#7d8f4e` `#a3b06c` |
| Dry grass | `#dcb878` `#cda564` `#e9cd96` |
| Sky, horizon to overhead | `#f7e6bf` `#efe3c4` `#a9ded2` `#4fc4c8` `#1f9db5` |
| Round the sun | `#fff3cf` `#ffe2a6` |
| Odd strokes | `#ffffff` `#7fd6cf` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0d2`, intensity 3.4, from (5, 8, -4), 2048 px soft shadows in a 10 unit box |
| Fill | Directional, `#fff1e2`, intensity 1.9, from (-3, 3, 9), no shadow |
| Sky and ground light | Hemisphere, `#bfe9ee` above and `#c2764f` below, intensity 1.7 |
| Fog | `#ecd9b8`, from 13 to 78 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** the mother covers 1.75 units with each full stride, at 1.5 units a second.
- **Neck:** a wave runs up its joints, and the head stays almost still at the top.
- **Chicks:** take three or four quick steps for each of hers. Each step is timed by the ground it covers.
- **The late one:** every 12 seconds it stops to look at something, falls back 1.9 units, then sprints with its wings out and a trail of dust.
- **Plumes:** lift and settle with each step.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 72 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.3, 0.42, 2.45 | Mother | A chick | 42° |
| 8 s | -0.75, 0.4, 2.05 | Her neck | Mother's face | 42° |
| 15 s | 0.95, 0.36, 1.75 | Mother's face | Mother's face | 40° |
| 23 s | 1.55, 0.62, 1.25 | Mother's face | Mother's face | 36° |
| 30 s | 1.3, 0.4, 1.9 | The family | First chick | 42° |
| 37 s | -2.4, 0.36, 1.75 | All the chicks | A chick | 38° |
| 45 s | -4.1, 0.42, 1.9 | The late chick | The late chick | 38° |
| 52 s | -5.3, 0.5, 1.4 | The family | The late chick | 38° |
| 59 s | -3.4, 0.7, 5.4 | The family | Mother's face | 42° |
| 66 s | 0.4, 0.6, 5.2 | The family | Mother's face | 42° |
| 72 s | -1.3, 0.42, 2.45 | Mother | A chick | 42° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (All the chicks, Sun, First chick, A chick, Mother's face, The late chick). The head turns first and focus follows about a third of a second later.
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
