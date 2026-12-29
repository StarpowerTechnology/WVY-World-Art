# Backyard: scene and camera

A real backyard on a sunny winter afternoon, rebuilt from six photos. A huge bare tree stands in the middle, and a dog walks around it. Wooden fences close the yard. Roses bloom at the back, two old sheds stand on the left, and a long white warehouse with red lines lies behind the fence. Everything has the right shape and the right place, but many things are made of a richer material than in real life. The sky paints itself while you watch.

![Preview](backyard-preview.jpg)

One unit in the code is one metre. y is up. The foot of the big tree is the origin. x runs to the right, and z runs toward the viewer.

## Scene

| Part | Place (x, z) | Details |
| --- | --- | --- |
| Big tree | 0, 0 | Two trunks and four limbs, more than 14 m to the last twigs. 67 boughs that split twice into six. Grey cracked bark, with orange wood where it has peeled |
| Leaves on the tree | | 420 thin copper leaves in clusters of ten, and 40 more that are always falling |
| Dog | walks a loop around 0.7, 2.1 | 23 melted capsules, one skin, 14 shells of fur. Dark coat, white chest, folded ears, amber eyes. Stands 9 seconds, walks 9 seconds, and turns its head to you when it stands |
| Lawn | whole yard | 60,000 tufts of seven blades (36,000 on phones), green and straw in large soft patches. 2,600 malachite clovers and 420 fallen leaves. The grass lies flat under the dog |
| Wooden fence | back z −6.5, right x 8, left x −11.5, front z 9.8 | 1.84 m high. The back side shows three rails and warm posts, the other sides show boards |
| Rose bed | −4.2, −5.35 | One red and one pink bush, nine velvet roses each, malachite leaves, 52 scalloped bricks |
| Cream shed | −10.1, −3.5 | Corduroy walls, Damascus steel roof, two stained glass windows, a lamp, a door and two steps |
| Red shed | −10.2, 1.05 | Red barn paint that has peeled off, more on the left door than on the right |
| Ladders | between the sheds | One bare and one white, leaning |
| Path | x −6.6 | Terrazzo with chips of rust, sand, slate blue and violet, and a round slab |
| Smoker | 6.9, −4.7 | Drum, firebox and chimney in heat-tinted titanium |
| Covered pile | 6.9, −1.9 | Under a denim cover with golden double stitches and a hem that moves in the wind |
| Gold shrub | 11.2, −0.5 | Behind the right fence, 3,600 gold leaves |
| Green tree | −14.6, −6.5 | Behind the sheds, 2,600 malachite leaves |
| Pines and bare trees | behind the back fence | Three pines and nine thin trees without leaves |
| Warehouse | z −19 | 110 m of white corrugated metal, red posts and lines, a pale roof with dark vents |
| Clouds | 20 to 38 m up | Six knitted wool clouds of nine balls each. They breathe and drift slowly around the yard |

The photos don't show the left and the front fence, so those two are a guess.

## Colour

| Where | Colours |
| --- | --- |
| Sky | Pale blue at the horizon, strong blue above, violet-blue at the top, with strokes of turquoise and lilac, and warm strokes near the sun |
| Lawn | Two greens and two straws |
| Tree | Cool grey and warm orange-brown |
| Strong spots | Red and hot pink roses, gold shrub, red lines on the warehouse, rainbow titanium, blue denim |
| Quiet parts | Silver-grey fence, cream corduroy, dark dog |

Blue sky and gold leaves are opposite colours. The red of the roses comes back far behind them on the warehouse, so the front and the back of the picture belong together.

## Light

| Light | Details |
| --- | --- |
| Sun | Warm cream (`#ffe2b8`), strength 5.2, from the right, the front and 33° above the ground. One shadow map of 2,048 by 2,048 |
| Sky | The painted sky is turned into soft light from all sides, strength 0.75. That is why the shadows are blue |
| Glow | Leaves, petals and wool let a little light through |

## Sky

The sky is one long painting, 4,096 by 1,024 dots (3,072 wide on phones), on the inside of a ball with a radius of 200 m. It starts with 9,000 brush strokes. About 80 new ones are added every second, and each needs around a second to be drawn from end to end. Nothing is ever wiped away, so new strokes slowly cover the old ones.

## Film

Ten shots of nine seconds, then it starts again. In each one the focus stays on the first subject, slides to the second between 42 % and 62 % of the shot, and stays there. The angle of view closes by 16 % on the way.

| Shot | Camera (x, y, z) | Focus from | Focus to | Angle |
| --- | --- | --- | --- | --- |
| 1 | −1.6, 1.15, 7.6 | Dog | Big tree | 60° |
| 2 | beside the dog | Dog | Trunk | 46° |
| 3 | beside the dog, close | Chest | Muzzle | 36° |
| 4 | 1.9, 1.5, 3 | Trunk | Crown and sky | 58° |
| 5 | 3.2, 1.5, 1.2 | Denim cover | Gold shrub | 48° |
| 6 | 2.6, 0.45, 4.6 | Grass | Trunk | 46° |
| 7 | −2.9, 1.35, −3 | Pink rose | Warehouse and pines | 44° |
| 8 | −4.7, 1.4, −3.6 | Red rose | The next red rose | 36° |
| 9 | −4.4, 1.5, 1.4 | Red shed | Cream shed | 54° |
| 10 | −3, 1.4, 5 | Wool cloud | Dog's muzzle | 50° |

The camera never cuts. It walks from one place to the next, held by soft springs, with a small hand shake and a slight bob of the steps. It goes around the trunk and stays inside the yard.

## Lens

| Setting | Value |
| --- | --- |
| Depth of field | 48 samples in a spiral, with the blur worked out from the real distance of every dot |
| Focus | The film's own subject, or whatever is under the pointer in the free camera |
| Aperture | f/1.2 to f/22 |
| Finish | Soft glow around bright spots, a film curve, darker corners, colour raised by 12 % |
| Size | Drops by itself when the device is slow |

## Free camera

| Input | What it does |
| --- | --- |
| Move the mouse | Look around, not inverted |
| W A S D or arrows | Walk. Shift is faster |
| E or Space, Q or C | Up, down |
| Scroll | Zoom, from 80° to a 6° telephoto |
| Shift + scroll | Aperture |
| Button in the corner | Aperture in steps |
| Drag, on a phone | Look around |
| Two fingers | Walk and zoom |

After three seconds without input, or when the mouse leaves the window, the camera goes back to wandering on its own.

It was tested in a browser on a computer, in landscape and in portrait, with mouse, keys and simulated touch. It has not been tested on a real phone.

## Photos

The six photos that the yard was built from are in [`photos/`](photos/).

| Photo | Used for |
| --- | --- |
| [Big tree](photos/big-tree.jpg) | The figure of the trunks, the bark, the warehouse |
| [Dog and trunk](photos/dog-and-trunk.jpg) | The dog and the roots |
| [Tree and dog](photos/tree-and-dog.jpg) | The right fence and the gold shrub |
| [Rose bed and fence](photos/rose-bed-and-fence.jpg) | The back fence and the bricks |
| [Rose bush](photos/rose-bush.jpg) | The flowers and the leaves |
| [Sheds and path](photos/sheds-and-path.jpg) | Both sheds, the ladders and the path |
