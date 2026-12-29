# Yarn neighborhood: scene and camera

A small patch of land floats in a painted sky. Two houses knitted from yarn stand on it, one with one story and one with two, both fully furnished. Purple grass moves in a turbulent wind, and a street of hand-painted ceramic tiles runs along the front. A stitched star with seven points hangs in the sky. It is the only light outside, so everything throws a long shadow away from it. You walk around as the WVY Rockstar.

![Preview](yarn-neighborhood-preview.jpg)

One unit in the code is one metre. y is up. x runs along the street to the right, z runs from the back garden to the street. Both houses face the street.

## Scene

| Part | Place (x, z) | Details |
| --- | --- | --- |
| Land | x −15.5 to 15.5, z −8.5 to 13.6 | Rounded corners, gentle lumps, knitted sides with a purple and a gold rope round the edge |
| One-story house | x −11.8 to −1.8, z −4 to 4 | Coral stitches with raspberry hearts, a plum foot, a raspberry and plum roof. Walls 2.95 m high, ridge 4.9 m |
| Two-story house | x 2.2 to 11, z −4 to 4 | Teal stitches, zigzag waves below, white diamonds above, a round stained glass window in the gable. Upper floor at 3.16 m, ridge 8.5 m |
| Street | z 7 to 11.6, the whole width | Tiles of 42 cm with flowers and rings, a wave at both sides, golden tiles in the middle, glazed kerbs |
| Paths | x −7.05 and 4.1 | Tiles from the street to each front door |
| Grass | everywhere else | 120,000 three-sided strands of yarn (52,000 on phones) in six purples |
| Clouds | 8 to 16 m up | Nine clouds of six to nine stitched wool balls (six clouds on phones). They breathe, roll and drift, and never cover the star |
| Star | 150 m away, 30° above the horizon, front left | About 40 m across, traced from the drawing that came with the prompt |
| Rockstar | starts at 1.2, 6.1 | The model and the motion from the file that came with the prompt, 1.5 m tall here |

### One-story house

| Room | Walls | Inside |
| --- | --- | --- |
| Living room | apricot chevrons | Raspberry velvet sofa, denim armchair with golden arms, malachite table, record player with zebra speakers, leopard rug, stained glass lamp |
| Kitchen | green and white check | Purple corduroy cupboards with quartz doors, black marble top, steel stove, strawberry fridge, gold marble table on a birch trunk, two chairs, honeycomb lamp |
| Bedroom | lilac hearts | Bed with velvet headboard, nylon quilt and houndstooth throw, two nightstands, peacock wardrobe, corduroy dresser, guitar and amp, zebra rug, pink wool lamp |
| Bath | pale blue scales | Gold marble bathtub with bubbles, washbasin, round mirror that reflects, toilet with knitted covers, towel, frosted lamp |

### Two-story house

| Room | Walls | Inside |
| --- | --- | --- |
| Living room | rose stripes | Teal corduroy sofa, pink nylon armchair, crystal table, basalt fireplace with plasma flames, bookshelf, peacock sideboard, zebra rug, fire opal lamp |
| Bath | teal scales | Fluted glass shower, stained glass washbasin with a jade bowl, mirror, toilet, frosted lamp |
| Stair | | 15 knitted steps with a purple runner, railing of cords, crystals on the posts |
| Landing | golden dots | Nylon bench, leopard runner, honeycomb lamp |
| Pink bedroom | small lightning bolts | Bed with stained glass headboard and leopard throw, nightstand with a lava lamp, quartz wardrobe, desk, pouf, stained glass lamp |
| Blue bedroom | stars | Bed with denim quilt and zebra throw, nightstand with a lava lamp, denim dresser, beanbag, blue leopard rug, diamond lamp |

The windows have cloth curtains with folds, held back by cords. The front doors swing open when somebody comes near. Loops of wool rise from the chimneys.

## Colour

| Where | Colours |
| --- | --- |
| Sky | Black overhead, then deep violet, down to purple at the horizon, with a few pink strokes |
| Ground | Deep violet to lilac grass, with a hot pink blade here and there |
| Houses | Coral, raspberry and gold on the left. Teal, white and pink on the right |
| Street | White glaze with cobalt, plum and teal, gold in the middle |
| Star | White wool, black rope |

Purple covers the sky and the ground, so the two warm and cool houses stand out from it. Gold comes back everywhere in small amounts: rope, sills, knobs, tiles.

## Light

| Light | Details |
| --- | --- |
| Star | Nearly white with a warm touch (`#fff3ea`), strength 5.2, from the front left, 30° above the ground. The only light outside |
| Shadows | One shadow picture of 4,096 by 4,096 (2,048 on phones). A shadow is sharp where it touches its object and gets softer with distance |
| Sky | The painted sky and a faint purple fill (0.62) keep the shadows violet instead of black |
| Beams | Rays spread from the star and break on roofs and clouds |
| Lamps | One in each of the nine rooms. Their light stops at the walls of the house, so it never reaches the garden |

## Sky

The sky is one long painting, up to 8,192 by 2,048 dots (4,096 by 1,024 on phones), on the inside of a ball. One brush lays about 420 strokes every second, and each stroke needs a little over a second to be drawn from end to end. Nothing is ever wiped away, so new strokes slowly cover the old ones. The strokes turn in a large whorl round the star and in four smaller ones elsewhere.

## Wind

One wind moves all the grass. Broad gusts roll in from the side of the star, two sizes of whirls travel inside them, and a fast flutter lies on top. Each blade bends along its whole length and keeps that length. Blades lie flat round the Rockstar's boots and rise again behind him.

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
| F, or the button | Free camera on and off |
| On a phone | A stick on the left, a jump button, drag to look, pinch to zoom |

The camera follows at 3.5 m, and at 2.35 m indoors. It moves closer when a wall is in the way.

## Free camera

| Input | What it does |
| --- | --- |
| W A S D | Fly. Shift is faster |
| E or Space, Q or C | Up, down |
| Drag | Look around, not inverted |
| Pointer on something | The focus goes there |
| Scroll, Shift + scroll | Zoom, aperture |

## Hands-free camera

After three seconds without input, or when the mouse leaves the window, somebody else holds the camera. It moves like a curious person with a camera on the head: it looks at the picture its own lens makes, notices what stands out, walks up to it, moves round it, leans in on a detail, glances at something that passes, and strolls on. It has no list of targets and no fixed path. Outside it roams round the gardens and the street. In a room it stays in that room.

| Setting | Value |
| --- | --- |
| Angle of view | 18° to 56° |
| Height | 1 to 2.7 m above the floor |
| Movement | Hand shake, a bob with every step, soft starts and stops |
| Focus | Slides from one subject to the next, in front or far away |

Meanwhile the Rockstar stands, breathes, and now and then waves, stretches or dances.

## Lens

| Setting | Value |
| --- | --- |
| Depth of field | Up to 110 samples for every dot (48 on phones), with the blur worked out from its real distance |
| Aperture | Starts at f/2.8. The background stays readable |
| Finish | Glow around bright spots, a film curve, darker corners, light grain |
| Size | Drops by itself when the device is slow |

It was tested in a browser on a computer, with mouse and keys, through every room and up and down the stair. That computer has no graphics chip, so the speed on a normal computer has not been measured. It has not been tested on a real phone.
