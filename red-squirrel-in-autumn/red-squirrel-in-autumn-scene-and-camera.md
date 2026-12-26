# Red squirrel in autumn: scene and camera

A yarn red squirrel lives under a great oak in fall. It has tall dark ear tufts, a cream belly, long hind feet, fine whiskers and a tail as big as its body, made of thousands of loose locks. Every 30 seconds it sits up and spins an acorn in its paws, takes it in its mouth, hops three times, digs so fast the soil flies, drops the acorn in, pats the mound flat with both paws, looks round, and hops home for another. Lobed yellow, scarlet and rust leaves cover the ground and 46 more keep floating down and settling. The oak has ridged bark, moss and spreading roots, with toadstools, ferns and spare acorns around it. The sun is stitched yarn. The sky is brush strokes in honey, rust and pale teal.

![Preview](red-squirrel-in-autumn-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Squirrel | About 1.3 tall when it sits, with a tail as large as the rest of it |
| Acorns | One in its paws and eight more on the ground |
| Oak | A trunk five units wide with roots, moss and two long branches |
| Leaves | 5,200 oak leaves on the ground and 46 in the air at any time |
| Plants | 85 ferns, seven brown mushrooms and tall dry grass |
| Wood | Nine oaks behind, with red and gold crowns |
| Sun | At 20, 14, -72, enlarged 7.2 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.6 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Red | `#b4532a` `#c0602f` `#a3481f` `#c96b38` |
| Rust | `#8a3a1c` `#7a3218` `#96431f` |
| Cream | `#f3e6cc` `#ead9ba` `#f8efdc` |
| Dark | `#2a1712` `#35201a` |
| Pink p | `#c98f78` `#b97d68` |
| Nose | `#6a3f3a` `#58332f` |
| Tongue | `#b8606a` |
| Nut | `#a8743a` `#b98446` `#966530` |
| Cup | `#6b5234` `#7a5f3e` `#5a442a` |
| Bark | `#5a4230` `#664c38` `#4d3828` `#745842` |
| Gap | `#2c1f17` `#38281d` |
| Moss | `#6a7434` `#78833f` `#5b6630` |
| Soil | `#6b4a2c` `#7a5634` `#5c3f26` `#85603a` |
| Fall | `#e8b02c` `#f0c144` `#d99a26` `#c8361f` `#b52c1c` `#d9512a` `#a8622a` `#c98a2e` `#8f4a22` |
| Fern | `#a3963a` `#b8a648` `#8a8a34` `#c9963a` |
| Cap | `#c98a4a` `#b8763a` `#d9a262` |
| Gill | `#f0dfc0` `#e2cda6` |
| Sky, horizon to top | `#f0b04e` `#f3c777` `#e8b98a` `#a9cfc8` `#7fb5b5` |
| Around the sun | `#ffe9a0` `#ffcf6a` |
| Accent strokes | `#c8662e` `#fbe6b4` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffd691`, intensity 3.5, from 8, 9, -7, with soft 2048 px shadows |
| Fill light | Directional, `#ffe8c8`, intensity 1.6, from -2, 5, 9, no shadow |
| Sky and ground light | Hemisphere, `#c9e0dc` above and `#a0622c` below, intensity 1.6 |
| Fog | `#e8bd7c`, from 13 to 64 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Acorn:** it turns in the paws while the squirrel nibbles at it
- **Hops:** three hops of 3.3 units in all, with the tail streaming behind
- **Digging:** both paws go very fast and 44 crumbs of earth fly back
- **Patting:** four seconds later it presses the soil down and looks round
- **Tail:** five bones with a delay, and quick flicks

## Film

Follows at ground level through the leaves: the spinning acorn, the three hops alongside, then low and close on the digging and patting paws. The second pass starts on the face and ends wide with the star between the trunks. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -0.6, 0.38, 4.6 | Squirrel | Leaves in front | 36° |
| 5 s | 1.75, 0.95, 2.5 | Squirrel | Paws | 34° |
| 8.2 s | 1.6, 0.5, 3.7 | Squirrel | Squirrel’s face | 36° |
| 11.6 s | 4.9, 0.55, 3.3 | Squirrel | Squirrel’s face | 36° |
| 16.5 s | 5.1, 0.55, 2.3 | Digging place | Paws | 32° |
| 20.6 s | 5.1, 0.95, 2.5 | Squirrel’s face | Squirrel’s face | 33° |
| 26 s | 1.2, 0.75, 5.2 | Squirrel | Leaves in front | 38° |
| 32 s | 1.3, 1.15, 2.3 | Squirrel’s face | Squirrel’s face | 30° |
| 37.5 s | -0.4, 1, 4.4 | Squirrel | Squirrel | 38° |
| 42 s | 3.4, 0.3, 4.1 | Squirrel | Leaves in front | 36° |
| 47.5 s | 4.4, 0.75, 1.95 | Digging place | Paws | 34° |
| 53 s | 0.7, 1, 7.6 | Path | Sun | 40° |
| 60 s | -0.6, 0.38, 4.6 | Squirrel | Leaves in front | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the old oak, the paws, the squirrel’s face, the branches above. The head turns first and focus follows about a third of a second later.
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
