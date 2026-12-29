# Sunflower Shootout: scene and camera

Six tiny men in long fur coats have a gunfight on the leaves of a giant sunflower. Two crews of three stand on two big leaves that face each other across a gap, 35 metres above the dirt. Three sports cars are parked at the foot of the stem. One hard light comes from the left, so everything has a bright side and a very dark side. Behind it a blue sky paints itself in brush strokes.

![Preview](sunflower-shootout-preview.jpg)

One unit in the code is one metre to the men. y is up. The foot of the plant is the origin. x runs to the right, and z runs toward the viewer.

## Scene

| Part | Place (x, y, z) | Details |
| --- | --- | --- |
| Sunflower | 0, 0, 0 | 93 m high to the men. 5 main stems, 23 branches, 172 leaves, 23 open flowers, 5 buds, 22,000 hairs. Read off the same photo as Sunflowers, one light |
| Leaf A | height 36, turned 46° to the left | The leaf of the first crew |
| Leaf B | height 33, turned 34° to the right | The leaf of the second crew |
| Leaf C | height 47, in the middle | Arctic starts here and jumps down |
| Leaf D | height 17, to the left | Nobody stands on it |
| Car park | 9, 0, 33 | A flat place in the dirt, about 40 by 28 m |
| Cars | 3.6, 9.4 and 14.9 in x, about 32 in z | Black marble, candy red, holographic silver. 4.9 m long |
| Ground | to the horizon | Bare dirt with a mound at the roots, about 150 large clods, about 3,900 small ones, low hills far away |
| Clouds | about 1 km behind | Six wool clouds of eight balls each, covered with curled yarn |
| Dust | round the camera | 620 specks in a box of air 24 m wide |

The leaves are height maps. A boot always knows how high the leaf is and how it slopes. The men, the leaves and the plant read the same wind, so they move together.

## The men

| Name | Crew | Fur | Hair | Shades | Gun |
| --- | --- | --- | --- | --- | --- |
| Merle | A, leader | Merle in silver, slate and black | Black dreads with gold cuffs, beard | Wide | Zebra rifle |
| Leopard | A | Leopard | Red mohawk | Aviator | Houndstooth submachine gun |
| Arctic | A | White with grey clouds | Dark locks and a black hat, beard | Round | Two gold pistols |
| Oxblood | B, leader | Dark red, gold lining | Long platinum braids, beard | Aviator | Jade pump shotgun |
| Zebra | B | Zebra | Afro | Star | Houndstooth submachine gun |
| Emerald | B | Dyed emerald | Platinum spikes | Wide | Zebra rifle |

- **Body:** a clay-like formula turned into one skin, with 17 bones. Hands and boots are placed by a solver.
- **Coat:** one pattern of 2,537 points. The skirt is real cloth. 105,000 strands of fur grow out of each coat, 30,000 on phones.
- **Extras:** three gold chains with a medallion, belt, rings, crocodile boots with gold soles. Trousers in leather, snakeskin, velvet, ribbed cloth and gold.

## The fight

857 rounds are fired. Each one has a muzzle, a path and a place where it lands. Everything follows from the film's own clock, so any moment can be shown at any speed.

| Film clock | What happens |
| --- | --- |
| 0–10 s | The two crews stand still and look at each other |
| 10 s | Oxblood fires the first round. It hits the leaf at Merle's boots |
| 11–19 s | Everybody shoots, runs for cover, and shoots again |
| 19.8 s | Arctic jumps off leaf C and lands on leaf B at 22.4 s |
| 26 s | Zebra is blown off the leaf and lands on the roof of the holographic car at 28.6 s. The roof caves in and the glass cracks. No blood |
| 25–58 s | Petals fall. The fight goes on and does not end |

Flashes, tracers and smoke don't light the scene. Bullets fly at 78 m a second, slow enough to follow with the eye. Brass shells fall, bounce off the leaf and lie there for 14 seconds.

## Light

| Light | Setting |
| --- | --- |
| Sun | The only light. `#fff0d6`, strength 6.4, from (−1, 0.47, 0.2): from the left, 25° above the ground |
| Shadows | Two maps of the same sun. A sharp one (4,096 px, 2,048 on phones) follows the shot, and a wide one covers the whole plant |
| Sky glow | Hemisphere light at 0.17, blue from above and brown from below. It keeps the dark side barely readable |
| Leaf glow | The men get a very small green and blue bounce, so black shadows still show a face |
| Through leaves and petals | 0.46 for the big leaves, 0.42 for the small ones, 0.55 for petals, always from the sun and its shadow |
| Reflections | The painted sky, only on metal, lacquer and lenses |

## Colour

