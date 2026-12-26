# Wolves under the moon: scene and camera

Four yarn gray wolves stand on a bare pine ridge at night, in a mix of gray, cream and black. Their long ruffs and tails lift in the wind and their eyes are amber glass. Every 30 seconds the leader, up on a rock, raises its head and howls with its ears back and eyes closed, and the other three join one after another. Their breath drifts off in the cold. Dark pines stand around the ridge, fog fills the valley below, and small trees line the far hills. The moon is stitched yarn. The sky is brush strokes in violet, navy and ice blue.

![Preview](wolves-under-the-moon-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Leader | The largest wolf, on a rock in the middle, with the longest ruff |
| Three wolves | One gray, one lighter that sits, one very dark, each a little different in size |
| Ridge | A bare crest of rock and rough grass that falls away over ten units |
| Fog | 44 banks that fill the valley and drift slowly round |
| Pines | 74 black pines near the ridge and 150 small ones far away |
| Breath | 24 clouds of breath in the moonlight |
| Moon | At 14, 24, -70, enlarged 8.5 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.8 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Gray | `#8d8f98` `#7d808a` `#9da0a8` |
| Dark | `#34343c` `#2a2a31` `#40414a` |
| Cream | `#e2dccf` `#d5cdbd` `#eee8dc` |
| Soot | `#4d4e58` `#5a5b66` `#44454f` |
| Tan | `#a8927a` `#98836d` |
| Nose | `#17151a` `#221f25` |
| Tongue | `#b8606c` |
| Inner | `#b9a596` `#a8948a` |
| Rock | `#6d7088` `#7b7f98` `#5c5f78` `#8a8ea6` |
| Moss | `#4a5a6c` `#56687a` `#3e4c60` `#62768a` |
| Duff | `#4d4a6a` `#5a5778` `#403e5c` |
| Pine | `#2f4f5c` `#26424f` `#3a5c68` `#1f3844` |
| Pole | `#2a2840` `#353350` |
| Grass | `#6f8aa0` `#5f7a92` `#82a0b4` `#4f6880` |
| Sky, horizon to top | `#8fa9dc` `#5f6fc0` `#47419a` `#2c2f78` `#161c4e` |
| Around the moon | `#dfeaff` `#9fc0f0` |
| Accent strokes | `#b9d6f5` `#7a52b8` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#dbe6ff`, intensity 3.3, from 6, 9, -7, with soft 2048 px shadows |
| Fill light | Directional, `#c3c9ff`, intensity 1.9, from -5, 6, 8, no shadow |
| Sky and ground light | Hemisphere, `#a4b2f2` above and `#3a3560` below, intensity 1.9 |
| Fog | `#3a4180`, from 14 to 92 units. The moon and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Waiting:** for the first 12 seconds of every 30 they look around and breathe
- **Howl:** the leader starts at 12.6 seconds, the others at 15.4, 17.6 and 19.4, and they end one after another
- **Breath:** a cloud leaves each mouth about three times a second during the howl
- **Wind:** ruffs, tails and grass move
- **Camera:** low between the wolves, then a slow circle with the moon behind the leader

## Film

Circles the ridge: past the second wolf, close on the leader as the howl starts, round the sitting wolf and the back of the pack, then low behind the leader until its howling head crosses the moon. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -4.6, 1, 5.6 | Pack | Grass | 38° |
| 8 s | -1, 1.5, 4.9 | Leader | Leader’s face | 34° |
| 14.5 s | 2.7, 2.3, 3 | Leader’s face | Leader’s face | 30° |
| 20 s | 3.2, 1.6, 4.4 | Sitting wolf | Sitting wolf | 34° |
| 26 s | 4.7, 1.5, -2 | Pack | Second wolf | 38° |
| 33 s | 3.6, 1.3, -5.4 | Pack | Leader’s face | 40° |
| 39 s | -3.2, 0.9, 4.6 | Leader | Leader | 35° |
| 44.5 s | 0.17, 1.67, 4.34 | Leader’s face | Leader’s face | 32° |
| 51 s | -0.11, 1.36, 5.85 | Leader’s face | Moon | 34° |
| 60 s | -4.6, 1, 5.6 | Pack | Grass | 38° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the second wolf, the moon, the dark wolf, the valley, the sitting wolf. The head turns first and focus follows about a third of a second later.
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
