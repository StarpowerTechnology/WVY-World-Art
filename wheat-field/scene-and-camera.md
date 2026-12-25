# Wheat field: scene and camera

A ripe wheat field in the last hour of the day. Two wheel tracks climb through it to an old oak on the ridge. Wind crosses the field in long waves: the crop bows, shows its pale side and rises again behind the wave. The camera can go from the whole field down to the hairs on a single ear. Velvet poppies stand along the tracks, a red houndstooth scarf hangs on a birch post, swallows hunt low over the crop, and the sky is painted stroke by stroke while you watch.

![Preview](preview.jpg)

All lengths are in metres. The walk starts near the origin, y is up, and the tracks run toward -z and the oak. The wind blows toward about (0.80, 0.60) in x and z, and wanders.

## Scene

| Part | Details |
| --- | --- |
| Field | A real slope that rises 8.5 to a ridge, with wheat everywhere but in the tracks. The crop is about 0.92 tall, taller and shorter in patches |
| Wheat plants | Near the camera every plant is real, with its own size, lean and age. 16 % are short. Four levels of detail follow the camera out to 36, then one sheet of crop takes over |
| Wheat ears | 22 spikelets close up, each with a hair (awn) of 5.5 to 8.5 cm. They nod mostly downwind |
| Leaves | Three dry, curled ones on each plant |
| Wheel tracks | Two, 1.72 apart, wandering slightly uphill. Packed, cracked soil with straw litter |
| Oak | On the ridge about 80 away, with 5 main limbs and 15,000 leaves on a computer, 7,500 on a phone. It sways |
| Birch post | Beside the tracks, about 7.6 ahead of the start, with peeling bark |
| Scarf | Red and cream houndstooth wool, 0.40 by 1.55, with a fringe, tied to the post about 1.9 up |
| Poppies | 130 on a computer, 80 on a phone, along the tracks. Four crushed velvet petals each |
| Swallows | 6, with a wingspan of about 0.43. They beat their wings, glide and turn low over the crop |
| Hills | Behind the ridge out to about 1,080: a patchwork of corduroy in ochre, green, rust and plum, with moss hedges |
| Sky | A painting of up to 6144 by 1792 pixels. 13,500 strokes are there at the start, then 260 new ones go on every second, in whorls round the sun |
| Clouds | 9 of wool, 9 to 12 balls each, 560 to 760 away |
| Chaff | 170 light husks on a computer, 100 on a phone, floating in a box that follows the camera |

There are no downloaded models or image files. All shapes and surfaces are code.

## Wind

| Layer | What it does |
| --- | --- |
| Mean wind | About 3.7 a second, with long lulls. The direction wanders |
| Waves | Gust fronts with long crests in two sizes, about 12 and 4 apart, stronger in some places than others. These are the waves you see |
| Eddies | A real 2D turbulence simulation on a 64 by 64 grid, 60 steps a second, read at two sizes. It drifts with the wind and roughens the waves |

The crop itself is a field of springs on two sheets that follow the camera: one 30 across for the plants near by, one 330 across for the whole hill. Each plant reads the sheet at its own spot, a little early or late, so the waves roll through and no two plants move alike. The crop also parts round the camera.

## Light

| Light | Setting |
| --- | --- |
| Sun | Direction (-0.42, 0.30, -0.86), about 17 degrees up, ahead and to the left, so the ears glow from behind. Colour (1.0, 0.66, 0.32), strength 4.0 |
| Shadows | A map that follows the camera, 17 across on a computer and 12 on a phone, 5 soft samples |
| Straw | Lit as fine shiny fibres: a pale glint runs along them where they lie across the light |
| Pale side | Crop that is laid over by the wind shows more straw and less shade. That is what makes a wave visible from far away |
| Haze | Warm toward the sun, blue away from it. It fills the hollows between the hills |

## Film

When nobody touches the controls, the camera is held by someone who watches the wind. There is no fixed order. The next shot is chosen by how long ago it was last used and by how strong the wind is: field shots in strong wind, small things in a lull. The first shot is always *wide*.

Distance is from the thing that is in focus. Height is above the soil. Lens is the vertical field of view. The aperture starts at f/2.8 and is multiplied by the last column. Every shot runs up to 2.5 seconds longer than listed.

| Shot | Length | Distance | Height | Lens | What it does | Focus | Aperture |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wide | 11 s | Walks up the tracks | 1.85 | 40° to 34.5° | A slow walk toward the oak | About 16 ahead | × 1.5 |
| Wave | 12 s | 14 to 40 | 4.2 | 28° | Follows one wave across the field | On the crest | × 1.7 |
| Head | 10 s | 0.60, moving closer | Just under the ears | 21° | Motion tracking on one ear | On the ear | × 1.15 |
| Rack | 11 s | 0.70 | Ear height | 24° or 22° | An ear, and the scarf or the oak behind it | Ear, then the back at 3.4 s, the ear again at 8.2 s | × 0.95 |
| Skim | 10 s | Along the tracks, 1.15 a second | 1.16 | 42° | Just above the ears | 3.6 ahead | × 1.25 |
| Sky | 9.5 s | 1.1 | 0.46 | 48° to 39° | From inside the crop up to a cloud | Ear, then the cloud at 4.2 s | × 0.9 |
| Cloth | 9.5 s | 3.0 | 1.42 | 30° | The scarf on the post | Middle of the scarf | × 1.3 |
| Swallow | 9 s | As the bird flies | 1.62 | 12° to 28° | Follows one swallow, zooming to hold its size | On the bird | × 1.5 |
| Poppy | 9.5 s | 0.74, moving closer | Poppy height | 23° | Motion tracking on a velvet poppy | On the flower | × 1.15 |

- **Glance:** when a swallow passes close by during a head, poppy, cloth or skim shot, the camera looks at it for 1.5 seconds, then goes back.
- **Handheld feel:** breathing, footsteps, small corrections, and extra shake when a gust reaches the camera.
- **Movement:** springs, no cuts. The camera walks at most 2 a second, prefers the tracks, and turns at most 60 degrees a second.
- **Depth of field:** from true depth, 96 samples on a computer and 46 on a phone. There is a wide sharp zone, and the sky always stays readable.
- **Finish:** light bloom, soft vignette, a neutral tone curve, a little extra colour and very fine grain.
- **Phones held upright:** the lens gets wider, so the subject fits.

## Free camera

| Input | Action |
| --- | --- |
| Drag | Look around, not inverted |
| Hover | Focus on that spot |
| Scroll | Zoom from wide (78°, 15 mm) to telephoto (3.5°, 390 mm) |
| Shift + scroll | Aperture, f/1.2 to f/22 |
| W A S D or arrow keys | Move at 2.4 a second; hold Shift for 7 |
| E or Space, Q or C | Up, down |
| Touch | Drag to look, stick to move, pinch to zoom, two fingers to rise or slide, tap to focus, slide on the f-number for aperture |

After 3 seconds without input, or when the pointer leaves the window, the automatic camera takes over again from where you are.

## If the picture is lost

A browser can take the graphics chip away from a page, for example after sleep or with many scenes open. The scene notices this, and also an empty picture or a wrong number, and grows again by itself in a moment. In free camera mode you keep your place, lens and aperture. The 3D library is asked for from three different sources, so one that is down does not stop the page.