| Where | Colours |
| --- | --- |
| Sky | `#2a6cb0` at the horizon to `#041440` at the top |
| Plant | Greens, with yellow heads |
| Ground | Dark and light brown, fading into blue far away |
| Strong spots | Red, emerald and white fur, gold, orange tracers |

## Film

20 shots, 81 seconds, then it starts again. The film clock is not the same as real time: some shots run slower.

| # | Time | Film clock | Speed | What the camera does | Focus from → to | Lens |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0–6.8 s | 0–5.6 | 0.8 | Slides low past the cars, then looks up the stem | Silver car → red car | 36→50° |
| 2 | 6.8–12.4 s | 5.4–8.0 | 0.5 | Flies up the plant to leaf A | Stem → Merle and Leopard | 54→32° |
| 3 | 12.4–16.2 s | 7.4–9.1 | 0.45 | Over Merle's shoulder | Oxblood → Merle's fur | 30° |
| 4 | 16.2–18.8 s | 8.3–9.9 | 0.6 | Moves in on Oxblood | Oxblood | 34° |
| 5 | 18.8–20.8 s | 9.0–9.9 | 0.45 | Merle's face from very close, on the dark side | Shades | 30° |
| 6 | 20.8–26.0 s | 9.97–10.3 | 0.065 | Flies beside the first bullet | Muzzle → bullet | 38→46° |
| 7 | 26.0–30.0 s | 11.1–14.6 | 0.9 | Behind Merle, across the gap | Leaf B → Merle | 34° |
| 8 | 30.0–33.6 s | 14.0–16.9 | 0.8 | Runs along with Merle | Merle | 38° |
| 9 | 33.6–36.6 s | 16.0–17.7 | 0.57 | Close to Leopard while he fires | Brass → Leopard | 42° |
| 10 | 36.6–39.8 s | 18.0–20.6 | 0.8 | Emerald in cover | Zebra → Emerald | 42° |
| 11 | 39.8–46.2 s | 18.25–22.55 | 1.1 to 0.56 | Arctic runs, jumps and falls past the camera | Arctic | 46→40° |
| 12 | 46.2–49.2 s | 22.3–24.5 | 0.7 | Low behind the landing | Arctic → Oxblood | 44° |
| 13 | 49.2–52.8 s | 24.4–26.0 | 0.45 | Circles Arctic against Oxblood and Emerald | Oxblood → Arctic | 42° |
| 14 | 52.8–56.4 s | 25.9–26.95 | 0.3 | Zebra is blown off the leaf | Zebra | 44° |
| 15 | 56.4–58.4 s | 26.9–28.35 | 0.7 | Falls with him and looks down | Zebra | 50° |
| 16 | 58.4–62.6 s | 28.2–30.9 | 0.4 to 0.8 | From the dirt: he hits the car | Car roof | 40° |
| 17 | 62.6–66.0 s | 31.4–33.9 | 0.7 | Merle fires toward the camera | Muzzle → face | 40° |
| 18 | 66.0–69.6 s | 34.6–37.6 | 0.8 | Around Oxblood | Oxblood | 40° |
| 19 | 69.6–72.8 s | 39.8–42.2 | 0.75 | Over Arctic's shoulder | Emerald → Arctic | 44° |
| 20 | 72.8–81.4 s | 43.6–51.6 | 0.9 | Flies back until the whole flower is in the picture | Leaf A → flower | 40→44° |

- **Handheld feel:** three slow waves move and tilt the camera a little. Shots that are fired close to it shake it, and so does the crash.
- **Depth of field:** 80 samples from the true depth, 36 on phones. Kept moderate, so the background can be read.
- **Finish:** light glow, darker corners, ACES film curve at exposure 1.02.
- **Phones:** in portrait the lens opens, and two shots move closer to one man.

## Free camera

| Input | Action |
| --- | --- |
| Drag, or move the mouse | Take over. Drag to look around, not inverted |
| Scroll | Zoom, from 95° to a 6° telephoto |
| Shift + scroll | Aperture |
| Rest the pointer on something | Focus there: a man, a car, a leaf or the ground |
| W A S D or arrows, Q, E | Fly. Shift is faster |
| Touch | Drag to look, pinch to zoom, stick on the left to fly, slider on the right for the aperture |

The fight goes on while you fly. After three seconds without input, or when the mouse leaves the window, the film takes over again at the place where the fight is.

## Tested

Every shot was checked as still pictures, wide and in phone shape. Boots stay within two centimetres of the leaf. Dragging, zoom, aperture, stick and the return to the film were tested in code. It has not been played on a real phone, so the speed there is not known. The page lowers its own resolution when it runs slowly.
