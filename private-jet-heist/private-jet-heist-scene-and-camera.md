# Private Jet Heist: scene and camera

A party on a private jet of liquid holographic foil is taken over in mid air. It flies through a sunset that paints itself, lands in a hangar of giant mushrooms and leaves again with the stash. 184 seconds, 48 shots, then it starts again. Everything follows from the film's own clock.

![Preview](private-jet-heist-preview.jpg)

One unit in the code is one metre. y is up. The nose of the jet points along +z.

## The three places

| Place | Layout |
| --- | --- |
| Sky | The jet at the origin, about 25 m long with a 24 m wingspan. Yarn clouds stream past from front to back, wind streaks near the skin, four black planes in formation |
| Cabin | Floor at y 0, ceiling about 2.45. Lounge from z −6.2 to 4: bar at the back right, couch along the left, two armchairs on the right, a black marble table, mirror ball at (0, 2.08, −1.6). Curtains at both ends. Door at z 4. Flight deck from z 4 to 7.4 with the captain's seat at (−0.42, 0, 5.44) and the windshield in front |
| Hangar | 38 m wide arched shed, open at both ends. About 200 mushrooms along the walls, five chairs in a row at x 10.2, three crates under a velvet tarp at (7.4, 0, −3.25), stairs down from the jet's door |

## The people

All of them are adults.

| Name | Look | Part |
| --- | --- | --- |
| Captain | Cap, headset, gold aviators, white shirt | Flies drunk, is thrown out |
| Hijacker | Red mohawk, leopard fur, gold chains | Comes through the glass and takes the jet |
| Gunman | Black dreads, white fur, denim | Second man in, kicks the door |
| Mushroom guy | Ginger afro, peacock shirt, gold corduroy | Trips |
| Player | Oxblood fur, houndstooth, star shades | Armchair |
| Gold dancer | Afro, gold lame jumpsuit | Sprays the bottle |
| Holographic dancer | Blond ponytail, foil jumpsuit | Hit by the door |
| Emerald lounger | Red hair, emerald velvet | Couch |
| Two crew | Platinum spikes and quilted black; blond dreads and denim | Meet the jet in the hangar |

## Story

| Clock | What happens |
| --- | --- |
| 0–12 s | The jet in the clouds |
| 12–36 s | The party: dancing, drinks, smoke, the mushroom |
| 36–50 s | The captain, drunk, takes a hit to wake up |
| 50–60 s | A man lands on the windshield |
| 60–70 s | Black planes surround the jet |
| 70–92 s | He punches through, throws the captain out; the captain falls |
| 92–100 s | He takes the seat and a hit |
| 100–108 s | A second man drops in with a gun |
| 108–116 s | Nobody in the cabin has noticed |
| 116–132 s | The door is kicked across the cabin and hits a dancer. Panic |
| 132–146 s | Through the eyes of the man on mushrooms |
| 146–156 s | Landing in the hangar |
| 156–166 s | Everyone from the party is tied to chairs |
| 166–184 s | The stash is loaded and the jet leaves while they watch |

## Light

| Place | Light |
| --- | --- |
| Sky | Warm sun `#ffb482` at 3.6 from the painted sun, violet sky light 1.1, pink, orange and blue lamps round the jet |
| Cabin | Sun `#ffc9a0` at 3.2 coming through the windows and casting their shapes, soft violet fill, three lamps: pink and blue pulse with the beat at the party, red flashes as the alarm |
| Hangar | Sun `#ffd0a8` at 2.8 from the open door, green sky light 0.85, warm, pink and teal lamps among the mushrooms |

One directional light casts the shadows (3,072 px map, 1,536 on phones). Reflections come from the painted sky for the jet and from small studios of coloured light strips for the cabin and hangar.

## Lens

- **Depth of field:** blur from the true depth, 72 samples (34 on phones), kept shallow but readable.
- **The trip:** the walls and every surface grow moving bands of colour, the picture ripples, splits into colours and doubles. Only in the two shots through his eyes.
- **Glow and finish:** bloom, darker corners, ACES film curve.
- **Handheld:** slow waves move and tilt the camera; hits, the glass and the door shake it.
- **Looking around:** on quiet shots the camera glances at another face and comes back, and the focus goes with it.
- **Phones:** in portrait the lens opens wider.

## Shots

