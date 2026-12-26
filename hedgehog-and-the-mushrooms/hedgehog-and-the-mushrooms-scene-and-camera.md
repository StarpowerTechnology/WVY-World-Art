# Hedgehog and the mushrooms: scene and camera

A yarn hedgehog snuffles through a night wood of toadstools. Its back carries thousands of brown spines with cream tips, and it has a pointed cream face, small round ears, whiskers and a wet black nose that never stops twitching. Once a minute it waddles round a ring of mushrooms, stops to sniff, and a big leaf drifts down onto its back. It rolls shut in a blink, a visor of spines sliding over its face, breathes for a few seconds, then opens slowly nose first and shakes the leaf off. The mushrooms are red with white spots, white, and pale blue ones that give off a soft light, from ankle high to taller than the hedgehog, each with stitched gills. Trunks, ferns, moss and leaf litter fill the dark. The moon is stitched yarn. The sky is brush strokes in plum and dark blue.

![Preview](hedgehog-and-the-mushrooms-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Hedgehog | Two units long with 8,800 spines. It walks a ring of 1.9 units round the big toadstool |
| Toadstools | More than a hundred in red, cream and glowing blue, from tiny ones to one twice as tall as the hedgehog |
| Leaf | A golden oak leaf that falls, lands on its back and slides off |
| Trees | Twelve wide trunks with furrows, roots and moss |
| Ground | 1,500 old leaves, ferns, moss and grass, with a clear path |
| Light | A cool moon, two soft blue lamps near the glowing caps and a violet mist |
| Moon | At 15, 13.5, -73, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.8 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Quill | `#3c2418` `#4a2d1e` `#332017` |
| Coat | `#8a6a50` `#9a7a5e` `#7a5c44` |
| Pale | `#d9c3a4` `#e4d1b4` `#ccb393` |
| Dark | `#2a1a14` `#35211a` |
| Foot | `#5a4036` `#6a4c40` |
| Pink e | `#a87868` `#966a5c` |
| Red | `#c8281e` `#b51f18` `#d63a28` `#a81a16` |
| White | `#efe8dc` `#e2d9ca` `#f7f1e6` |
| Blue | `#9fd0ea` `#b4def2` `#86bfe0` |
| Gill | `#e8dcc4` `#d8c9ae` |
| Stem | `#ece2cf` `#dfd3bc` |
| Gill b | `#cfe8f4` `#b9dcec` |
| Bark | `#4c3d58` `#584866` `#403349` |
| Gap | `#221a30` `#2b2139` |
| Moss | `#3f5f4c` `#4a6e54` `#35523f` |
| Soil | `#4a3a48` `#56444f` `#3f3140` `#5e4a4c` |
| Litter | `#7a4a3a` `#8f5a3c` `#5f3c40` `#6b5a3e` `#94683f` |
| Fern | `#3f6f5c` `#4b8068` `#356050` |
| Sky, horizon to top | `#7a4d86` `#5a3a7c` `#43327a` `#28306c` `#171d4c` |
| Around the moon | `#d9d2f4` `#a48fd6` |
| Accent strokes | `#c98fb8` `#4c62b0` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#f0ebff`, intensity 3, from 7, 9, -5, with soft 2048 px shadows |
| Fill light | Directional, `#e2d6ff`, intensity 1.8, from -4, 6, 9, no shadow |
| Sky and ground light | Hemisphere, `#a9a8e4` above and `#6a4648` below, intensity 1.8 |
| Fog | `#352a63`, from 9 to 48 units. The moon and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Waddle:** the body rolls from side to side with every step
- **Sniffing:** the tip of the nose has its own bone and trembles
- **Rolling up:** the leaf lands at 21.8 seconds and it is shut half a second later
- **Opening:** nose first at 27.5 seconds. It takes seven seconds
- **Leaf:** slides off at 31 seconds

## Film

Stays at the height of the nose the whole way. It walks ahead of the hedgehog, pauses for the sniffing, holds still for the ball, creeps closer as it opens, then drops back to show the ring of mushrooms. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 4.11, 0.48, -2.95 | Hedgehog’s face | Nose | 36° |
| 8.5 s | 3.35, 0.42, 3.05 | Hedgehog’s face | Nose | 35° |
| 12.8 s | 3.41, 0.45, 2.76 | Hedgehog’s face | Hedgehog’s face | 33° |
| 20.5 s | -1.98, 0.55, 5.27 | Hedgehog | Spines | 38° |
| 25 s | -2, 0.5, 4.76 | Hedgehog | Spines | 35° |
| 31 s | -2.47, 0.42, 3.79 | Hedgehog | Nose | 34° |
| 37 s | -2.92, 0.4, 3.42 | Hedgehog’s face | Nose | 33° |
| 46.5 s | -5.65, 0.6, -2.06 | Hedgehog | Giant toadstool | 40° |
| 53 s | -3.58, 0.51, -4.26 | Hedgehog’s face | Hedgehog’s face | 38° |
| 60 s | 4.11, 0.48, -2.95 | Hedgehog’s face | Nose | 36° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the giant toadstool, the large red toadstool, the falling leaf, the glowing blue toadstool, the moon. The head turns first and focus follows about a third of a second later.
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
