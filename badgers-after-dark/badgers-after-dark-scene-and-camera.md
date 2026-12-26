# Badgers after dark: scene and camera

Two yarn European badgers are busy outside their sett on a wooded bank at night. They have white faces with two bold black stripes, long grizzled gray backs, black legs and pale digging claws. One hugs a bundle of dry grass under its chin and drags it backward down the hole in short tugs, sand flying, then trots out for another load. The other sits upright, scratches its belly, lifts its nose and tests the cold air. The roots of an old tree curl round the entrance and thin ones hang inside the tunnel. Wild garlic glows white all over the bank. The moon is stitched yarn. The sky is brush strokes in slate blue and deep green.

![Preview](badgers-after-dark-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| First badger | About 1.3 long. It pulls bedding backward down the tunnel and comes back for more |
| Second badger | Sits by the entrance, scratches and tests the air |
| Tunnel | A sandy tube 6 units long under a bank three units high, with a chamber at the end |
| Old tree | On top of the bank, with roots that curl round the mouth |
| Wild garlic | 240 plants close by with white star flowers, 900 more far away |
| Dry grass | A loose heap, a trail of straws and one bundle of 620 blades |
| Wood | 30 dark trees, ferns, mist |
| Moon | At -17, 21, 63, enlarged 7.8 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 6.1 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Gray | `#8c8b8a` `#7a7a7c` `#9e9c98` |
| Ink | `#1c1b20` `#25242a` `#151418` |
| White | `#f3efe6` `#e8e3d8` `#fbf8f1` |
| Pale | `#c8c2b4` `#b7b1a4` `#d6d0c2` |
| Nose | `#17131a` `#221c24` |
| Tongue | `#b8606c` |
| Inner | `#6b5f60` `#5b5052` |
| Claw | `#b9a98e` `#a3937a` `#cbbda2` |
| Soil | `#5f4d44` `#53433c` `#6b574b` `#483a35` |
| Sand | `#7d6856` `#6f5c4e` `#8a745f` |
| Root | `#6f5a48` `#5e4b3d` `#806a55` `#53433a` |
| Bark | `#56504a` `#645c54` `#494440` |
| Furrow | `#2b2a2c` `#36342f` |
| Moss | `#4f7a54` `#5d8a5e` `#436a4c` `#74a06a` |
| Litter | `#6b5a48` `#7a6650` `#5a4c40` |
| Leaf | `#3f7a4a` `#4f8c56` `#336a42` `#65a066` |
| Garlic | `#ffffff` `#f2fbff` `#e6f6f2` |
| Stem | `#7fae6a` `#92bf78` |
| Straw | `#dcc27c` `#c9ad66` `#ead394` `#b89a58` |
| Crown | `#2f5a4c` `#3a6a56` `#264a42` `#4a7c5e` |
| Fern | `#4a7f58` `#5a9066` `#3c6c4a` |
| Sky, horizon to top | `#3f6470` `#234a4b` `#304d78` `#152c3a` `#0a1a18` |
| Around the moon | `#e4f3ee` `#a9cfd2` |
| Accent strokes | `#7fb09a` `#7d9ccc` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#c9dcff`, intensity 2.5, from -6, 8, 6, with soft 2048 px shadows |
| Fill light | Directional, `#86b6d0`, intensity 1.05, from 6, 4, 3, no shadow |
| Sky and ground light | Hemisphere, `#7ea3cc` above and `#25323c` below, intensity 1.25 |
| Fog | `#1f3743`, from 10 to 54 units. The moon and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Dragging:** one tug a second, backward, with sand thrown up at every tug
- **Inside:** the camera sits in the tunnel and looks out at the moon
- **Fetching:** at 25 seconds the badger comes out, and from 37 it rakes together a new bundle
- **Scratching:** the second one scratches with one paw, then with the other
- **Sniffing:** both noses work and breath shows in the cold air

## Film

Starts inside the hole looking out as the first badger backs in with its bundle, and slips past it into the night. It settles on the one that scratches and sniffs, meets the other coming out for more, follows the haul home low through the wild garlic, and goes back underground ahead of it. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.34, 0.92, -3.05 | Way out of the tunnel | Badger with the bedding | 46° |
| 6 s | 0.4, 0.9, -3.2 | Badger with the bedding | Badger with the bedding | 44° |
| 10.5 s | 0.42, 0.95, -2.6 | Way out of the tunnel | Badger with the bedding | 46° |
| 15 s | 0.25, 0.9, 0.1 | Sitting badger | Sitting badger | 42° |
| 20 s | 0.55, 0.8, 3.45 | Sitting badger | Sitting badger | 34° |
| 26 s | 1.7, 0.95, 3.6 | Sitting badger | Sitting badger | 30° |
| 31.5 s | -0.6, 0.75, 3 | Tunnel mouth | Badger with the bedding | 36° |
| 37.5 s | -2.9, 0.55, 3.9 | Badger with the bedding | Its face | 34° |
| 44 s | 0.35, 0.5, 4 | Badger with the bedding | Its face | 34° |
| 49 s | 1.2, 0.85, 3.6 | Both badgers | Badger with the bedding | 40° |
| 52.5 s | 0.78, 1.2, 1.25 | Badger with the bedding | Badger with the bedding | 46° |
| 55.5 s | 0.3, 0.95, -1.3 | Badger with the bedding | Badger with the bedding | 46° |
| 60 s | 0.34, 0.92, -3.05 | Way out of the tunnel | Badger with the bedding | 46° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sitting badger, the moon, the wild garlic, the old tree. The head turns first and focus follows about a third of a second later.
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
