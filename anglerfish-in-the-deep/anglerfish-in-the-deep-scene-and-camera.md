# Anglerfish in the deep: scene and camera

A round, dark brown anglerfish hovers in the deep. Its skin is lumpy and warty, with a lighter dotted line along the side, tiny pale-ringed eyes, soft webbed fins that ripple, and loose threads hanging from its chin. The huge mouth is a real hollow lined with dark stitches and set with about eighty long, thin, see-through teeth. A striped rod grows out of its forehead and holds a glowing blue-green lure with trailing threads. The lure swings, twitches and pulses, and it is the main light in the scene, so the face brightens and dims with it. Seventeen coral shrimp swim in toward it, circle close and flick away. At 46 seconds the fish draws back, opens wide and snaps, and the shrimp scatter. Far away, single dots and long chains of lights blink in blue, green, amber and pink. The water is almost black with strokes of deep blue, and the moon is tiny and very far above.

![Preview](anglerfish-in-the-deep-preview.jpg)

## Scene

Positions are x, y, z in scene units. +y is up.

| Part | Details |
| --- | --- |
| Anglerfish | Hovers at the middle, facing the camera a little to the right, about 1.6 units across. Dark brown warty skin, tiny pale-ringed eyes, webbed fins, threads on the chin |
| Mouth | A real hollow, lined with its own dark stitches, with a thick lumpy lip and about 80 clear teeth from 0.09 to 0.5 long |
| Lure | A striped rod from the forehead, a glowing blue-green bulb and thirteen trailing threads |
| Shrimp | Seventeen, coral with pale stripes, drawn in on curling paths |
| Far lights | 190 single lights and nine chains, from 9 to 33 units away |
| Drifting lint | 650 tiny specks that only show near the lure |
| Moon | At -9, 56, -58, enlarged 2.1 times. White face, black outline and backing, two tall oval eyes |
| Water | 13,500 brush strokes of one size. Each sweeps on in about 1.6 seconds and is painted over after 26 seconds |

About 1.7 million triangles are in the scene. There are no downloaded models or textures; every shape and surface is code.

## Colour

Each part mixes a few close shades, picked stitch by stitch.

| Wool | Colours |
| --- | --- |
| Bark | `#3d2416` `#301b10` `#4a2d1b` `#38210f` |
| Mud | `#5e3b24` `#6b452b` |
| Pitch | `#1c100b` `#231510` |
| Gum | `#6e2a2c` `#7c3334` |
| Throat | `#2a0c12` `#1d080c` `#34101a` |
| Glass | `#dff4f4` `#c9ebee` `#f2fbfa` |
| Wart | `#8a6242` `#7a5538` |
| Ink | `#050608` |
| Milky | `#8fb4b0` |
| White | `#ffffff` |
| Aqua | `#7dffe6` `#5af2dc` `#a4fff0` |
| Deep a | `#1fbfb4` `#18a39c` |
| Coral | `#ff9c86` `#ffb29c` `#f58a74` |
| Pale | `#ffe2d6` `#ffd2c2` |

The colours of the water are set as one formula from the bottom to the top of the view. It is almost black below and turns a very deep blue higher up, with a faint glow far above where the moon is. About one stroke in eight is a brighter deep blue, so the dark still shows that it is painted.

## Light

| Light | Setting |
| --- | --- |
| Key light | Directional, `#5c7cc0`, intensity 0.1, from -3, 8, -4, with soft 2048 px shadows |
| Fill light | Directional, `#20407a`, intensity 0.05, from 5, -3, 6, no shadow |
| Sky and ground light | Hemisphere, `#1a3570` above and `#05080f` below, intensity 0.14 |
| The lure | Point light, `#a8fff0`, up to 5.2, reaches 14 units. It moves and pulses with the lure and grows from almost nothing between 7 and 19 seconds |
| Fog | Fades into the painted colours behind it, from 14 to 70 units. The moon ignores it |
| Finish | Neutral tone mapping, a little extra colour, soft vignette |

## Movement

- **Lure:** swings on its rod, twitches now and then and pulses, and the light on the face follows it
- **Anglerfish:** hangs and rocks, breathes, ripples its fins and tail, and opens and closes its jaw a little. At 46 seconds it draws back, opens wide, lunges and snaps
- **Shrimp:** each swims in for about 13 seconds, circles the lure, then flicks away backward. The snap scatters them all
- **Far lights:** single ones blink in their own rhythm, and in the chains a wave of light runs along
- **Water:** strokes circle the moon and run sideways further away

## Film

It starts close on the light alone, with nothing else lit. From 8 seconds it drifts back while the light slowly grows, and the eyes, teeth and round body appear behind it by 19. It moves in on an eye at 29, sinks below the chin at 34 to look up past the lure to the tiny moon, slides along the teeth at 41, watches the snap from the side at 46, then lets the face fade until only the light is left. The film is 60 seconds long and loops.

| Time | Camera at | Looks at | Focus | Lens |
| --- | --- | --- | --- | --- |
| 0 s | 0.95, 1, 3 | The lure | The lure | 44° |
| 8 s | 0.75, 0.95, 3.6 | The lure | The lure | 42° |
| 16 s | 0.55, 0.55, 4.3 | The face | The teeth | 42° |
| 23 s | 1.5, 0.25, 3.5 | The face | The teeth | 42° |
| 29 s | 1.75, 0.62, 2.35 | The eye | The eye | 38° |
| 34 s | 0.7, -1.05, 3.1 | Past the lure, upward | The teeth | 46° |
| 39 s | 0.35, -0.55, 2.75 | The face | The teeth | 42° |
| 44 s | -0.75, 0.35, 3 | The mouth | The teeth | 42° |
| 51 s | 0.4, 0.7, 4.2 | The face | The lure | 42° |
| 60 s | 0.95, 1, 3 | The lure | The lure | 44° |

- **Motion tracking:** targets on the animals are followed live, so the camera stays with them as they move.
- **Focus shifts:** focus moves late in each glide, from near to far or far to near.
- **Looking around:** 7 quick glances, at a shrimp, the far lights, the lure, the moon. The head turns first and focus follows about a third of a second later.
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
