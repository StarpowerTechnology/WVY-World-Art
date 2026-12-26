# Pelicans diving for fish: scene and camera

Three brown pelicans with gray-brown wings, dark feather fingers, chestnut necks edged in white, cream heads, pale eyes and long bills with orange-red tips. They glide in a line just above a turquoise swell, and the wingbeats pass down the line from the first bird to the last. They climb, then each one tips over, folds its wings back and plunges, throwing up a tall white splash while small silver fish leap out of the way. The first bird comes up with its pouch stretched wide, water pouring from both sides of the bill, then lifts its bill and swallows, with its wings folded flat along its sides. The other two dive behind it. They run along the water to take off and find their line again. A sandbar and mangroves on arched roots pass in the distance. The sky is salmon, gold and soft blue strokes.

![Preview](pelicans-diving-for-fish-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Pelicans | Three, each about one unit from chest to tail with wings 3 units across. They keep a line 2.3 units apart, 0.8 above the water |
| Dive | The leader tips over at 21.2 seconds from 8.4 units up and hits the water 2.15 seconds later. The second follows at 26.3, the third at 28.9 |
| Small fish | Thirteen, skipping at the surface where the leader dives |
| Splashes | 520 white threads for each dive, 120 for each step of a take-off, 340 for the water that runs out of the pouch |
| Sea | Turquoise knitted rows with four waves, up to 0.3 high |
| Coast | A broken sandbar 34 units away and 34 mangroves on arched roots 46 to 52 units away. It repeats every 240 units |
| Sun | At -15, 18, -72, enlarged 7 times. White face, black outline and backing, two tall oval eyes |
| Sky | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 3.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Umber | `#7d6b5c` `#6f5e50` `#8a7768` `#75655a` |
| Silver | `#a79a8c` `#b3a697` `#9b8e81` |
| Long feathers | `#3b322e` `#463c36` `#332b28` |
| Chest | `#5a4a40` `#4f4138` |
| Chestnut | `#8c3a1c` `#7c3016` `#9c4824` `#a24e28` |
| Head | `#fbeecb` `#f6e2ac` `#fff6dc` |
| Neck edge | `#fbf7ee` `#f1ebdf` |
| Bare skin | `#e08a72` `#d47a64` |
| Bill | `#c9b8a4` `#b8a692` `#d8c8b4` |
| Bill tip | `#d8522e` `#c84626` |
| Pouch | `#b0593f` `#a24d36` `#bd674a` |
| Pouch stripes | `#6e5a34` `#7c673c` |
| Feet | `#4a4440` `#554e49` |
| Ink | `#08080a` |
| Iris | `#bfe2f0` |
| White | `#ffffff` |
| Fish silver | `#e4eef6` `#cfdce8` `#f6fbff` |
| Fish back | `#5a7c9c` `#4c6d8c` |
| Mangrove leaf | `#3f7a3e` `#336a36` `#4f8a46` |
| Young leaf | `#7fae52` `#6d9c46` |
| Roots | `#6a4a34` `#5a3e2c` `#7a583e` |
| Dry sand | `#f2d3a4` `#ebc792` `#f8dfb6` |
| Wet sand | `#c79c72` `#b98e66` |

The colours of the sky are set as one formula from the bottom to the top of the view. It is gold at the horizon, then salmon, then pale peach, and turns a soft blue higher up. Cream and pale blue accent strokes are mixed in.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#ffe0b4`, intensity 3.3, from -5, 7.5, 4, with soft 2048 px shadows |
| Fill light | Directional, `#ffe9dc`, intensity 1.6, from 5, 3, 8, no shadow |
| Sky and ground light | Hemisphere, `#c8dcf6` above and `#6aa09a` below, intensity 1.7 |
| Fog | Fades into the painted colours behind it, from 34 to 130 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Glide:** wingbeats start with the leader and pass down the line
- **Climb and dive:** they flap up, tip over, fold their wings back, stretch their necks and fall with growing speed
- **On the water:** the wings fold flat along the sides, the pouch stretches and drains, the bill lifts and the bird swallows
- **Take-off:** they run on the water with a small splash for each step and fly back to their places in the line
- **Travel:** the whole scene moves forward 5 units a second and stops while they fish
- **Sea:** the swell rolls and carries the floating birds
- **Sky:** strokes circle the sun and run sideways further away

## Film

It flies beside the line, moves close to the leader at 6 seconds, climbs with it from 15, and follows it all the way down into the splash between 21 and 24. It waits at the surface for the bird to come up at 25, holds close while the water pours out and the bill tips up at 31, then runs alongside the take-off at 35 and drops back along the line. The film is 60 seconds long and loops.

| Time | Camera at (measured from the animals it follows) | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -1.5, 0.85, 5.1 | The line of birds | The leader | 42° |
| 6 s | 1.75, 1, 2.35 | The leader’s face | The leader’s face | 40° |
| 11 s | 0.2, 1.5, 2.9 | The line of birds | The second bird | 42° |
| 15.5 s | 1.5, -0.55, 3.1 | The diving bird | The leader | 42° |
| 19.5 s | 1.7, 0.75, 2.1 | The leader’s face | The leader’s face | 40° |
| 21.6 s | 0.5, 1.5, 1.7 | The diving bird | The leader | 42° |
| 23.4 s | 0.75, 1, 2 | The diving bird | The leader | 44° |
| 25.2 s | 1.7, 0.75, 2.5 | The leader’s face | The leader’s face | 42° |
| 28.5 s | 1.55, 0.62, 1.8 | Its bill | The leader’s face | 38° |
| 32.4 s | 1.75, 0.7, 1.75 | The leader’s face | The leader’s face | 38° |
| 36 s | 1.7, 0.8, 3.3 | The leader | The leader | 44° |
| 41 s | 2, 1.5, 2.7 | The leader’s face | The leader’s face | 40° |
| 47 s | -2.9, 1.6, 3.3 | The line of birds | The second bird | 42° |
| 53 s | -6.4, 1.8, 2.7 | The line of birds | The second bird | 44° |
| 60 s | -1.5, 0.85, 5.1 | The line of birds | The leader | 42° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at the sun, the mangrove coast, the small fish, the second bird. The head turns first and focus follows about a third of a second later.
- **Handheld feel:** slow sway, a slight roll, and small eye movements that jump and then rest.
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
