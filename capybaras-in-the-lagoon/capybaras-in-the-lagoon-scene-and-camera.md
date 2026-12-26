# Capybaras in the lagoon: scene and camera

Six stitched yarn capybaras relax at a tropical lagoon. They have rough golden-brown fur, square noses and sleepy eyes. Two soak in the water up to their necks, and the others lie, stand and sit on the bank. Five pups walk in a line along the water. A small yellow bird stands on the largest one's head. Tall palms and purple water hyacinths surround the calm water. The sun stands in a sky of mango, pink and turquoise brush strokes.

![Preview](capybaras-in-the-lagoon-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Capybaras | Six: two in the water, two lying, one standing, one sitting. The largest is scaled 1.24 |
| Pups | Five in a line, scaled 0.36 to 0.40 |
| Yellow bird | One, on the head of the largest |
| Lagoon | Calm knitted water |
| Water hyacinths | About 130 plants in 13 rafts |
| Palms | 13, from 3.7 to 7 units tall |
| Bank | Sand, wet at the edge, with grass and pebbles |
| Woods and hills | 90 round bushes and a rose coloured ridge 48 away |
| Sun | At 7, 16, -60, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 11.7 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| golden | `#ad7a47` `#bd8c56` `#996937` `#cb9f68` `#8d5f35` |
| dusk1 | `#80583a` `#714c31` `#8d6644` |
| snout | `#7c5238` `#6d4630` `#8b5f42` |
| pad | `#3a2a24` `#473530` |
| jet | `#17110f` `#221916` |
| sunny | `#ffd22e` `#ffc514` `#ffe052` `#fbbd12` |
| olive | `#b79b2a` `#a08a2c` `#c9ad3a` |
| sandC | `#c98f5e` `#d9a470` `#b97f50` `#e3b581` |
| turf | `#8fa844` `#a5ba52` `#7a9640` `#b9c966` |
| wetS | `#8a5c3e` `#7b5036` |
| frondC | `#5f9c3e` `#76b24c` `#4c8636` `#93c65c` |
| leafH | `#5fa544` `#75ba50` `#4b8f3a` `#8ccb62` |
| lilac | `#a37be0` `#b893ee` `#8f64d2` `#c9acf5` |
| eyeH | `#ffd84a` |
| bulbC | `#b9d47c` `#a5c566` |
| Sky, horizon to top | `#ffb545` `#ffa352` `#ff9490` `#f79fbd` `#a5cfcf` `#4cc3c6` `#22a3b5` |
| Sky near the sun | `#fff0b0` `#ffcf66` |
| Accent strokes | `#ffd08a` `#ffb3c4` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#ffe9c2`, intensity 3, from (-4,8,6), 2048 px soft shadows |
| Fill light | `#ffc3c0`, intensity 1.4, from (6,4,-3), no shadow |
| Sky and ground light | `#ffe6d6` above, `#8b7a5a` below, intensity 1.7 |
| Fog | `#f3cbb0`, from 14 to 56 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Breathing:** every capybara breathes slowly, each in its own time.
- **Ears:** one ear flicks at a time, ten times in 66 seconds.
- **Lids:** droop and close now and then.
- **Pups:** walk from left to right. The third slips in at 36.4 and climbs out at 53.
- **Bird:** hops, tilts its head, pecks and sings, and looks into the lens at the end.
- **Gnats:** 44 specks dance over the bank.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera pulls back from the bird, then drifts past each calm face: the two in the water at 15 and 21 seconds, then the ones on the bank. An ear flicks now and then. At 36 a pup slips into the water with a plop, and nobody else moves. The film ends on the bird.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 5, 1.08, 0.5 | Yellow bird | The bird's eye | 20° |
| 6.4 s | 0.95, 1.04, 5.31 | The group | Standing capybara | 45° |
| 12 s | -2.64, 0.49, 3.82 | First soaking capybara | First soaking capybara | 36° |
| 16.5 s | -2.28, 0.34, 3.18 | First soaking capybara | First soaking capybara | 32° |
| 21.5 s | -1.18, 0.34, 2.87 | Second soaking capybara | Second soaking capybara | 32° |
| 27.5 s | 0.12, 0.5, 1.21 | Lying capybara | Lying capybara | 34° |
| 32 s | 2.04, 0.69, 0.87 | Standing capybara | Standing capybara | 36° |
| 35.8 s | 1.56, 0.61, 2.11 | Line of pups | The third pup | 40° |
| 41 s | 1.76, 0.5, 1.88 | Line of pups | The third pup | 36° |
| 46.4 s | 2.77, 0.71, 1.22 | Sitting capybara | Sitting capybara | 34° |
| 52 s | 3.26, 0.7, 1.51 | Largest capybara | Largest capybara | 36° |
| 57.6 s | 5.16, 1.11, 0.77 | Yellow bird | The bird's eye | 25° |
| 66 s | Back to the start | Yellow bird | The bird's eye | 20° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the sun (7.6 s), water hyacinth (12.8 s), water hyacinth (23.6 s), palms (29 s), the sun (48.8 s). The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
