# Blue fescue: scene and camera

Sixteen round domes of blue fescue grow on the split top of a slate crag, in the blue hour, with the first copper light coming in low. Their stiff needles hardly sway. They shiver, and the shiver runs over the domes in patches. Dew drops hang on the needle tips and fall when a gust shakes them. All round the ledge lies a sea of cloud made of wool, with a few far summits in it, under a sky of liquid ink, copper and teal.

![Preview](preview.jpg)

All lengths are in metres. The ledge stands at the origin with its top at about y = 0, and y is up.

## Scene

| Part | Details |
| --- | --- |
| Ledge | The split top of a slate crag, about 2.5 to 2.8 across, layers 0.052 thick, with a cliff 5.2 deep |
| Domes | 16: 12 with a radius of 0.12 to 0.27, and 4 young ones of about 0.07, each on a cushion of grit |
| Needles | 90,000 on a computer, 36,000 on a phone. Each is a thin wire 0.8 to 1.3 mm wide with silver-blue wax. 16 % young, 8 % long spikes, 8 % straw |
| Dew | 64 drops on a computer, 44 on a phone, 1.1 to 2.2 mm. They grow, fall when shaken and fly with the wind |
| Flower stems | 34, each with 40 spikelets, standing well above their dome |
| Granite boulders | 7, about 4 to 7 cm in radius |
| Slate shards | 6 split slabs, 0.13 to 0.30 long, stuck upright between the domes |
| Grit | 760 chips of stone |
| Moss and lichen | Moss in the cracks, orange and pale mint lichen, dark wet patches |
| Sea of cloud | Balls of wound wool out to 165 away, heaving slowly, 1.55 below the ledge |
| Far summits | 10 terraced peaks with a dusting of snow |
| Mist | 260 specks on a computer, 130 on a phone, carried by the wind |
| Sky | A dome of liquid colour in ink, pearl, copper and teal, with fine ribs like combed paint |

There are no downloaded models or image files. All shapes and surfaces are code.

## Wind

| Layer | What it does |
| --- | --- |
| Mean wind | Strength and direction wander, with lulls |
| Eddies | A real 2D turbulence simulation on a 64 by 64 grid, 5 across, 60 steps a second. It drifts with the mean wind |
| Gusts | Up to 8 at once, with a sharp, ragged front and a slow tail. They shed a pair of spinning eddies about every 1.1 |
| Shelter | Each dome slows the air behind it, and stirs it. The crown and the windward side feel more wind than the lee side |

Every needle answers with two springs. The needle itself is stiff and hardly moves. Its tip shivers 8 to 13 times a second as soon as the air around it is restless. Half of the shiver is its own and half is shared with its neighbours, so it runs over a dome in patches. The dew, the flower stems, the mist and the handheld camera feel the same wind.

## Light

| Light | Setting |
| --- | --- |
| Sun | Direction (-0.60, 0.285, -0.75), about 16 degrees up. Colour (1.0, 0.56, 0.34), strength 4.6. Copper light from behind and to the side |
| Sky light | Cool blue from the liquid sky. It makes the wax look silver |
| Inside a dome | Nearly black, which gives the domes their round shape |
| Shine | A narrow highlight along each round needle |
| Dew | Each drop shows the world behind it upside down, with one bright point of sun |

## Film

When nobody touches the controls, the camera is held by someone who watches the wind. There is no fixed order. The next shot is chosen by how long ago it was last used and by how strong the wind is: gust and overhead shots in strong wind, small things in a lull. The first shot is always *wide*.

Distance is from the middle of the ledge unless the table says otherwise. Lens is the vertical field of view. The aperture starts at f/2.8 and is multiplied by the last column. Every shot runs up to 2.5 seconds longer than listed.

| Shot | Length | Distance | Height | Lens | What it does | Focus | Aperture |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wide | 9 s | 3.35, moving closer | 0.80, rising | 38° | Slow glide round the ledge | The domes | × 1.5 |
| Gust | 8 s | 2.15 | 0.42 to 0.62 | 28° | Follows the dome that the gust is over | On that dome | × 2.0 |
| Shiver | 8.5 s | 1.95 | Just above a dome | 13° to 19° | Long lens on the shivering needles | Near face of the dome | × 1.0 |
| Dew | 9 s | 1.62 or more | 0.07 above the drop | 9.5° to 7° | Motion tracking on one dew drop | On the drop | × 0.9 |
| Above | 8.5 s | 1.75 | 1.5 | 42° | Looks down on the domes | The dome under the gust | × 1.3 |
| Seed | 9 s | 0.85 outside the stem, moving closer | Near the seed head | 17° | Motion tracking on one swaying seed head | On the seed head | × 1.0 |
| Rack | 9.5 s | 1.85 | 0.30 above the domes | 25° | Two domes, one near, one far | Near, then far at 3.1 s, near again at 6.6 s | × 0.8 |
| Summit | 9.5 s | 1.8 | Just above a dome | 30° to 25° | From a dome to a summit in the sea of cloud | Dome, then the summit at 4.2 s | × 1.7 |
| Slate | 8 s | 0.98 outside the edge | 0.27 above the edge | 27° | Along the broken slate | On the edge | × 1.1 |

- **Glance:** when a strong gust arrives during a seed, summit or slate shot, the camera looks up at it for up to 1.7 seconds, then goes back.
- **Handheld feel:** slow breathing, small corrections, and extra shake when a gust reaches the camera.
- **Movement:** springs, no cuts. The camera glides round the ledge, never through it, and turns at most 60 degrees a second.
- **Depth of field:** from true depth, 96 samples on a computer and 46 on a phone. There is a wide sharp zone, and the sky always stays readable.
- **Finish:** light bloom, soft vignette, a neutral tone curve, a little extra colour and very fine grain.
- **Phones held upright:** the lens gets wider, so the ledge fits.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Hover | Focus on that spot |
| Scroll | Zoom from wide (78°, 15 mm) to telephoto (5°, 275 mm) |
| Shift + scroll | Aperture, f/1.2 to f/22 |
| W A S D or arrow keys | Move at 0.85 a second; hold Shift for 2.2 |
| E or Space, Q or C | Up, down |
| Touch | Drag to look, stick to move, pinch to zoom, two fingers to rise or slide, tap to focus, slide on the f-number for aperture |

After 3 seconds without input, or when the pointer leaves the window, the automatic camera takes over again from where you are.

## If the picture is lost

A browser can take the graphics chip away from a page, for example after sleep or with many scenes open. The scene notices this, and also an empty picture or a wrong number, and grows again by itself in a moment. In free camera mode you keep your place, lens and aperture. The 3D library is asked for from three different sources, so one that is down does not stop the page.
