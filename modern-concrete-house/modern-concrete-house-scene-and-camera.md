# Modern concrete house: scene and camera

A modern house of concrete, stucco, burnt clay and walnut stands at a street in a painted sky. It has three floors and a roof terrace, and every room can be walked through: from the gate, past the car port, up three stairs to the desk on the roof. Warm lines of light run through the front and through every room. Purple grass moves in a turbulent wind around it, the street is made of hand-painted ceramic tiles, and a stitched star with seven points is the sun.

![Preview](modern-concrete-house-preview.jpg)

One unit in the code is one metre. y is up. x runs along the street to the right, z runs from the back of the house to the street. The front wall stands at z = 0 and faces the street.

## Scene

| Part | Place (x, z) | Details |
| --- | --- | --- |
| Land | x −10.5 to 10.5, z −27 to 9.9 | One flat plot with a garden wall on three sides |
| House | x −6.1 to 6.1, z −21.7 to 0.3 | Floors at 0, 3.6 and 7.1 m, the roof terrace at 11.5 m, the roof room ends a little above 14 m |
| Front, left | x −6.1 to −1.2 | Concrete panels in four courses, hung 2.96 m above the ground, with six vertical lines of light in the joints and a slim window with a cane blind beside them |
| Front, right | x −0.2 to 6.1 | Rough stucco, a screen of 240 twisted clay blocks almost seven metres high, a tall opening that shows the first stair, and the framed balcony above it |
| Front line | z 3.2 to 4.75 | Brown concrete walls, a gate in two leaves, a stone slab with a line of light round its edge, three wall lamps, two glass cubes, beds with bushes, ribbon grass and dark red leaves. The slab is blank |
| Car port | x −6.1 to −0.2, z −22 to 0 | A round clay column, clay screens with benches, a strip of garden, a white car with no badge |
| Street | z 5.46 to 9.66, the whole width | Ceramic tiles of 42 cm with flowers and rings, a running wave at both sides |
| Grass | everywhere else | Up to 78,000 three-sided strands (34,000 on phones) in purples |
| Star | 150 m away, 30° above the horizon, front left | Seven points, stitched yarn |
| Rockstar | starts at −2.6, 4.7, in front of the gate | 1.5 m tall here |

### Rooms

| Room | Floor | Inside |
| --- | --- | --- |
| Lobby | 0 m | Walnut front door, bench, palm, planting beside the first stair |
| Living room | 3.6 m, 7.6 m high | Walnut slat wall with a television and a floating console, corner sofa in linen, round marble table, arc lamp, large rug, two big leaf plants, tall panels with lines of light |
| Garden court | 3.6 m, behind glass | Small trees and plants between lines of light |
| Kitchen and dining room | 3.6 m | Walnut wall with two ovens, glass cupboards, marble worktop and steel fridge, black marble island with four stools, table for eight with a double ring lamp, petal screen of clay |
| Gallery and landing | 7.1 m | Open to the living room, leather bench, plants, the last stair |
| Bedroom | 7.1 m | Bed with a panel headboard, duvet and throw, two nightstands with lamps, walnut slats, curtains, ceiling fan |
| Bathroom | 7.1 m | Hanging washstand with three real mirrors, open shower behind glass, toilet, niche with bottles, plant |
| Front balcony | 7.1 m | Glass rail and nine pots over the street |
| Back balcony | 7.1 m | Two rattan chairs, a small round table, plants |
| Roof terrace | 11.5 m | Two walnut sofas, table of dark glass, corner planter, palms, petal screen |
| Roof room | 11.5 m | Desk with books and a vase |

Three stairs join the floors: 22, 21 and 26 steps. Seven doors and gate leaves swing open when somebody comes near.

## Materials

| Where | Materials |
| --- | --- |
| Outside | Poured concrete with pores and stains, two kinds of stucco, burnt clay, black granite, brushed metal |
| Floors | Polished marble tiles that mirror the room, stone tiles in the bathroom, a darker deck on the terrace |
| Wood | Walnut, oak, espresso, all with grain that follows the board |
| Stone | Black marble with copper veins, white marble with grey veins, terrazzo pots |
| Cloth | Linen, woven wool, soft pile, leather, sheets that were dropped by a cloth simulation |
| Shiny things | Steel, chrome, brass, bronze, glazed ceramic, dark glass, mirrors |

Every surface is a formula that is painted once when the page opens. There are no picture files in the page.

## Colour

