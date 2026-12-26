# The mandarin: scene and camera

A young woman sits in a café on a sunny afternoon and peels a mandarin. Her right hand holds the fruit, her left hand pulls away one long strip of peel. She looks down at it, blinks, looks up to the side with a small smile and goes back to peeling. Sun falls through leaves outside the window and lies in small patches on her cheek and hand. Behind her the room is a blur of garden, dark wood, red seats and warm lamps.

![Preview](the-mandarin-preview.jpg)

She is invented, not a real person. One unit in the code is 10 centimetres. y is up. The centre of the fruit is the origin, and the camera stands on the +z side.

## Scene

| Part | Details |
| --- | --- |
| Woman | Head turned about 38° toward the fruit and 20° down, eye level at (1.84, 1.10, −0.95). 138,000 triangles in the head. Lids, smile and brows move |
| Hair | 12,620 guide strands of 18 points, each drawn three times on computers and once on phones. Side parting, loose knot, seven free locks, fine short hair at the edge |
| Right hand | Holds the fruit. 17 joint angles solved so the fingertips land on it |
| Left hand | Thumb and finger closed at (0.62, 0.30, 0.36). Turned 23° down around that point |
| Nails | Dark raspberry polish, chipped at the tips |
| Mandarin | Radius 0.335, a little flat. Three shells of peel, ten segments, a white star and threads |
| Peel | One spiral band, 0.74 radians wide. The loose strip runs from the tear to the fingers, then hangs and curls |
| Jumper | Very dark green knit, rolled collar with 96 ribs, ribbed cuffs of 7 cm, soft folds in the sleeves |
| Fern | 15 fronds with 80 small leaves each, at the left edge and nearer the lens side of the room |
| Café | A flat painting, already out of focus, that always faces the lens. Bright window with bars, garden, pale statue, dark ledge, red seats, two guests, small lamps |

The body, skin photo and lash shapes come from the free MakeHuman project and its CC0 asset library (Data Collection AB, Joel Palmius, Jonas Hauquier). Everything else is code.

## Light

| Light | Details |
| --- | --- |
| Sun | Warm white, about 37° high, from the front left. It passes a pattern of leaves that lets about a fifth through and moves slightly |
| Window | Large and cool white, from the left. The main soft light |
| Garden | Behind her on the left. Draws the bright rim on hair and shoulder |
| Ceiling, wood, seats | Weak and warm. More than 20 times darker than the window |
| Bounce | One traced bounce per sample, plus an estimate for the rest. The orange tints the fingers |

## Film

10 seconds, 24 pictures a second, 1280 by 720. The renderer drew 12 pictures a second at 960 by 540, with 12 samples each. Then the noise was cleaned along the movement, the pictures between were filled in, and the film was scaled up.

| Shot | Seconds | Lens | What it does |
| --- | --- | --- | --- |
| 1 | 0 to 3 | 9° | Hands and the lower half of her face. Slow push in. Focus on the hands |
| 2 | 3 to 7.3 | 15° | The whole picture. She looks up and smiles. Focus slides from the hands to her eyes |
| 3 | 7.3 to 9.9 | 7.5° | Close on the fruit. The strip hangs free |

The camera stands about one metre away and drifts a millimetre or two, as if held. The angles are vertical. The opening of the lens is 3 cm wide in the live version.

## Live version

“Run it live” starts the renderer on your own graphics chip. It draws one sample at a time, waits until the chip is done, and picks a size that keeps the page responsive. It closes itself if the device is too slow. It has not been tested on many devices.

| Input | What it does |
| --- | --- |
| Drag | Look around, not inverted |
| Click, then scroll | Zoom |
| Shift + scroll | Aperture |
| Hold still | Stops the action and lets the picture get clean |
| Shot, view and layer buttons | Hands, eyes or peel. Clay, directions, wire, X-ray. Sun, room, bounce, scatter, pores, lens and film finish on or off |

After three seconds without input the camera glides back to the film.

## Picture

Glow around bright spots, a film curve with soft darks and long lights, colour pulled back to 88 %, darker corners, and grain that is strongest in the middle greys.
