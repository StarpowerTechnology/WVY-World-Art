# Grass in the wind: scene and camera

A small patch of grass, cut out of the ground with its soil, roots and slate, floats in the air. Gusts cross it as visible waves, with eddies spinning off their sides. Low, warm sun shines through the blades. Behind it, a sky keeps being painted in brush strokes, with clouds of wound wool.

![Preview](preview.jpg)

All lengths are in metres. The patch stands at the origin, and y is up.

## Scene

| Part | Details |
| --- | --- |
| Patch | About 2.4 across, an uneven square with rounded corners, a few centimetres higher in the middle |
| Grass | 46,000 blades on a computer, 21,000 on a phone, in 900 tufts. Ordinary, short, thread-like, long and old dry blades, plus a fringe that hangs over the rim |
| Seed stems | 44, each 0.36 to 0.53 tall, with 46 seeds in a golden-angle spiral |
| Soil | About 0.155 deep, dark at the top, with moss creeping over the lip |
| Slate | About 0.13 of split layers below the soil, each about 0.0155 thick, with rust streaks |
| Pebbles | 46: 26 along the rim, 20 stuck in the cut earth |
| Roots | 210, hanging 0.04 to 0.24 down |
| Pollen | 150 specks on a computer, 90 on a phone, carried by the same wind |
| Sky | A canvas of up to 6144 by 3072 pixels. A first coat of 9,500 strokes, then 210 new strokes a second, never finished |
| Clouds | 7, each made of 9 to 12 balls of wool, 26 to 36 away |

There are no downloaded models or image files. All shapes and surfaces are code.

## Wind

| Layer | What it does |
| --- | --- |
| Mean wind | Strength and direction wander. It drops into lulls and picks up again |
| Eddies | A real 2D turbulence simulation on a 64 by 64 grid, 5 across, 60 steps a second. It drifts with the mean wind |
| Gusts | Up to 8 at once, with a sharp, ragged front and a slow tail. They cross at about 1.9 a second and shed pairs of spinning eddies |
| Fine turbulence | Two sizes of noise smaller than the grid, stronger when the wind is stronger |

Every blade answers with two damped springs, one for the whole blade and one for the tip. Short blades are sheltered by tall ones. The pollen, the seed stems and the handheld camera feel the same wind.

## Light

| Light | Setting |
| --- | --- |
| Sun | Direction (-0.50, 0.50, -0.78), about 28 degrees up. Colour (1.0, 0.82, 0.56), strength 4.3. Behind the patch in the opening view |
| Shadows | One map, 2048 pixels on a computer and 1280 on a phone, 5 soft samples |
| Light through the blades | Yellow green, up to half as strong as direct light |
| Sky light | Blue green from above, very little deep between the blades, more near the rim |
| Shine | A long, narrow highlight along each waxy blade, which is why a gust flashes |

## Film

When nobody touches the controls, the camera is held by someone who watches the wind. There is no fixed order. The next shot is chosen by how long ago it was last used and by how strong the wind is: gust and overhead shots in strong wind, small things in a lull. The first shot is always *wide*.

Distance is from the centre of the patch. Lens is the vertical field of view. The aperture starts at f/2.8 and is multiplied by the last column. Every shot runs up to 2.5 seconds longer than listed.

| Shot | Length | Distance | Height | Lens | What it does | Focus | Aperture |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wide | 9 s | 3.5, moving closer | 0.50, rising | 40° | Slow walk round the whole patch | Centre of the patch | × 1.5 |
| Gust | 8 s | 2.15 | 0.44 to 0.60 | 34° | Follows the strongest gust across the grass | On the gust | × 2.3 |
| Above | 8.5 s | 1.75 | 1.5, rising | 42° | Looks down, where gusts show as bands | On the gust | × 1.3 |
| Seed | 9 s | 0.72 outside the stem | Near the seed head | 19° | Motion tracking on one swaying seed head | On the seed head | × 1.0 |
| Rack | 9.5 s | 1.82 | 0.30 | 25° | Two seed heads, one near, one far | Near, then far at 3.1 s, near again at 6.6 s | × 0.8 |
| Sky | 9 s | 1.62 | 0.10 | 44° to 34° | From the grass up to a wool cloud | Grass at 0.95, then the cloud at 4 s | × 0.9 |
| Earth | 8 s | 0.95 outside the rim | 0.14 | 27° | Along the cut soil, slate and roots | On the cut edge | × 1.1 |

- **Glance:** when a strong gust arrives during a seed, rack or earth shot, the camera looks up at it for up to 1.7 seconds, then goes back.
- **Handheld feel:** slow breathing, small corrections, and extra shake when a gust reaches the camera.
- **Movement:** springs, no cuts. The camera walks round the patch, never through it, and turns at most 60 degrees a second.
- **Depth of field:** from true depth, 96 samples on a computer and 46 on a phone. There is a wide sharp zone, and the sky always stays readable.
- **Finish:** light bloom, soft vignette, a neutral tone curve, a little extra colour and very fine grain.
- **Phones held upright:** the lens gets wider and the camera steps back, so the patch fits.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Hover | Focus on that spot |
| Scroll | Zoom from wide (78°, 15 mm) to telephoto (5°, 275 mm) |
| Shift + scroll | Aperture, f/1.2 to f/22 |
| W A S D or arrow keys | Move; hold Shift to go faster |
| E or Space, Q or C | Up, down |
| Touch | Drag to look, stick to move, pinch to zoom, two fingers to rise or slide, tap to focus, slide on the f-number for aperture |

After 3 seconds without input, or when the pointer leaves the window, the automatic camera takes over again from where you are.

## If the picture is lost

A browser can take the graphics chip away from a page, for example after sleep or with many scenes open. The scene notices this, and also an empty picture or a wrong number, and grows again by itself in a moment. In free camera mode you keep your place, lens and aperture. The 3D library is asked for from three different sources, so one that is down does not stop the page.
