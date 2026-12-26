# Snowy owl over the tundra: scene and camera

A snowy owl flies low over the winter tundra. It is white with fine dark bars on its back, wings and tail, and has golden eyes, a black bill and feathered feet with black claws. The snow is packed into soft ridges, with dry grass and frosted stones poking through and pale hills far away. The sun sits behind the owl in a sky of silver blue, lilac and pale gold brush strokes.

![Preview](snowy-owl-over-the-tundra-preview.jpg)

## Scene

Positions are x, y, z in scene units. The front of the scene is +z.

| Part | Details |
| --- | --- |
| Snowy owl | One. It cruises 1.55 above the ground and lands on the rock at x 0 |
| Frosted rock | 0.85 high, beside the camera |
| Grass tufts | 78 on every 36 units of land, up to 18 from the flight path |
| Stones | 20 on every 36 units |
| Far hills | A ring of low snowy hills 54 away that moves with the owl |
| Falling snow | 700 flakes in a box that moves with the camera |
| Sun | At -66, 19, -24, scaled 7.5 times, turned to face the scene. White stitched face, black stitched outline, two tall oval eyes |
| Sky | 7,500 brush strokes of one size. Each is painted in about 1.6 seconds and painted over after 26 seconds |

About 4.1 million triangles are drawn in all. There are no downloaded models or textures; every shape and surface is code.

## Colour

Every material mixes a few close shades. The names are the ones used in the code.

| Yarn | Shades |
| --- | --- |
| milk | `#fffefa` `#f8f5f1` `#f2eff2` `#fffaf2` |
| bar | `#5b5560` `#6a6470` |
| jet | `#17151a` `#211e25` |
| gold | `#ffc21c` `#ffb30a` `#ffd13e` |
| drift | `#fdfdff` `#eef2fc` `#e4e8f8` `#f7f1f8` |
| shade | `#c0c8ea` `#cbcdee` |
| straw | `#d8bd8c` `#c7a76f` `#e6d0a4` `#b8985f` |
| stone | `#8b8a96` `#9b99a5` `#7a7986` `#a8a3ad` |
| lichen | `#c9a65a` `#d8b768` `#a9ad7c` |
| Sky, horizon to top | `#ffe3a6` `#fbe2c4` `#dccbe8` `#b3c0e2` `#93add2` `#7f9dc8` |
| Sky near the sun | `#fff2cc` `#ffdf9e` |
| Accent strokes | `#ffeccb` `#c9b4e4` |

## Light

| Light | Setting |
| --- | --- |
| Main light | `#fff0d6`, intensity 2.8, from (-6,7,5), 2048 px soft shadows |
| Fill light | `#dfe4ff`, intensity 1.3, from (8,4,4), no shadow |
| Sky and ground light | `#cfd9f5` above, `#d3cce6` below, intensity 1.7 |
| Fog | `#d3d2e6`, from 14 to 58 units. The sun ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Flight:** slow beats with two long glides, at 8.4 and 19.4 seconds. The head stays level while the body rises and falls.
- **Landing:** from 24 seconds it slows down, tips its body up, spreads its wings and swings its feet forward. It touches the rock at 30.
- **Folding:** the wings fold in one second and a folded wing takes their place.
- **On the rock:** the head turns far to the left and right and tilts. Twice it looks straight into the lens.
- **Take-off:** it crouches at 53.7 and jumps into the air at 54.4 seconds, in a puff of snow.
- **Sky:** strokes circle the sun and run sideways further away. New strokes always cover older ones.

## Film

A 66 second loop. The camera flies backwards ahead of the owl while its wings beat slowly and then glide. At 26 seconds it brakes, swings its feet forward and lands on a frosted, lichen-covered rock right beside the camera at 30. It folds its wings, swivels its head a long way round, tilts it at the lens from 42 to 45, then crouches and lifts off at 54 to fly on.

The film is 66 seconds long and loops. Between two rows the camera glides from one to the next. Lens is the vertical field of view in degrees.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | -77.03, 1.76, 0.89 | Body | Face | 44° |
| 7 s | -57.24, 1.71, 0.54 | Face | Face | 36° |
| 12.5 s | -40.51, 1.27, -1.49 | Body | Face | 42° |
| 18.5 s | -23.71, 1.76, 0.32 | Face | Face | 30° |
| 23.5 s | -7.2, 1.48, 1.1 | Body | Body | 44° |
| 28.6 s | 1.75, 1.49, 1.77 | Body | Body | 42° |
| 33.2 s | 1.73, 1.42, 1.93 | Face | Face | 34° |
| 41 s | 1.32, 1.5, 1.27 | Face | Face | 24° |
| 45 s | 1.22, 1.53, 1.21 | Face | Face | 21° |
| 50 s | 1.33, 1.41, 1.47 | Face | Face | 26° |
| 54.5 s | 1.89, 1.35, 1.63 | Body | Body | 38° |
| 60 s | 13.42, 1.59, 1.37 | Body | Body | 44° |
| 66 s | Back to the start | Body | Face | 44° |

- **Motion tracking:** the things it looks at are followed live, so the camera stays with a moving animal.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 5 quick glances, at the sun (3.4 s), wing (10 s), plain (16 s), claws (31.5 s), the sun (38 s). The head turns first and focus follows about a third of a second later.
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

After 3 seconds without input, or when the mouse leaves the window, the film takes over again at its present moment with a smooth move. While the animals travel, the free camera travels with them. The lens and f-number show for a moment when they change. Nothing else stays on the screen.
