# RA$CO 360: scene and camera

A Christmas present. He sits on a leopard couch in snowy purple grass, smokes and watches his music videos, then skates a yarn board past a wall that says HOUSTON while a writer in the sewer sprays a wool cloud with 360 on it. His skin is ceramic tile, his eyes are liquid color and the sky never stops being painted.

![Preview](rasco-360-preview.jpg)

## Scene

Positions are x, y, z in metres. The couch faces +z and the street runs behind it.

| Part | Where | Details |
| --- | --- | --- |
| Him | 0, 0, 0 | Tile skin with gold grout, liquid eyes, 3,654-stitch beanie, 58 locs, lime ripstop puffer with navy lining, white tee, charcoal denim, pink suede sneakers |
| Couch | 0, 0, 0 | 2.4 wide, 26 layers of leopard fur, gold feet, houndstooth throw from a cloth simulation, open book, marble remote |
| Skateboard | -0.8, 0.13, 0.35 when parked | 0.84 long, 3,888 stitches, RA$CO on top and underneath |
| TV | 1.45, 0, 2.95, turned to him | Screen 1.86 by 1.05, steel frame, black marble stand, fluted glass doors, heat-tinted titanium legs |
| Zebra rug | 0, 0, 1 | 3.5 by 2.5, 12 layers of short fur |
| Christmas tree | -3.05, 0, -1.25 | 3.9 tall, 5,862 stitches, 66 lights, baubles, gold star, four presents |
| Pumpkins, pine cones | Both ends of the couch | Eight pumpkins in white marble, gold, fire opal, velvet and jade, seven cones |
| Stones | In the grass, both sides | Malachite, terrazzo, cut diamond, black marble, jade |
| Street | z from -3.3 to -7.9 | Basalt with marble paint, gold marble curbs, terrazzo sidewalk |
| Wall | Front at z -9.6, x from -1.7 to 10.9 | Slate, cobblestone, damascus steel, sprayed sunset, seven letters in seven materials, velvet brick wing |
| Sewer writer | -0.35, 0, -4.15 | Crocodile hood and glove, foil can, damascus lid, 65 wool balls, liquid chrome 360 |
| Trees | Ten, 6.4 to 9.4 tall | White marble bark, 510 crocheted leaves each |
| Grass | Out to 33 from the middle | 125,000 blades, 68,000 on phones, snow on about one in five |
| Snow | A 26 by 11 box round the camera | 5,200 crocheted flakes, 2,600 on phones |
| Sky | Dome | 11,000 strokes in the first coat, then about 300 new ones a second. Nine wool clouds |

About 4.4 million triangles in all. No downloaded models or textures; only the two videos are files.

The lettering, the picture on the wall and the sewer writer are new designs made for this scene, inspired by the album cover.

## Light

| Light | Setting |
| --- | --- |
| Key | Directional, `#ffe2c0`, 3.9, from the front left and above, soft shadows that widen with distance. The shadow box is 13 wide and follows him |
| Rim | Directional, `#ff5ac8`, 2.2, low from behind on the left |
| Cool fill | Directional, `#6a8cff`, 0.8, from behind on the right |
| Sky and ground | Hemisphere, `#bfc8ff` above, `#7a3a90` below, 0.7 |
| Surroundings | Reflections come from the same colors as the painted sky |
| TV | A lamp that takes the average color of the video five times a second |
| Christmas tree | A small warm lamp, `#ffb060` |
| Finish | Neutral tone mapping, light bloom, soft vignette |

## What he does

- **Watching:** he looks at the TV, sometimes at you, nods and taps a foot. The nod is stronger while a video plays.
- **Smoking:** a 14 second cycle. The hand rises, the ember glows while he pulls and the lids drop, the hand sinks, he tips his head back and breathes out.
- **Skating:** laps of the street at 3.8 metres a second. He pushes, does a kickflip in front of the camera, leans through the turn and does a 360 shove-it in front of the wall.

## Film

74 seconds, then it starts again. The camera moves on eased dollies, cranes and tracking moves with no shake. Lens is the 35 mm equivalent used in the code.

| Time | Shot | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | Open | Low in the grass, rising toward the couch | Grass, him, the wall, him | 25 to 33 |
| 9 s | Smoke | Arc in front of him, close | Hand, then face | 35 to 42 |
| 19 s | Cover | At the curb, laid out like the album cover | Writer's eyes, cloud, kickflip, letters | 25 to 22 |
| 27 s | Track | Rolls ahead of him along the street | Sneakers, then face | 26 to 30 |
| 36 s | Wall | Travels along the letters with him | N, then him | 26 to 22 |
| 43 s | Tree | From the gold star down to him | Star, then face | 32 to 34 |
| 50 s | Eyes | Very close, slow arc | Eyes | 44 to 50 |
| 57 s | Over the shoulder | From behind the couch to the TV | Beanie, then screen | 26 to 32 |
| 65 s | Crane | Back and up until everything is in view | Him | 35 to 25 |

On upright phones the lens opens wider and the cover shot has its own framing.

## Controls

| Input | Does |
| --- | --- |
| Drag | Look round, not inverted |
| W A S D, Q, E, Shift | Move, down, up, faster |
| Scroll or pinch | Telephoto zoom |
| Shift and scroll | Aperture |
| Point or tap | Focus there |
| Three still seconds, or the cursor leaves | The film glides back in |
| Skate, Sit down | Switches what he does |
| Watch TV, Play, Pause, Next | The videos. The first touch turns the sound on |
