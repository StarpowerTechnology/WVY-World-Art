# Still Tied Up: scene and camera

A crew left tied to chairs in a mushroom hangar is freed by a friend, learns that the stolen pack went to a yacht, chases it by speedboat, is thrown into the sea by a whale, hides under the yacht's hull and settles the score on the dock at dawn. 182 seconds, one continuous timeline, sound made in code.

![Preview](still-tied-up-preview.jpg)

Units are metres. y is up. Water level is y = 0.

## Places

| Set | When | Sky and light |
| --- | --- | --- |
| Mushroom hangar, 26 m wide and 44 m deep, origin at the middle chair | 0 to 52 s | Cold top light, cyan and magenta mushroom lamps. When the doors open the key light swings to the doorway, low and pink |
| Dock and shore, dock deck at y 0.9 | 52 to 66 s | Pink and orange dusk, painted in brush strokes |
| Open sea | 66 to 112 s | The dusk sinks into a red sunset |
| Night sea and underwater | 112 to 156 s | Stars and aurora. Underwater: blue fog, shafts of light, moving light webs |
| Dock at dawn | 156 to 182 s | Rose and gold, the sun low behind the dock |

## People

| Person | Look | Part |
| --- | --- | --- |
| The player | Deep red fur coat, gold shades, beard | Leads, names the thief, holds the pistol at the end |
| The tripper | Big afro, purple top, orange corduroy | Tied up, goes along |
| Jade | Emerald top, long dark red hair | Tied up, goes along |
| Homeboy | Purple velvet coat, houndstooth bucket hat | Unties them, drives the boat |
| Nova and Lux | Gold velvet; holographic dress | Tied beside them, stay behind |
| Man on the yacht | Merle fur coat, white trousers | Has the pack |
| Two gunmen | Holographic jacket; red quilted jacket | Fire from the rail |
| Two guests | Red velvet; silver velvet | Dance, then scream |

## Story and camera, shot by shot

Lens is the vertical angle of view in degrees at 16:9; a small number is a long lens. Portrait screens widen it.

| Time (s) | What happens | Camera | Lens | Focus |
| --- | --- | --- | --- | --- |
| 0–6 | The tied row among mushrooms | Low dolly in from the front left | 42 | Foreground mushroom to the tripper |
| 6–11 | The leader struggles | Close, slow push | 34 | His face |
| 11–13 | Bound wrists | Insert from behind the chair | 36 | Rope |
| 13–18 | The doors slide open | From behind the chairs toward the door | 38 | Chairs to the man in the door |
| 18–23 | "Y'all tied up?!" | Handheld close on the homeboy | 34 | His face |
| 23–27 | Looking round | First person, the leader's eyes | 62 | Follows what he looks at |
| 27–33 | Ropes come off | Side tracking move | 40 | Between chairs |
| 33–43 | Who took the pack | Three close shots, one each | 32–36 | The speaker |
| 43–49 | The dropped phone | Floor level, then up to eye height; then through his own eyes | 38, 44 | Phone to face, then the screen |
| 49–52 | They head out | Tracking from behind | 36 | The tripper |
| 52–61 | Running down the dock | Wide from the water, then handheld chase | 36, 40 | The runners |
| 61–66 | The boat leaves | From the end of the dock | 40 to 32 | The boat |
| 66–77 | Out to sea | Orbit, then close on the driver | 40, 36 | The boat, the homeboy |
| 77–83 | Nothing but water | Binoculars, first person | 19 | The horizon |
| 83–92 | "You even know where you going?" | From the bow, then a long lens side view | 40, 23 | Rack between two, then the boat |
| 92–98 | Lost | Pull back from a face to the whole boat | 36 | Face to boat |
| 98–101 | A shadow below | Underwater, looking up | 50 | The hull |
| 101–103 | "WHALE!" | Shaking handheld on deck | 44 | The two at the side |
| 103–107 | The breach | Wide from the side | 46 to 40 | The whale |
| 107–112 | In the water | At wave height | 36, 40 | Faces |
| 112–123 | The yacht comes | Low behind the swimmers, then up at the man on the rail | 38, 34 | Swimmers to yacht |
| 123–130 | Shooting | From the water, shaking with each shot | 38, 42 | Gunman, then swimmer |
| 130–150 | Dive and grab on | Follow under water, wide, then along the rail | 42–50 | The swimmers |
| 150–156 | "We got 'em." | From sea level, then sinking to those who hang below | 36, 42 | Deck to hanging faces |
| 156–163 | Back to shore | High wide over the water | 34 | The yacht |
| 163–170 | Out from under | Water level, then on the dock | 38, 36 | Rack between heads |
| 170–175 | The pistol | Profile, over the shoulder, face | 24–36 | Muzzle to eyes |
| 175–178 | The shot | White flash, cut to a wide side view; he falls, birds lift | 38 | Wide |
| 178–182 | Walking off | Crane up and back | 40 | The leader |

## The camera rig

- **Automatic:** each shot gives an eye point, a look point, a focus point, a lens and a hand strength. Handheld shake is three sine waves of different speeds, on position and on angle. Shots, hits and the whale add a jolt that dies away.
- **Focus:** cut shots jump to the focus point; within a shot the focus eases toward it, so a moving focus point reads as a focus pull.
- **Lens blur:** a gather filter in screen space. The blur grows with the difference of 1/distance, the lens length and the aperture.
- **Free camera:** drag to look (not inverted), scroll or pinch to zoom from a wide lens to a long one (6 to 90 degrees), Shift and scroll for the aperture, W A S D Q E to fly. On a phone there is a thumb stick and an aperture slider. The story keeps playing while you fly.
- **Back to automatic:** after 3 seconds without input, or when the mouse leaves the window, the camera glides back into the film.
