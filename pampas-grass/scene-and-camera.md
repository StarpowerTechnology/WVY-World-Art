# Pampas grass: scene and camera

A great tussock of pampas grass stands on a mossy bank in a shallow lagoon, with two more behind it and others fading into the distance. The sun is almost down, and the plumes are lit from behind. Each plume is real fur: thousands of fine hairs that lean, trail and lift in the wind while the heavy stem below sways once every two seconds. Gusts wrinkle the mirror of the water before they reach the plumes, and tear off a little seed fluff.

![Preview](preview.jpg)

All lengths are in metres. The main tussock stands at the origin, y is up, and the water lies at y = 0.

## Scene

| Part | Details |
| --- | --- |
| Tussocks | 21: the main one with 24 plumes, two near ones with 13 and 14, and 18 far ones from 9.5 to 40 away |
| Stems | About 2.3 to 3.3 tall on the main tussock |
| Plumes | 0.62 to 0.88 long, cream, silver and pink. Each near plume is covered with 300 feathers on a computer and 170 on a phone, and every feather carries about 200 drawn hairs |
| Leaves | 6,400 on a computer, 3,000 on a phone, 1.1 to 2.05 long and only 7 to 12 mm wide, folded along a pale rib. Some are dry, some have burnt tips |
| Banks | Mud, moss and straw with a wet rim, and 1,500 short sedge blades (700 on a phone) |
| Wet pebbles | 330 on a computer, 190 on a phone, 10 to 85 mm: granite, slate, jade, black marble with gold veins, terrazzo and a few fire opals |
| Water | A true mirror at half size, with five sizes of waves that run with the wind, clear at the edge and dark further out |
| Far shore | Three lines of land in the haze, 52, 84 and 130 away |
| Sky | Liquid colour folded into itself three times, with ribbons of pigment and thick paint, and the sun disc in it |
| Clouds | 9 of combed wool, each made of 10 to 14 balls of loose roving, 88 to 100 away |
| Seed fluff | 170 on a computer, 90 on a phone. Strong gusts tear it off, and it settles on the water |

There are no downloaded models or image files. All shapes and surfaces are code.

## Wind

| Layer | What it does |
| --- | --- |
| Mean wind | Strength and direction wander, with lulls |
| Eddies | A real 2D turbulence simulation on a 64 by 64 grid, laid out 14 across. It drifts with the mean wind |
| Gusts | Up to 8 at once, with a sharp, ragged front and a slow tail. They shed pairs of spinning eddies |
| Fine turbulence | Noise smaller than the grid, stronger when the wind is stronger |

The movement has three speeds. The heavy stem sways about once in two seconds. The plume at its end follows about twice as fast. Every feather on it has its own spring, faster still, and feels the wind minus the speed of the plume under it, so the fur trails when the plume swings. The leaves, the water, the seed fluff and the handheld camera feel the same wind.

## Light

| Light | Setting |
| --- | --- |
| Sun | Direction (-0.53, 0.205, -0.82), about 12 degrees up. Colour (1.0, 0.60, 0.31), strength 5.2. Behind the plumes in the opening view, behind the camera in the *gold* shot |
| Shadows | One map around the main tussock, 2048 pixels on a computer and 1280 on a phone, 5 soft samples |
| Light in the fur | It soaks in. The shadow is read at five depths, so a plume is bright at its edge and deep in the middle |
| Glow | Strong around the edge of a plume when you look toward the sun |
| Haze | Starts 7 away and takes the colour of the sky |

## Film

When nobody touches the controls, the camera is held by someone who watches the wind. There is no fixed order. The next shot is chosen by how long ago it was last used and by how strong the wind is: gust and overhead shots in strong wind, small things in a lull. The first shot is always *wide*.

Distance is from the main tussock unless the table says otherwise. Lens is the vertical field of view. The aperture starts at f/2.8 and is multiplied by the last column. Every shot runs up to 2.5 seconds longer than listed.

| Shot | Length | Distance | Height | Lens | What it does | Focus | Aperture |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wide | 10 s | 7.6, moving closer | 0.80, rising | 37° | Slow walk round the main tussock | Plumes, 2 high | × 1.9 |
| Gold | 9 s | 5.2 | 0.75, rising | 40° | With the sun behind the camera, so the plumes turn gold | Plumes | × 1.7 |
| Gust | 9 s | 6.6 | 1.1 to 1.9 | 34° | Follows a gust over the water into the plumes | On the gust | × 1.7 |
| Plume | 10 s | 2.75, moving closer | 84 % of the stem | 21° | Motion tracking on one plume | On the plume | × 0.8 |
| Rack | 10.5 s | 3.1 | 1.95 | 27° | A near plume and one on a tussock further away | Near, then far at 3.4 s, near again at 7.4 s | × 0.75 |
| Sky | 10 s | 2.5 | 0.32 | 48° to 42° | From below, plumes against the clouds | Plumes, then a cloud at 5 s | × 1.9 |
| Mirror | 9 s | 6.6 | 0.20, rising | 42° | Low over the water | Water 4.4 ahead, then the tussock at 4 s | × 1.3 |
| Bank | 8.5 s | 2.35 | 0.36 | 30° | Along the bank | Wet pebbles | × 1.1 |
| Crown | 9 s | 4.1 | 3.75 | 38° | Looks down on the plumes | Plume tips | × 1.5 |
| Fluff | 9.5 s | 3.3 | 1.95 | 24° to 19° | Waits at a plume, then follows one seed that lets go | Plume, then the seed | × 1.0 |

- **Glance:** when a strong gust arrives during a plume, rack or bank shot, the camera looks up at it for up to 2 seconds, then goes back.
- **Handheld feel:** slow breathing, small corrections, and extra shake when a gust reaches the camera.
- **Movement:** springs, no cuts. The camera walks round the tussocks, never through them, and turns at most 57 degrees a second.
- **Depth of field:** from true depth, 96 samples on a computer and 46 on a phone. There is a wide sharp zone, and the sky always stays readable.
- **Finish:** light bloom, soft vignette, a neutral tone curve, a little extra colour and very fine grain.
- **Phones held upright:** the lens gets wider and the camera steps back, so the plumes fit.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Hover | Focus on that spot |
| Scroll | Zoom from wide (78°, 15 mm) to telephoto (5°, 275 mm) |
| Shift + scroll | Aperture, f/1.2 to f/22 |
| W A S D or arrow keys | Move at 1.9 a second; hold Shift for 5.5 |
| E or Space, Q or C | Up, down |
| Touch | Drag to look, stick to move, pinch to zoom, two fingers to rise or slide, tap to focus, slide on the f-number for aperture |

After 3 seconds without input, or when the pointer leaves the window, the automatic camera takes over again from where you are.

## If the picture is lost

A browser can take the graphics chip away from a page, for example after sleep or with many scenes open. The scene notices this, and also an empty picture or a wrong number, and grows again by itself in a moment. In free camera mode you keep your place, lens and aperture. The 3D library is asked for from three different sources, so one that is down does not stop the page.
