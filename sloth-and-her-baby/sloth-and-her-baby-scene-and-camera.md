# Sloth and her baby: scene and camera

A three-toed sloth in shaggy yarn hangs upside down under a mossy branch with her baby on her belly. Her gray-brown fur has a green tint, and her pale face has dark eye stripes and a gentle smile. She reaches one long arm forward very slowly, grips the branch with curved claws, and the rest of her follows. A blue morpho butterfly lands on her arm, opens and closes its wings and leaves. Behind her the canopy drifts by at a sloth's pace. The film moves as slowly as she does and ends on the baby's face. The sky is brush strokes in lime, cream and aqua, and the sun is stitched from white yarn with a black outline.

![Preview](sloth-and-her-baby-preview.jpg)

## Scene

Positions are x, y, z in scene units. Up is +y.

| Part | Details |
| --- | --- |
| Sloth | Hangs under the branch at height 6, facing right, about 1.6 long. 21,373 stitches and 11,853 long hairs, many of them green |
| Baby | Lies on her belly, about a third of her size, holding on with small claws. 6,825 stitches and 4,167 hairs |
| Butterfly | A blue morpho 0.8 across, there from 13.5 to 35.5 seconds |
| Branch | One mossy bough 0.27 thick that runs through the whole scene, with 34 twigs, orchids, bromeliads and hanging moss |
| Forest | 11 trunks, about 14 round trees and 150 treetops, 17 vines and nine broad-leaved plants, repeated every 54 units |
| Mist | Thin and pale green, low between the trees |
| Sun | At -27, 38, -68, enlarged 6.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.1 million triangles are drawn, shadows included. There are no downloaded models or textures; every shape and surface is code.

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
| Orchid lips | `#e05a8a` `#f07fa6` `#d1477a` |
| Mother’s coat | `#8f8468` `#9b9074` `#7d745a` `#a59a80` `#877a5e` |
| Green tint | `#83985e` `#8fa66a` `#748a52` `#9bb076` |
| Pale face | `#f3e8d2` `#ece0c8` `#faf2e2` |
| Eye stripes | `#4a3a2c` `#54432f` `#3f3126` |
| Claws | `#d9cba8` `#cbbb95` `#e4d9bc` |
| Nose and mouth | `#2a1f1c` `#332724` |
| Baby’s coat | `#b3a383` `#c0b192` `#a69676` `#cabd9f` |
| Butterfly blue | `#1f7dff` `#2f95ff` `#1a68ee` `#45aaff` |
| Butterfly edges | `#14161f` `#1c1f2b` |
| Butterfly dots | `#ffffff` `#e8f2ff` |
| Branch moss | `#86ad4a` `#9ac257` `#6f9a3c` `#b0d068` |
| Sky, horizon to top | `#c9e86a` `#e4ee9a` `#fdf3d2` `#a6e4da` `#5cc9cf` |
| Around the sun | `#fff6c8` `#e2f08a` |
| Accent strokes | `#fffbe6` `#8edbd2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff3cf`, intensity 3.6, from -4, 7, 5, with soft 2048 px shadows |
| Fill light | Directional, `#e9f5d8`, intensity 1.3, from 4, -3, 7, no shadow |
| Sky and ground light | Hemisphere, `#e2f6ea` above and `#8f9a5c` below, intensity 2 |
| Fog | `#d6e8bf`, from 13 to 50 units. The sun and the sky ignore it |
| Light through leaves | Soft patches that drift over everything in the shade of the trees |
| Mist | `#eef6da`, reaching 44 units, thicker near the ground |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Sloth:** one limb moves at a time, four in 30 seconds. The body slides after them at 0.024 units a second, about as fast as a real one
- **Body:** breathes every 5.5 seconds and sways a little with each pull
- **Head:** follows her hand, looks at the butterfly, and turns to the baby near the end
- **Baby:** looks around, blinks more often than she does, then peeps out at the camera from 62 seconds
- **Butterfly:** flutters in with five beats a second, sits for nine seconds opening its wings slowly, then flies off
- **Forest:** drifts past and comes round again without a seam
- **Sky:** strokes circle the sun and run sideways further away

## Film

A 90 second film, the slowest of all. It starts on the reaching claws, moves along the arm, waits for the butterfly, visits the mother's face, backs away for one wide look at the canopy, and then takes half a minute to come to rest on the baby's face. The film is 90 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | The branch above her, plus 1.9, -0.75, 4 | Her body | The reaching claws | 38° |
| 8 s | The branch above her, plus 1.55, 0.1, 2.2 | The reaching claws | The reaching claws | 34° |
| 15 s | The branch above her, plus 1.45, -0.5, 1.95 | Her arm | The butterfly | 36° |
| 22 s | The branch above her, plus 1.15, -0.48, 1.75 | Her arm | The butterfly | 34° |
| 31 s | The branch above her, plus 1.35, -0.75, 1.9 | Her face | Her face | 32° |
| 40 s | The branch above her, plus 1.3, -0.8, 1.6 | Her face | Her face | 29° |
| 50 s | The branch above her, plus -0.6, -1.35, 4.7 | Her belly and the baby | Her body | 42° |
| 59 s | The branch above her, plus -0.5, -0.95, 3 | Her belly and the baby | The baby’s face | 36° |
| 67 s | The branch above her, plus -0.02, -0.62, 1.75 | The baby’s face | The baby’s face | 28° |
| 82 s | The branch above her, plus 0.16, -0.5, 1.2 | The baby’s face | The baby’s face | 25° |
| 90 s | The branch above her, plus 1.9, -0.75, 4 | Her body | The reaching claws | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 8 quick glances, at the sun, the leafy twigs, her face, the reaching claws, the canopy behind. The head turns first and focus follows about a third of a second later.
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
