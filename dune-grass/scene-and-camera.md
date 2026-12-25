# Dune grass: scene and camera

A windy evening on top of a sea dune. Marram grass stands in loose tussocks and whips in the gusts. Where a blade tip touches the sand it scratches it, and lonely plants draw whole circles round themselves. A wool scarf has blown onto an old sand fence and slaps against the slats. Sand creeps, hops and smokes off the edge of the dune. Behind it lies a grey green sea under a storm sky of marbled paint.

![Preview](preview.jpg)

All lengths are in metres. The middle of the dune top is the origin, y is up, the sea lies at y = -1.25 toward -z, and the wind blows toward +x.

## Scene

| Part | Details |
| --- | --- |
| Dune | Climbs gently to a sharp, winding edge about 0.65 to 1.25 high, then drops down a smooth slip face. Older, grown-over dunes lie behind |
| Marram tussocks | 58, each on its own small mound of sand with a tail downwind, and about 230 more in the distance |
| New shoots | 9 straight rows of 7 to 13, over runners buried in the sand |
| Compass plants | 13 single plants on open sand. Their tips draw circles |
| Blades | Up to 19,000 on a computer, 9,500 on a phone, 3 to 5 mm wide. Rolled, grey green outside and ribbed inside. Young, long and dead ones are mixed in |
| Flower spikes | 24, each with 230 spikelets on a computer and 130 on a phone |
| Sand | Wind ripples about 10.5 cm apart that creep downwind. Quartz, ochre and dark garnet grains, some of which glint |
| Sand fence | 3.6 long, about 1 tall: chestnut slats with the last flakes of red paint, some broken or missing, two strands of rusty twisted wire and 3 birch posts |
| Scarf | Houndstooth wool in cream and burnt orange, 0.20 by 1.22, with a fringe |
| Sea glass and shells | 7 pieces of frosted glass and 6 cockle shells with 30 ribs each |
| Sea | Breakers, whitecaps and lace of foam on the beach |
| Sky | Wet marbled paint in indigo, petrol, mauve, peach and pearl, sliding downwind on a canvas of up to 3072 by 1536 pixels |
| Clouds | 7 of raw wool, combed long by the wind, 36 to 42 away |
| Blowing sand | 7,168 flying grains on a computer, 3,072 on a phone, and puffs of fine sand off the edge |

There are no downloaded models or image files. All shapes and surfaces are code.

## Wind

| Layer | What it does |
| --- | --- |
| Mean wind | About 5.7 a second, wandering between 1 and 10. The direction wanders too |
| Eddies | A real 2D turbulence simulation on a 64 by 64 grid, 12 across, 60 steps a second. It drifts with the mean wind |
| Gusts | Up to 8 at once, some in trains, with a sharp, ragged front and a slow tail. They shed pairs of spinning eddies |
| The dune itself | The air is fastest at the edge and calm in the hollow behind it |

Every blade answers with two damped springs, one for the whole blade and one for the tip, which flutters sideways like a flag once the wind is strong. The scarf, the flying sand, the ripples, the scratches in the sand and the handheld camera feel the same wind.

## Light

| Light | Setting |
| --- | --- |
| Sun | Direction (0.60, 0.40, -0.70), about 23 degrees up, over the sea and under the edge of the storm cloud. Colour (1.0, 0.835, 0.63), strength 5.9 |
| Shadows | One long map over the dune top, 3072 by 1664 pixels on a computer and 1536 by 832 on a phone, 5 soft samples |
| Sky light | Weak and grey, as under a storm. The low sun does the drawing |
| Sea glass | Light goes in, spreads and comes out coloured |
| Glints | Single sand grains that happen to face the sun |

## Film

When nobody touches the controls, the camera is held by someone who watches the wind. There is no fixed order. The next shot is chosen by how long ago it was last used and by how strong the wind is: gust and edge shots in strong wind, small things in a lull. The first shot is always *wide*.

Distance is from the thing that is in focus. Height is above the sand. Lens is the vertical field of view. The aperture starts at f/2.8 and is multiplied by the last column. Every shot runs up to 2.5 seconds longer than listed.

| Shot | Length | Distance | Height | Lens | What it does | Focus | Aperture |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wide | 10 s | 4.5, moving closer | 0.95, rising | 40° | Slow walk over the dune top | Middle of the dune | × 1.6 |
| Gust | 8.5 s | 2.75 | 0.62 | 36° | Follows a gust through the grass | On the gust | × 1.7 |
| Brink | 9.5 s | Walks along the edge | 0.66 | 38° | Sand smoking off the edge of the dune | Runs along the edge, 1.3 to 3.0 ahead | × 1.35 |
| Compass | 9 s | 1.06, moving closer | 0.50 | 35° | A lonely plant and the circles it has drawn | On the circles | × 1.2 |
| Seed | 9 s | 1.28, moving closer | 0.40 | 24° | Motion tracking on one flower spike | On the spike | × 0.85 |
| Rack | 10 s | 0.95 | 0.46 | 27° | A flower spike and the scarf behind it | Spike, then the scarf at 3.4 s, the spike again at 7 s | × 0.72 |
| Scarf | 8 s | 2.05, moving closer | 0.62 | 32° | The scarf in the wind | Middle of the scarf | × 1.0 |
| Sand | 8.5 s | 0.42, moving closer | 0.115 | 27° | Low to sea glass or a shell | On it, with a look past it from 5.2 to 7 s | × 1.15 |
| Sky | 9 s | 1.35 | 0.20 | 46° to 38° | From grass up to a wool cloud | Grass, then the cloud at 4 s | × 1.0 |

- **Glance:** when a very strong gust arrives during a seed, compass or scarf shot, the camera looks up at it for up to 1.7 seconds, then goes back.
- **Handheld feel:** breathing, footsteps, small corrections, and extra shake when a gust reaches the camera.
- **Movement:** springs, no cuts. The camera walks at most 1.5 a second, stands up to step over grass, and turns at most 60 degrees a second.
- **Depth of field:** from true depth, 96 samples on a computer and 46 on a phone. There is a wide sharp zone, and the sky always stays readable.
- **Finish:** light bloom, soft vignette, a neutral tone curve, a little extra colour and very fine grain.
- **Phones held upright:** the lens gets wider, so the subject fits.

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