| # | Time | Place | What the camera does | Focus | Lens |
| --- | --- | --- | --- | --- | --- |
| 1 | 0:00–0:05 | Sky | Sweeps in on the jet from far off its side | Cabin windows | 24→34° |
| 2 | 0:05–0:09 | Sky | Slides forward under the wing along the belly | Belly, tail to nose | 40° |
| 3 | 0:09–0:12 | Sky | Pushes in on one lit window | Window | 34→26° |
| 4 | 0:12–0:17 | Cabin | Wide from behind the bar, moving up the aisle | Gold dancer | 52→46° |
| 5 | 0:17–0:21 | Cabin | Over the armchairs to the two dancers | Gold dancer → holographic dancer | 34° |
| 6 | 0:21–0:26 | Cabin | Couch: a long drag and the smoke | Glass → face | 36→30° |
| 7 | 0:26–0:29.30 | Cabin | The player lifts his drink | Table → face | 36° |
| 8 | 0:29.30–0:33 | Cabin | The glowing mushroom, then it is eaten | Mushroom → face | 32→28° |
| 9 | 0:33–0:36 | Cabin | The bottle is shaken and sprays | Gold dancer | 44→40° |
| 10 | 0:36–0:41 | Flight deck | The captain nods off at the yoke | Captain | 50→44° |
| 11 | 0:41–0:44 | Flight deck | From behind him, the horizon swaying | Captain → panel | 50° |
| 12 | 0:44–0:50 | Flight deck | Close as he lifts the tin, then he jolts awake | Captain | 36→26°, kicks wide |
| 13 | 0:50–0:53 | Sky | A black plane slides over and a man jumps | Plane → man | 40→30° |
| 14 | 0:53–0:57 | Flight deck | He lands on the nose; the glass cracks | Captain → man outside | 48° |
| 15 | 0:57–1:00 | Flight deck | His face through the glass | Man outside | 40° |
| 16 | 1:00–1:03.50 | Sky | Four planes swoop in | Jet nose | 40→34° |
| 17 | 1:03.50–1:06 | Sky | Closer on the man riding the nose | Man | 46→40° |
| 18 | 1:06–1:10 | Flight deck | The planes seen through the windshield | Man → plane | 56° |
| 19 | 1:10–1:14.75 | Flight deck | The wind up and the punch | Face → fist | 42→34° |
| 20 | 1:14.75–1:17.60 | Flight deck | The glass bursts in slow motion | Break point → captain | 50° |
| 21 | 1:17.60–1:23 | Flight deck | The captain is pulled out by his collar | Captain | 54° |
| 22 | 1:23–1:27 | Sky | Falls beside him | Falling captain | 46° |
| 23 | 1:27–1:32 | Sky | From below, the jet getting small above | Falling captain | 52→40° |
| 24 | 1:32–1:35.60 | Flight deck | The new man climbs in | Hijacker | 52→46° |
| 25 | 1:35.60–1:40 | Flight deck | He takes a hit and the plane rolls | Hijacker | 34°, kicks wide |
| 26 | 1:40–1:43 | Sky | A second man drops from a plane | Plane → man | 34° |
| 27 | 1:43–1:48 | Flight deck | Through the glass and on to his feet | Face → prop | 48° |
| 28 | 1:48–1:52 | Cabin | Wide: nobody has noticed | Holographic dancer | 54→48° |
| 29 | 1:52–1:56 | Cabin | Slow push toward the door | Glass → door | 40→32° |
| 30 | 1:56–1:57.95 | Flight deck | Low and side on as he raises his boot | Man → door | 56° |
| 31 | 1:57.95–2:01 | Cabin | The door flies and hits, slow motion | Door → dancer | 46° |
| 32 | 2:01–2:04 | Cabin | She lands on the floor | Fallen dancer | 48° |
| 33 | 2:04–2:08 | Cabin | The gunman steps through, hands go up | Gunman | 56→52° |
| 34 | 2:08–2:09.60 | Cabin | On the couch, shrinking back | Woman on the couch | 34° |
| 35 | 2:09.60–2:12 | Cabin | The gunman and his aim | Prop → face | 40° |
| 36 | 2:12–2:21 | His eyes | Looks round: moving walls, ghost faces | Whatever he looks at | 56–72° |
| 37 | 2:21–2:23.50 | Cabin | From outside him: the cabin is normal | Mushroom guy | 40→36° |
| 38 | 2:23.50–2:26 | His eyes | A long zoom in on a ghost face | Ghost | 52→24° |
| 39 | 2:26–2:29 | Sky | The jet comes down through the clouds, wheels out | Cabin windows | 30→36° |
| 40 | 2:29–2:36 | Hangar | It rolls in from the far door | Jet | 46→52° |
| 41 | 2:36–2:40 | Hangar | Comes down on the row of chairs | Emerald woman | 50→42° |
| 42 | 2:40–2:43.50 | Hangar | Ropes going round | Rope → face | 38° |
| 43 | 2:43.50–2:46 | Hangar | Along the tied faces | One face → the next | 34° |
| 44 | 2:46–2:49 | Hangar | The tarp is torn off | Stash | 46→38° |
| 45 | 2:49–2:54.80 | Hangar | Bags carried up the stairs | Hijacker | 48→42° |
| 46 | 2:54.80–2:59 | Hangar | From behind the chairs as the jet leaves | Chairs → jet | 56→48° |
| 47 | 2:59–3:01.20 | Hangar | The faces of the tied | Face → face | 34° |
| 48 | 3:01.20–3:04 | Hangar | Long lens on the jet in the sunset, fade out | Jet | 40→20° |

## Free camera

| Input | Action |
| --- | --- |
| Drag, or move the mouse | Take over. Drag to look around, not inverted |
| Scroll | Zoom, from 95° to a 6° telephoto |
| Shift + scroll | Aperture |
| Rest the pointer on something | Focus there |
| W A S D or arrows, Q, E | Move. Shift is faster |
| Touch | Drag to look, pinch to zoom, stick on the left to move, slider on the right for the aperture |

The film keeps running while you move, and the camera stays inside the place it is in. After three seconds without input, or when the mouse leaves the window, the film takes the camera back.

## Sound

Made in code with WebAudio; there are no sound files. A 132 beat with a sliding bass that changes with the story, engine and wind noise, the glass, the door, the champagne, and wordless shouts and screams from a simple voice synthesiser. Press **Sound on** to start the film again with sound.

## Tested

Every part of the story was checked as still pictures, wide and in phone shape, and the whole film was run through in code with a stand-in for the audio. Free camera, zoom, aperture and the return to the film were tested in code. It has not been played on a real phone or heard by ear. The page lowers its own resolution when it runs slowly.
