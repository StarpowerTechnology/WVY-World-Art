# Hummingbirds at the heliconias: scene and camera

Three hummingbirds in yarn hover at hanging red heliconias and drink nectar. Their throats shine ruby from one side and violet from the other, and their wings are a blur that draws a flat figure eight. Each bird drinks for two and a half seconds, darts backward, turns its head and flies to the next flower, eight stops in 48 seconds. One of those stops is the lens itself. Long satin leaves arch behind the flowers, and drops of nectar swell and fall. The background is soft pink and turquoise, under a sky of brush strokes with a sun stitched from white yarn.

![Preview](hummingbirds-at-the-heliconias-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Hummingbirds | Three, each about 0.45 long with the bill, sizes 1, 0.94 and 0.97, always within two metres of 0, 2.6, 0 |
| Heliconias | Nine hanging flower stems. Three near ones with twelve or eleven bracts each, six further back |
| Nectar | Bright beads on every bract, and nine drops that swell, hang and fall |
| Leaves | Arching stems with up to nine long leaves each, seven more across the edges of the frame, five big plants behind |
| Orchids | Six small ones, pink white and turquoise |
| Background | 44 round tree tops and 16 trees in pink, turquoise and green, up to 27 metres away |
| Sun | At -17, 21, -72, enlarged 6.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.2 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Green | `#3f7a2c` `#4d8f33` `#5fa53c` `#347026` |
| Lime | `#86b83c` `#9ac74a` `#78aa34` |
| Deep | `#245c33` `#2d6b3a` `#1f5130` |
| Teal | `#2f7a58` `#3a8a63` `#276a4d` |
| Moss | `#5f7f2e` `#6f9136` `#4f6f2a` `#7da03e` |
| Bark | `#6b5138` `#7b5e42` `#5b442f` `#83694c` |
| Stems | `#8aa04a` `#7a9040` |
| Ruby | `#d2332f` `#e4503a` `#b8252c` |
| Orchid lips | `#e05a8a` `#f07fa6` `#d1477a` |
| Flower bracts | `#d8222c` `#e32f33` `#c91b28` `#ee3f3c` |
| Yellow edges and small flowers | `#ffc928` `#ffd541` `#f9b91c` |
| Green edges | `#9ac74a` `#86b83c` |
| Green back | `#1f9a4a` `#2aae52` `#178a44` `#34bc5c` |
| White collar | `#fdf8f0` `#f2ece2` |
| Gray belly | `#b9b4ae` `#a8a49f` `#c6c2bc` |
| Tail | `#4d4a5a` `#5a5768` `#403e4c` |
| Bill and feet | `#17151b` `#201d25` |
| Wings | `#8f8ca0` `#a9a6ba` `#77748a` `#c0bdcf` |
| Long leaves | `#3f8f4a` `#4c9f54` `#357f42` `#5bab5c` |
| Light long leaves | `#69b86a` `#7cc476` `#58a95e` |
| Leaf ribs | `#cfe08a` `#bcd276` |
| Sky, horizon to top | `#ffb9cb` `#ffc9d6` `#ffdbe2` `#8fdcd8` `#49bfc8` |
| Around the sun | `#fff0e2` `#ffc4d2` |
| Accent strokes | `#ffe9ee` `#a6e6e2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff1dc`, intensity 3.6, from -4, 7, 6, with soft 2048 px shadows |
| Fill light | Directional, `#d8f6f6`, intensity 1.5, from 5, 1, 6, no shadow |
| Sky and ground light | Hemisphere, `#dff6f8` above and `#b98a80` below, intensity 2.1 |
| Fog | `#eccfd6`, from 8 to 38 units. The sun and the sky ignore it |
| Light through leaves | Soft patches that drift over everything in the shade of the trees |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Wings:** thirteen beats a second. Each wing is drawn five times along its beat, the later ones thinner and see-through
- **A stop:** 1.25 seconds to fly there, half a second to aim, the bill in the flower from 2.1 to 4.35, a jump back at 4.4, then a look around
- **Order:** the three birds are two seconds apart, so there is nearly always one drinking
- **Visit to the lens:** the first bird comes to the camera from 36 to 41 seconds, hovers and tilts its head
- **Flowers:** sway a little. The birds follow the sway while they drink
- **Drops:** grow for three seconds, let go, and fall faster and faster
- **Sky:** strokes circle the sun and run sideways further away

## Film

The camera floats among the flowers. It moves in on a bird that drinks, drifts to the next, passes close to the third from the other side, and draws back. Then it holds still while one comes up to look into the lens, and closes the circle. The film is 48 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | The middle flower, plus 0.35, 0.1, 2.5 | The whole garden | The first bird’s head | 38° |
| 6 s | The middle flower, plus 0.75, 0.12, 1.25 | The first bird’s head | The first bird’s head | 36° |
| 11 s | The middle flower, plus 0.55, -0.12, 1 | The first bird’s head | The first bird’s head | 34° |
| 17 s | The middle flower, plus 1.35, 0.2, 1.15 | The second bird’s head | The second bird’s head | 36° |
| 22 s | The middle flower, plus -0.75, 0.25, 1.3 | The third bird’s head | The third bird’s head | 36° |
| 27.5 s | The middle flower, plus -1.45, 0.1, 0.95 | The third bird’s head | The third bird’s head | 34° |
| 33 s | The middle flower, plus 0.2, 0.15, 2.2 | The space between the flowers | The first bird’s head | 38° |
| 36 s | The middle flower, plus 0.42, 0.12, 1.95 | The bird in front of the lens | The first bird’s head | 38° |
| 41 s | The middle flower, plus 0.42, 0.12, 1.95 | The bird in front of the lens | The first bird’s head | 36° |
| 48 s | The middle flower, plus 0.35, 0.1, 2.5 | The whole garden | The first bird’s head | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the tip of the middle flower, the second bird’s head, the first bird’s head, the long leaves, the garden far behind. The head turns first and focus follows about a third of a second later.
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
