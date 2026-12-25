# Pink muhly: scene and camera

Ten clumps of pink muhly grass stand on a sand islet in shallow water, just after sunrise. Their flowers are finer than a hair, so together they become a pink haze that glows when the sun is behind it. Gusts darken the water first, then roll through the flowers. River stones lie along the shore, and above it all a sky of liquid colour never stops mixing.

![Preview](preview.jpg)

All lengths are in metres. The islet stands at the origin, y is up, and the water lies at y = 0.

## Scene

| Part | Details |
| --- | --- |
| Islet | An uneven oval, about 6.3 by 3.9 across and 0.20 high, running down to 0.42 below the water. Wind ripples, a dark wet rim, moss, straw and fallen flowers under the clumps |
| Clumps | 10, from half size to a little over full size |
| Flower stems | 1,000 on a computer, 420 on a phone, 0.80 to 1.22 tall times the size of the clump. Each ends in a plume of 36 branches with 4 parts (24 with 3 on a phone) and bristled seeds |
| Leaves | 9,500 on a computer, 4,200 on a phone, 0.40 to 0.70 long, dark green with copper tips. A quarter are short, a tenth are dry |
| Dew | On about one seed in two hundred |
| River pebbles | 900 on a computer, 430 on a phone, 14 to 76 mm, in 8 tints, plain, veined or banded, all wet |
| Granite boulders | 6, half in the sand |
| Water | A true mirror at half size, roughened by the same wind, with lapping foam at the shore and moving light on the sand below |
| Mist | 14 low sheets that drift over the water |
| Far shore | 3 misty ridges and a large pale sun disc |
| Sky | Liquid colour on a canvas of up to 3072 by 1200 pixels. A sixth of it is painted again in every frame |
| Clouds | 7 living blobs, each melted together from 13 balls, 76 to 84 away |
| Loose seeds | 170 specks on a computer, 90 on a phone, carried by the wind and lit by the sun |

There are no downloaded models or image files. All shapes and surfaces are code.

## Wind

| Layer | What it does |
| --- | --- |
| Mean wind | Strength and direction wander. It can drop to about a fifth in a lull |
| Eddies | A real 2D turbulence simulation on a 64 by 64 grid, 11 across, 60 steps a second. It drifts with the mean wind |
| Gusts | Up to 8 at once, with a sharp, ragged front and a slow tail. They start 6.8 upwind, so they are seen coming over the water, and shed pairs of spinning eddies |
| Fine turbulence | Noise smaller than the grid, stronger when the wind is stronger |

Every flower stem answers with two springs. The stem sways slowly, and the nearly weightless branches trail in the moving air. The leaves have a fast tip that shivers. The water, the loose seeds and the handheld camera feel the same wind.

## Light

| Light | Setting |
| --- | --- |
| Sun | 9.5 degrees above the horizon. Colour (1.0, 0.70, 0.40), strength 4.6. Behind the islet in the opening view |
| Shadows | One map around the islet, 2048 pixels on a computer and 1280 on a phone, 5 soft samples |
| Light through the flowers | The haze takes light away with depth, and what comes out on the other side is pink |
| Flower colour | Glowing pink against the sun, deeper magenta with the sun behind you |
| Under water | Dimmed and tinted with depth, with small bright lines that waves gather on the sand |

## Film

When nobody touches the controls, the camera is held by someone who watches the wind. There is no fixed order. The next shot is chosen by how long ago it was last used and by how strong the wind is: gust and overhead shots in strong wind, small things in a lull. The first shot is always *wide*.

Distance is from the middle of the islet unless the table says otherwise. Lens is the vertical field of view. The aperture starts at f/2.8 and is multiplied by the last column. Every shot runs up to 2.5 seconds longer than listed.

| Shot | Length | Distance | Height | Lens | What it does | Focus | Aperture |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wide | 10 s | 7.3, moving closer | 0.62, rising | 37° | Slow walk round the islet | Just in front of the nearest clump | × 1.2 |
| Gust | 9 s | 5.1 | 0.95 to 1.30 | 32° | Follows the strongest gust through the flowers | On the gust | × 1.5 |
| Above | 9 s | 4.7 | 2.25, rising | 40° | Looks down, where gusts show as waves | On the gust | × 1.2 |
| Plume | 10 s | 1.35 from the stem | Near the flower head | 23° | Motion tracking on one swaying flower head | On the flower head | × 1.25 |
| Rack | 10 s | 3.55 | 0.98 | 25° | Two flower heads, one near, one far | Near, then far at 3.3 s, near again at 7 s | × 0.9 |
| Shore | 10.5 s | 1.25 outside the shore | 0.17 to 0.22 | 33° to 38° | Low over the wet stones | Stones, then the nearest clump at 4.8 s | × 1.4 |
| Within | 11 s | Between the clumps | 0.90 to 1.02 | 40° | A walk through the flowers | The nearest clump ahead | × 1.5 |
| Sky | 9.5 s | 4.3 | 0.55 | 42° to 34° | From the flowers up to a blob cloud | Flowers, then the cloud at 4.6 s | × 1.0 |

- **Glance:** when a strong gust arrives during a plume, rack or shore shot, the camera looks up at it for up to 1.9 seconds, then goes back.
- **Handheld feel:** slow breathing, small corrections, and extra shake when a gust reaches the camera.
- **Movement:** springs, no cuts. The camera walks round the islet and turns at most 46 degrees a second.
- **Depth of field:** from true depth, 96 samples on a computer and 46 on a phone. There is a wide sharp zone, and the sky always stays readable.
- **Finish:** light bloom, soft vignette, a neutral tone curve, a little extra colour and very fine grain.
- **Phones held upright:** the lens gets wider, so the islet fits.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Hover | Focus on that spot |
| Scroll | Zoom from wide (78°, 15 mm) to telephoto (5°, 275 mm) |
| Shift + scroll | Aperture, f/1.2 to f/22 |
| W A S D or arrow keys | Move at 1.7 a second; hold Shift for 4.2 |
| E or Space, Q or C | Up, down |
| Touch | Drag to look, stick to move, pinch to zoom, two fingers to rise or slide, tap to focus, slide on the f-number for aperture |

After 3 seconds without input, or when the pointer leaves the window, the automatic camera takes over again from where you are.

## If the picture is lost

A browser can take the graphics chip away from a page, for example after sleep or with many scenes open. The scene notices this, and also an empty picture or a wrong number, and grows again by itself in a moment. In free camera mode you keep your place, lens and aperture. The 3D library is asked for from three different sources, so one that is down does not stop the page.
