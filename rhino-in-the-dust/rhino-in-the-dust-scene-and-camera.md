# Rhino in the dust: scene and camera

A yarn white rhino grazes at dusk with three small oxpecker birds on its back. The hide is heavy grey stitches pushed into real folds at the shoulders, neck and flank, with a wide square mouth and two horns. Every 15 seconds it lowers its head, tears grass three times, chews with stalks hanging from its lips, twitches its ears, shakes and takes a slow step. The birds are feathered in yarn plumes, with yellow eye rings and red-tipped bills, and they hop up each time the rhino moves. Combed-wool dust and small bright motes hang in the warm light. The sky is rose, copper and deep plum with the sun low on the horizon.

![Preview](rhino-in-the-dust-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| White rhino | At 0, 0, 0 facing right, about 1.85 at the shoulder hump. 16,690 stitches, 26 joints, two horns |
| Three oxpeckers | On the shoulder, the ribs and the rump. 879 stitches, 445 feathers and 8 joints each |
| Ground | 15,932 stitches of red-brown earth, rising gently far away |
| Grass | About 10,400 blades in clumps, chewed short in front of the mouth |
| Stones | 70 stones |
| Thorn trees | Five flat-topped trees 25 to 46 units away |
| Dust | 46 slow puffs of haze, 20 puffs at the feet and 420 glowing motes |
| Sun | At -23, 10.5, -76, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| Skin | `#9a908b` `#a49a94` `#8d837e` `#aba19a` |
| Skin folds | `#6d635f` `#786d68` `#635955` |
| Lips | `#b7aca3` `#c0b5ab` |
| Horns | `#8d7f70` `#7c6e60` `#9c8d7c` `#6b5d50` |
| Toenails | `#c2b4a2` `#b3a592` |
| Inside ears | `#b08a80` `#a57f76` |
| Lashes | `#15100f` |
| Nostrils and hair | `#3d3532` `#4a413d` |
| Bird backs | `#6b5344` `#7a6050` `#5c4638` |
| Bird bellies | `#e3c08a` `#d6b07a` |
| Bills | `#f2b32c` |
| Bill tips | `#e2412c` |
| Bird eye rings | `#ffc83a` |
| Bird legs | `#4a3f3a` |
| Ground | `#a37862` `#b08570` `#946a55` `#b98f7a` `#8a6250` |
| Dry grass | `#c9a05a` `#b98d4a` `#dbb873` `#a77b3f` `#e6c98a` |
| Greener grass | `#8f9048` `#7d8040` `#a3a055` |
| Tree bark | `#4f3630` `#5c4038` |
| Tree leaves | `#5a5236` `#675c3c` `#4a4630` |
| Stones | `#a07f72` `#8f7064` `#b39183` |
| Sky, horizon to overhead | `#e08a5c` `#d9715f` `#cf5f7d` `#85406f` `#3f2350` |
| Round the sun | `#ffc79a` `#ee9270` |
| Odd strokes | `#f5a59a` `#8a4a86` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffc392`, intensity 3.5, from (-7, 6, -6), 2048 px soft shadows in a 10 unit box |
| Fill | Directional, `#ffdccb`, intensity 1.9, from (4, 4, 9), no shadow |
| Sky and ground light | Hemisphere, `#d9a8d0` above and `#b0664a` below, intensity 1.6 |
| Fog | `#c98a78`, from 11 to 80 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Grazing:** a 15 second round. The head goes down, tears three mouthfuls, comes up and chews.
- **Steps:** two slow steps in each round, one front foot and one hind foot, then the weight rolls back.
- **Ears:** turn one at a time like small radar dishes.
- **Birds:** hop up with a flutter each time the rhino moves, and peck at its skin between hops.
- **Dust:** hangs, drifts and glows. Small puffs rise where a foot is set down.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 75 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 1.05, 2.15, 1.25 | First oxpecker | First oxpecker | 24° |
| 7 s | 0.95, 2.2, 1.6 | First oxpecker | First oxpecker | 26° |
| 13 s | 0.1, 2.3, 2.6 | Back | Second oxpecker | 32° |
| 21 s | 1.4, 1.75, 5.4 | Whole rhino | Horn | 36° |
| 28 s | 2.9, 0.95, 4.1 | Whole rhino | Face | 36° |
| 34 s | 3, 0.62, 1.65 | Mouth | Mouth | 32° |
| 41 s | 2.7, 0.85, 1.5 | Face | Face | 30° |
| 48 s | 3.9, 0.5, 3.6 | Rhino and land | Horn | 40° |
| 55 s | -2.6, 1.2, 6.4 | Rhino and land | Whole rhino | 40° |
| 62 s | -1.7, 2.3, 3.2 | Back | Third oxpecker | 34° |
| 68 s | 0.6, 2.25, 1.75 | First oxpecker | First oxpecker | 28° |
| 75 s | 1.05, 2.15, 1.25 | First oxpecker | First oxpecker | 24° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (Second oxpecker, Sun, Third oxpecker, First oxpecker, Mouth). The head turns first and focus follows about a third of a second later.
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
