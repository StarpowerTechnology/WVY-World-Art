# Zebras crossing the plain: scene and camera

Five yarn zebras walk in a line over short green grass after the rains. One skeleton is knitted once and then striped five different ways: upright bands on the ribs, a fan over the rump, rings on the neck and legs, long lines down the face. Stiff manes bounce, tails swish, heads nod with each step, and the hooves stay planted while the ground passes under them. Yellow flowers dot the grass and far wool clouds let down threads of rain. The sky is fresh blue with pale gold low down.

![Preview](zebras-crossing-the-plain-preview.jpg)

## Scene

Positions are x, y, z in scene units, and one unit is about a metre. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Five zebras | In a line from x 5.9 to -5.6, facing right, sizes .93 to 1.04, about 1.7 to the ears. 11,256 stitches, 836 mane and tail hairs and 29 joints each |
| Ground | A belt 100 long that wraps round, 27,104 stitches, flat near the path and rising to low hills |
| Grass | 42,000 short blades near the path and 13,000 taller ones behind |
| Yellow flowers | 900 flowers with 7 petals each |
| Rain clouds | Four clouds 52 to 86 units away, 3,015 large stitches, with 360 threads of rain |
| Sun | At 24, 25, -70, scaled 7.5 times. 1,714 white stitches, 3,270 black ones, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

There are no downloaded models or textures; every shape and surface is code.

## Colour

| Yarn | Colours |
| --- | --- |
| White stripes | `#f4efe4` `#ebe4d6` `#faf6ee` |
| Black stripes | `#1b1716` `#231d1c` `#151213` |
| Hooves and nose | `#2a2322` `#342b29` |
| Mouth | `#8d8480` `#7b7370` |
| Loose hair | `#f4efe4` `#ebe4d6` |
| Ground | `#7d8a45` `#8a944c` `#6e7c3c` `#93934f` `#87733f` |
| Grass | `#7fae3f` `#6b9c37` `#93bd4e` `#5a8a33` `#a6c75c` |
| Flowers | `#ffd23a` `#ffc21f` `#ffe066` |
| Flower hearts | `#d98a1c` |
| Cloud tops | `#c9d3dc` `#b7c3cf` `#dbe3e8` |
| Cloud bases and rain | `#8e9db0` `#7d8ca1` `#9aa8b8` |
| Sky, horizon to overhead | `#fbe6b0` `#e8e6cf` `#a9d5ea` `#5fb0e6` `#2f82d0` |
| Round the sun | `#fff0bd` `#ffe08f` |
| Odd strokes | `#ffffff` `#8fd0f2` |

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#fff0cf`, intensity 3.3, from (6, 9, -6), 2048 px soft shadows in a 18 unit box |
| Fill | Directional, `#e8f1ff`, intensity 1.8, from (-3, 4, 9), no shadow |
| Sky and ground light | Hemisphere, `#bfe0ff` above and `#8fa060` below, intensity 1.7 |
| Fog | `#dfe3d2`, from 18 to 105 units. The sun and sky ignore it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Walk:** one stride takes 1.2 seconds and covers .86 units on each foot. Each hoof is down for 62 percent of it, and the ground moves at exactly that speed.
- **Line:** the five are out of step with one another, as in a real herd.
- **Heads:** nod twice in each stride. The mane bounces a little later than the neck.
- **Tails:** three joints swish, stronger at some moments than others.
- **Ground:** grass, flowers and hills travel past and wrap round.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

The film is 70 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 9.7, 1.45, 3.1 | First zebra | First zebra | 34° |
| 7 s | 8.2, 1.4, 3.3 | First zebra | First zebra | 33° |
| 14 s | 6.3, 1.42, 3.7 | Second zebra | Second zebra | 33° |
| 21 s | 3.2, 1.38, 3.8 | Third zebra | Third zebra | 33° |
| 28 s | 0.2, 1.4, 3.8 | Fourth zebra | Fourth zebra | 33° |
| 36 s | -2.7, 1.42, 3.5 | Fifth zebra | Fifth zebra | 31° |
| 42 s | -2.9, 1.4, 3.1 | Fifth zebra | Fifth zebra | 30° |
| 49 s | -4.5, 0.42, 6.2 | The whole line | Grass and flowers | 40° |
| 56 s | 1.4, 0.6, 9.3 | The whole line | The whole line | 44° |
| 64 s | 7, 1.2, 8 | The whole line | First zebra | 40° |
| 70 s | 9.7, 1.45, 3.1 | First zebra | First zebra | 34° |

- **Motion tracking:** targets are live, so the camera stays with a moving head.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 9 quick glances (Second zebra, Sun, First zebra, Rain clouds, Fifth zebra, Legs). The head turns first and focus follows about a third of a second later.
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
