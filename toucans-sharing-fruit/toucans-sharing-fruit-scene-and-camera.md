# Toucans sharing fruit: scene and camera

Two yarn toco toucans sit on a mossy branch high above the canopy and share a red berry. They have black bodies, white throats and huge orange beaks with a black tip. One tosses the berry, the other catches it, and then they swap, six throws in a minute. Between turns they tilt their heads and hop sideways. Round treetops in many greens stretch out below and fade into warm mist. The sky is brush strokes in mint, yellow and coral, and the sun is stitched from white yarn with a black outline.

![Preview](toucans-sharing-fruit-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Toucans | Two of the same bird, facing each other 2.8 apart, each about 1.1 tall. 10,586 stitches and 432 feathers each |
| Berry | A red knitted ball 0.12 across with three short stalks |
| Branch | A mossy limb 13.8 long, thicker at the left end, with eight fruiting twigs and two bromeliads |
| Trunk | One big trunk at the left end of the branch with its own crown |
| Canopy | 330 round treetops on low hills about nine units below, in seven groups of green |
| Tall trees | Nine that stand out of the canopy in the distance |
| Mist | Warm, thick between the treetops and gone at the height of the birds |
| Sun | At -16, 17, -74, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.8 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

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
| Black feathers | `#2a2631` `#332e3b` `#231f2a` `#3a3444` |
| White throat | `#ffffff` `#fbf6ea` `#f6f0e0` |
| Yellow edge of the bib | `#ffe9a0` `#fbdc82` |
| Red band and berries | `#d8261c` `#e63a28` `#c41d18` |
| Beak orange | `#ff8a1c` `#ff7a12` `#fb9428` |
| Beak yellow | `#ffb52a` `#ffc23e` |
| Beak red | `#ea5a12` `#f26a1a` `#dc4c10` |
| Blue eye skin | `#2f8fe0` `#49a5ee` `#2478c8` |
| Feet | `#6f8fa6` `#7c9bb2` `#5f7f98` |
| Branch moss | `#7fae45` `#93c152` `#689a38` `#a8cf62` |
| Sky, horizon to top | `#ff8f6e` `#ffb47c` `#ffe07a` `#a4e8c6` `#5fcfb4` |
| Around the sun | `#fff2a8` `#ffb58a` |
| Accent strokes | `#ffc9ae` `#86dcc2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0cc`, intensity 3.7, from -5, 9, -1, with soft 2048 px shadows |
| Fill light | Directional, `#ffe6d0`, intensity 1.5, from 3, 3, 9, no shadow |
| Sky and ground light | Hemisphere, `#d2f4e6` above and `#d89a6a` below, intensity 1.9 |
| Fog | `#f6dcae`, from 12 to 85 units. The sun and the sky ignore it |
| Mist | `#fbe6c4`, reaching 60 units, thicker near the ground |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **The game:** every 10 seconds one bird winds up, throws at 7.1 seconds and the other catches 1.1 seconds later, then the roles change
- **Hops:** two sideways hops before each throw, with a crouch, a lift and half-open wings
- **Heads:** tilt to one side, turn in small quick steps as birds do, follow the berry and gulp after the catch
- **Berry:** follows a high arc from beak tip to beak tip and spins
- **Leaves and moss:** stir in the breeze
- **Sky:** strokes circle the sun and run sideways further away

## Film

One slow circle round the branch in a minute. The camera swings a little further out and higher when it is at the side. Focus passes from bird to bird with the berry, and between throws the camera leans in to one face. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0, 0, 0 | Both birds and the berry | The left toucan | 37° |
| 6.6 s | 0, 0, 0 | Both birds and the berry | The left toucan | 34° |
| 8.3 s | 0, 0, 0 | Both birds and the berry | The right toucan | 34° |
| 12 s | 0, 0, 0 | The right toucan | The right toucan | 29° |
| 16.6 s | 0, 0, 0 | Both birds and the berry | The right toucan | 33° |
| 18.3 s | 0, 0, 0 | Both birds and the berry | The left toucan | 33° |
| 23 s | 0, 0, 0 | The left toucan | The left toucan | 30° |
| 26.6 s | 0, 0, 0 | Both birds and the berry | The left toucan | 36° |
| 28.3 s | 0, 0, 0 | Both birds and the berry | The right toucan | 36° |
| 33 s | 0, 0, 0 | Both birds and the berry | The right toucan | 40° |
| 36.6 s | 0, 0, 0 | Both birds and the berry | The right toucan | 36° |
| 38.3 s | 0, 0, 0 | Both birds and the berry | The left toucan | 36° |
| 43 s | 0, 0, 0 | The left toucan | The left toucan | 29° |
| 46.6 s | 0, 0, 0 | Both birds and the berry | The left toucan | 33° |
| 48.3 s | 0, 0, 0 | Both birds and the berry | The right toucan | 33° |
| 52.5 s | 0, 0, 0 | The right toucan | The right toucan | 30° |
| 56.6 s | 0, 0, 0 | Both birds and the berry | The right toucan | 37° |
| 58.3 s | 0, 0, 0 | Both birds and the berry | The left toucan | 37° |
| 60 s | 0, 0, 0 | Both birds and the berry | The left toucan | 37° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the feet on the moss, the canopy below, the bromeliad. The head turns first and focus follows about a third of a second later.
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
