# Lil Cuz's Yarn and Tile Adventure: scene and camera

A boy has shrunk to the size of a game piece. He runs through a giant living room at Christmas, collects buttons, bops lint balls and brings five buddies to the tree.

![Preview](lil-cuz-adventure-preview.jpg)

## Course

The course runs along x. The start is at y 0 and the floor at -6.5. All six characters are about 3 units tall.

| Part | x | Top | Details |
| --- | --- | --- | --- |
| Start rug | -7 to 13 | 0 | Knitted, 7 deep, green border |
| Two presents | 15 to 27 | 1.4, 2.9 | Red with gold, blue with white |
| Checkered board | 27.5 to 46.5 | 1.4 | Two lint balls, Skids waits at the end |
| Moving plate | About 47 to 56 | 1.8 | Slides 2.2 to each side |
| Three books | 58 to 73.5 | 2.2, 3.9, 5.6 | One lint ball, Fluffnut waits on top |
| Three yarn balls | 75 to 89 | 2.6, 3.2, 4 | Bounce about 6 up |
| Wooden shelf | 91.5 to 105.5 | 7.2 | Two lint balls, Zibbit waits at the end |
| Two rising plates | 107 to 116.5 | About 7.4 | Move 1.6 up and down |
| Five crackers | 118 to 139 | 7.2 to 5.2 | Fall 0.7 s after landing, come back later |
| Red couch | 140.5 to 160.5 | 3.6 | Three lint balls, Glaze waits at the end |
| Four presents | 161.5 to 180 | 4.8 to 9.4 | Captain Mittens waits on the last one |
| Last rug | 182 to 204 | 9 | One lint ball, the tree at 197.5 |

80 buttons, nine lint balls. Behind the course stand three lamps, stacks of presents, a toy truck and couch cushions, in front of a mustard knitted wall with a garland and baubles.

## Characters

Every surface is made of rows of real modelled pieces: a bevelled tile or a V-shaped stitch, bent to fit its place. The boy has about 500 yarn curls and a hat with a swinging tip. In play, the yarn swaps to a lighter stitch. A normal view has between 1.1 and 1.9 million triangles.

## Movement

| Setting | Value |
| --- | --- |
| Speed | 8.2 along the course |
| Jump | 14.4 up, gravity 34, about 2.9 high. A short press gives a lower jump |
| Second jump | 12.6 up |
| Forgiveness | A jump still works 0.12 s after an edge, and a tap 0.14 s before landing counts |
| Fall | Back to the last safe spot. No lives and no game over |
| Hit by a lint ball | Knocked back, three buttons lost |
| Buddies | Follow the path of the hero, each about 0.3 s behind the one before |

## Light

| Light | Setting |
| --- | --- |
| Key | Directional, `#fff0d8`, 2.9, from the upper left. It follows the player, and the steep angle puts the shadow under the feet, which helps with landing |
| Rim | Directional, `#cfe0ff`, 1.1, from behind on the right |
| Sky and ground | Hemisphere, `#ffeccb` above, `#5a4030` below, 1.5 |
| Reflections | A small warm room with a bright disc and two soft boxes |
| Finish | Filmic tone mapping, exposure 1.0 |

## Camera

- **Play:** 17 back, 2.2 to the left and 4.4 above, so you see the side and the top of everything. It looks ahead up to 2.6 in the running direction. It follows slowly in the air and faster after landing, so jumps do not shake the picture.
- **Tall phones:** the lens widens until about 10 units of course fit across the screen.
- **Title:** straight in front of the chosen character, who waves.
- **Finish:** a wide view from above on the dancing crew and the tree, with confetti.

## Sound

A short tune and all effects are worked out live in the page. Each button plays the next note.

## Tested

A robot player finished the course with all five buddies in 31 seconds without a fall. Still pictures were checked in phone and computer shapes. Smoothness on a real phone was not measured.
