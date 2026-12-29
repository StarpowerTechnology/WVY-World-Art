# The Yacht Trip: scene and camera

Six friends in long fur coats party on a holographic yacht. A private jet drops a package on the bow. They celebrate, eat mushrooms, and the world starts to swirl and melt for them while it stays perfectly normal for everyone else. They race to an island that turns out to be a cloud, and end up lost at night with a dead phone while whales bump the boat.

![Preview](yacht-trip-preview.jpg)

One unit in the code is one metre. y is up and the water line is 0. On the yacht, x runs to the bow and z runs to one side. The yacht stays near the origin and the sea flows past it.

## Scene

| Part | Place (x, y, z) | Details |
| --- | --- | --- |
| Yacht | 0, 0, 0 | About 36 m long and 10 m wide. Deck at height 2.4. Rides five swells: it heaves, pitches and rolls |
| Party deck | x −16 to −4 | Silk canopy on four gold poles, two sofas, mushroom table at x −9.4, hot tub, DJ booth at the stern, marble bar, mirror ball, velvet drapes |
| Cabin and flybridge | x −3 to 5 | Fluted dark glass, wheel, mast and arch |
| Bow | x 5 to 19 | Two leopard loungers, a gold and neon drop ring at x 11.2 |
| Jet | flies a path | About 27 m long, engines at the back, pilot in an open cockpit window |
| Pack and parachute | falls at 29.4 s | Lands on the ring at 36.2 s |
| Sea | to the horizon | Five swells, ripples, wake, hull foam, whale foam, coloured underglow at night |
| Island and cloud | 180 to 470 m ahead | 3,000 yarn balls on a computer, 1,400 on a phone |
| Whales | three | About 16 m. They swim fixed paths, blow, bump the hull and breach |
| Clouds | 600 to 1,500 m | Eight wool clouds |

## The crew

| Name | Hair | Coat |
| --- | --- | --- |
| Merle | Black dreads with gold cuffs | Merle fur, silver and black |
| Leopard | Red mohawk | Leopard |
| Arctic | Dark locks under a black hat | White and grey |
| Oxblood | Platinum braids | Dark red with gold lining |
| Zebra | Big afro | Zebra |
| Emerald | Platinum spikes | Emerald |

All six are one skinned body with 17 bones. Their moves are dance, cheer, wave, phone call, eating, a woozy sway, hugging a post, sitting on the deck, pointing, looking round, holding the rail and bracing.

## Light

| Hour | Film time | Light |
| --- | --- | --- |
| Day | 0 to 140 s | Warm sun `(1, 0.93, 0.82)`, strength 4.6, from behind and to one side, about 27° up |
| Sunset | 140 to 162 s | Orange sun, strength 3.6. The painted sky turns orange, rose and violet |
| Night | 170 s on | Blue moonlight from the same direction, strength 2.1, exposure 1.3. Stars, moon, neon, lanterns, two deck lamps |

One sun, one shadow map (4,096 px, 2,048 on phones) that follows the shot. A faint sky glow keeps the shadows readable. Reflections come from the painted sky and are redrawn as the hour changes.

## Camera

226 seconds, 37 shots, then it starts again. Lens values are the vertical angle; a phone held upright opens it wider.

| # | Starts | Camera | Focus | Lens |
| --- | --- | --- | --- | --- |
| 1 | 0 s | Flies in from high over the sea | Party deck | 34→42° |
| 2 | 8 s | Pushes in on the dancing | Merle → Zebra | 46° |
| 3 | 13 s | Close on Merle | Bar behind → his face | 32° |
| 4 | 18 s | From the deck, out to the sky | Emerald → the jet | 46→17° |
| 5 | 23 s | From the water, as the jet passes over | Jet | 30→54° |
| 6 | 28.6 s | Follows the pack down | Pack | 44→36° |
| 7 | 34.2 s | The pack lands on the ring | Pack | 42° |
| 8 | 36.6 s | Circles the cheering | Pack → Merle | 46° |
| 9 | 42 s | Merle on the phone | Face | 34° |
| 10 | 47 s | Moves in on the cockpit | Pilot | 32→27° |
| 11 | 53 s | They wave, the jet leaves | Merle → jet | 52→16° |
| 12 | 58 s | Circles the dancing on the bow | Merle → Oxblood | 48° |
| 13 | 65 s | Low across the deck | Arctic → Leopard | 52→44° |
| 14 | 72 s | Over the mushroom table | Bowl → Arctic | 40→36° |
| 15 | 78 s | Faces while they eat | Merle → Leopard | 38° |
| 16 | 84 s | Through Merle's eyes, first wobble | Leopard | 52→62° |
| 17 | 88 s | Through his eyes, the sky swirls | Far off | 66→74° |
| 18 | 96 s | Outside, in real life: all calm | Party deck | 34° |
| 19 | 101 s | Through their eyes: the boat melts | Deck | 64→56° |
| 20 | 108 s | Real life: Zebra hugging a straight post | Zebra | 38° |
| 21 | 114 s | Through their eyes: faces melt | Merle → Zebra | 58→48° |
| 22 | 122 s | Through their eyes: an island | Leopard → island | 46→20° |
| 23 | 130 s | The yacht runs for it, long wake | Yacht | 42° |
| 24 | 138 s | Over Merle's shoulder | Merle → island | 38→26° |
| 25 | 146 s | The island becomes a cloud | Cloud | 30→50° |
| 26 | 154 s | Pulls back until the yacht is a dot | Yacht | 40→36° |
| 27 | 160 s | Along the deck at sunset | Zebra → Merle | 46→40° |
| 28 | 168 s | Over his shoulder to the dead phone | Phone | 30→24° |
| 29 | 173 s | Night falls, tilts up to the stars | Yacht | 54° |
| 30 | 181 s | Something blows far off | Emerald → whale | 46→22° |
| 31 | 186 s | It comes closer | Whale | 36→44° |
| 32 | 189.4 s | Over the rail, then the first bump | Whale's head | 48→56° |
| 33 | 193 s | Outside, the boat rocks | Merle | 44° |
| 34 | 196 s | A whale's eye, close | Eye | 38→32° |
| 35 | 199.3 s | Bump from the other side | Oxblood | 46° |
| 36 | 206 s | A whale leaps under the moon | Merle → whale | 48→38° |
| 37 | 215 s | High circle, the whales round the boat. The end | Yacht | 44° |

- **Handheld feel:** three slow waves move and tilt the camera. The landing, the flyover and every whale bump shake it.
- **Trip:** only in shots seen through their eyes. Waves, swirl, split colours, hue drift, ghost edges, a rolling camera, and surfaces that drip.
- **Depth of field:** 80 samples from the true depth, 30 on phones.
- **Finish:** soft glow, darker corners, ACES film curve.
- **Sound:** made live by the page: party beat, sea, wind, jet with pitch shift, voices as mumbles with captions, thuds, a dead-phone beep and whale songs. A tap turns it on.

## Free camera

| Input | Action |
| --- | --- |
| Drag, or move the mouse | Take over. Drag to look around, not inverted |
| Scroll | Zoom, from 95° to a 5° telephoto |
| Shift + scroll | Aperture |
| Rest the pointer | Focus there |
| W A S D or arrows, Q, E | Fly. Shift is faster |
| Touch | Drag to look, pinch to zoom, stick to fly, slider for the aperture |

After three seconds without input, or when the mouse leaves the window, the film takes over again from where the story is.

## Tested

Every shot was checked as still pictures, and a few in phone shape. The whole run, the controls and the sound code were run through in code without errors. It has not been played in a real browser or on a real phone, and the sound has not been heard.
