# Woodpecker at work: scene and camera

A yarn great spotted woodpecker works its way up a white birch in spring. It is black and white with a red patch under the tail and a red mark on the back of the head, and it props itself on its stiff tail. Every 12 seconds it drums in two fast bursts, stops and tilts its head to listen, then hops higher in three jumps. Pale chips fly from the holes and fall, and the lime green leaves and catkins shake with each burst. After four holes it opens its wings and flutters back down. More birches stand behind it in a haze of new leaves, over grass with white wood anemones. The sun is stitched yarn. The sky is brush strokes in pale blue, pink and white.

![Preview](woodpecker-at-work-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z and up is +y.

| Part | Details |
| --- | --- |
| Woodpecker | About one unit long, on the side of the trunk. It climbs from 3 to 6.5 units |
| Birch | A trunk 0.82 in radius and 13 high, with four pecked holes |
| Branches | Ten branches with lime green leaves that shake with every burst |
| Chips | 128 chips of wood that fly out and fall |
| Wood | 44 thinner birches in a haze of new leaves |
| Ground | Moss, old leaves, grass and white flowers far below |
| Sun | At -24, 17, -62, enlarged 7.6 times. White face, black outline and backing, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 4.5 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Ink | `#1d1c24` `#25242e` `#17161d` |
| Snow | `#f6f1e6` `#ece5d6` `#fffaf0` |
| Red | `#c8202c` `#d8303a` `#b01824` |
| Buff | `#e6d6b8` `#dcc9a6` `#f0e2c8` |
| Tawny | `#cdb893` `#bfa983` `#d8c5a2` |
| Bill | `#5a5d68` `#6a6d78` `#4a4d58` |
| Toe | `#6f7480` `#5f6470` `#80858f` |
| Bark | `#f3efe8` `#e8e2da` `#fbf8f2` `#ddd5cc` |
| Dash | `#3a3438` `#4a4246` `#2c272b` |
| Blush | `#e8cfc2` `#dcbfae` |
| Pulp | `#e2b377` `#d5a263` `#efc48c` |
| Pit | `#6b4526` `#58381e` |
| Lime | `#a8d23c` `#b9de4e` `#96c232` `#c8e66a` `#86b52c` |
| Twig | `#6a4a3c` `#7a5846` |
| Grass | `#8fb84a` `#a3c95c` `#7ba53e` `#b8d873` |
| Moss | `#8aa850` `#9cb95e` `#789644` |
| Litter | `#b89a72` `#c9ab82` `#a4865f` |
| Cat | `#d8b45a` `#c99f48` |
| White | `#ffffff` `#f6f2ff` `#fff6fa` |
| Haze | `#c3dc7c` `#d2e694` `#b2d066` |
| Sky, horizon to top | `#f7cfd9` `#fdeaf0` `#ffffff` `#cfe5f6` `#a6cdee` |
| Around the sun | `#fffaf0` `#ffe3ea` |
| Accent strokes | `#ffd3e0` `#bcdcf4` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff3df`, intensity 3.3, from 5, 9, 8, with soft 2048 px shadows |
| Fill light | Directional, `#d9e8ff`, intensity 1.9, from -7, 3, 5, no shadow |
| Sky and ground light | Hemisphere, `#eef4ff` above and `#b9c98a` below, intensity 1.9 |
| Fog | `#e6e6ec`, from 12 to 60 units. The sun and the sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Drumming:** two bursts at the start of every 12 seconds, 11.5 strokes a second
- **Listening:** then it holds still and turns its head to one side
- **Climbing:** three hops up at 8, 9 and 10.5 seconds
- **Return:** at 48 seconds it slips round the back and comes down again
- **Trunk and twigs:** every burst runs through the wood, strongest near the bird

## Film

Stays close to the bark and spirals up with the bird, a third of the way round the trunk, moving in for the listening pauses. At the top it looks out at the sun through the branches, then meets the bird on its way down. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.41, 3.35, 2.67 | Woodpecker’s face | Woodpecker’s face | 30° |
| 5 s | 0.63, 3.6, 1.63 | Woodpecker’s face | Woodpecker’s face | 27° |
| 10.5 s | 0.06, 3.7, 2.9 | Woodpecker | Woodpecker’s face | 33° |
| 15 s | -0.36, 4.4, 1.97 | Woodpecker’s face | Woodpecker’s face | 29° |
| 20 s | -1.31, 4.5, 2.24 | Woodpecker | Tip of the bill | 31° |
| 27 s | -1.37, 5.1, 1.39 | Woodpecker’s face | Woodpecker’s face | 30° |
| 33 s | -2.83, 4.7, 1.7 | Woodpecker | Woodpecker | 36° |
| 38.5 s | -1.85, 6.3, 0.99 | Woodpecker’s face | Woodpecker’s face | 29° |
| 44 s | -3.14, 6.2, 0.61 | Woodpecker | Woodpecker’s face | 35° |
| 49 s | -3.34, 6.6, 2.01 | Crowns behind | New leaves | 38° |
| 53.6 s | -0.78, 5.2, 4.33 | Woodpecker | Woodpecker | 38° |
| 60 s | 0.41, 3.35, 2.67 | Woodpecker’s face | Woodpecker’s face | 30° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 6 quick glances, at the new leaves, the forest floor, the tip of the bill, the treetop, the crowns behind. The head turns first and focus follows about a third of a second later.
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