| Where | Colours |
| --- | --- |
| Sky and ground | Black overhead, deep violet to purple at the horizon. Grass from violet to lilac |
| House | Sand, taupe and grey brown, with burnt orange clay and walnut |
| Lamps | Warm white, a little deeper in the lines of light and nearly amber in the lampshades |
| Accents | Green leaves, dark red leaves at the street, a few red flowers |

The house stays warm and the world around it stays violet, so the windows pull the eye in.

## Light

| Light | Details |
| --- | --- |
| House lamps | 232 of them: 86 lines, 127 ceiling lamps, 19 bulbs. Their light was worked out beforehand with path tracing, up to five bounces, and is stored in the page |
| Star | Nearly white with a warm touch (`#fff3ea`), strength 2.5, from the front left. It throws the moving shadows |
| Shadows | One shadow picture of 4,096 by 4,096 (2,048 on phones), sharp at the foot and softer with distance |
| Sky | A faint purple fill from the painted sky |
| Reflections | Floors and bathroom mirrors draw the room a second time. Everything else reflects a picture taken from the middle of its room |

The Rockstar, the grass and the tiles take on the light of the lamps they stand near.

## Sky and wind

The sky is one long painting on the inside of a ball. One brush lays about 420 strokes every second. Nothing is wiped away, so new strokes slowly cover the old ones. One wind moves the grass: broad gusts, two sizes of whirls inside them, and a fast flutter on top. The leaves in the house and on the terrace sway a little too.

## Playing

| Input | What it does |
| --- | --- |
| W A S D or arrows | Walk, 1.35 m a second |
| Shift | Run, 3.3 m a second |
| Space, C | Jump, crouch |
| 1 to 9 | Wave, dance, clap, stretch, crack knuckles, bow, balance, look around, middle finger |
| Drag | Look around, not inverted |
| Scroll | Zoom, from 78° to a 7° telephoto |
| Shift + scroll | Aperture |
| V, or the Photo button | Goes through six set views: front, living room, kitchen, bedroom, bathroom, terrace |
| F, or the button | Free camera on and off |
| On a phone | A stick on the left, a jump button, drag to look, pinch to zoom |

The camera follows at 3.5 m, and at 2.35 m indoors. It moves closer when a wall is in the way.

## The six set views

| View | Camera at (x, y, z) | Turned to | Angle of view |
| --- | --- | --- | --- |
| Front | −0.4, 5.7, 27 | straight at the house | 36° |
| Living room | −2.03, 4.98, 2.13 | 12° left | 50° |
| Kitchen | 1.88, 5.12, −23.16 | back towards the street, 36° to the right | 42° |
| Bedroom | −1.27, 8.37, −12.49 | 46° left | 55° |
| Bathroom | 1.16, 8.48, −12.31 | 25° right | 44° |
| Terrace | −1.77, 13.42, −10.21 | towards the street, 25° to the left of it | 42° |

These cameras never tilt. The lens is shifted up or down instead, so walls stay upright, as in photographs of buildings. Some of them stand behind a wall, and the lens leaves out everything nearer than the room. While a view is up, the camera breathes a little and the focus walks from the back of the room to the front and home again.

## Free camera

| Input | What it does |
| --- | --- |
| W A S D | Fly. Shift is faster |
| E or Space, Q or C | Up, down |
| Drag | Look around, not inverted |
| Pointer on something | The focus goes there |
| Scroll, Shift + scroll | Zoom, aperture |

## Hands-free camera

After three seconds without input, or when the mouse leaves the window, somebody else holds the camera. It moves like a curious person with a camera on the head: it looks at the picture its own lens makes, notices what stands out, walks up to it, moves round it, leans in on a detail and moves on. Any input gives the camera back.

| Setting | Value |
| --- | --- |
| Angle of view | 18° to 56° |
| Height | 1 to 2.7 m above the floor |
| Movement | Hand shake, a bob with every step, soft starts and stops |
| Focus | Slides from one subject to the next, in front or far away |

## Lens

| Setting | Value |
| --- | --- |
| Depth of field | Up to 110 samples for every dot (48 on phones). Shallow, but the background stays readable |
| Aperture | Starts at f/2.8 |
| Finish | Glow around lamps, a film curve, darker corners, light grain |
| Size | Drops by itself when the device is slow |

## Objects

Each of the 46 pages in [`objects/`](objects/) shows one thing alone, on a stone plinth with its own lamps, under the same sky. Drag turns it, scroll zooms, Shift and scroll changes the aperture, and after three seconds without input the camera moves by itself.

It was tested by running its own code without a screen and without a graphics chip: all six views, every object page, and the walk from the street to every floor. The speed on a normal computer, touch and phones have not been tested yet.
