# The mandarin

A path-traced close-up made with three.js: a woman peels a mandarin in a sunlit café. It comes as a 10-second film, as layers you can compare, and as a live renderer.

![Preview](the-mandarin-preview.jpg)

| File | What it is |
| --- | --- |
| [`the-mandarin.html`](the-mandarin.html) | The film, its layers and the live renderer. Keep the video and `layers` beside it |
| [`the-mandarin.mp4`](the-mandarin.mp4) | The film alone |
| [`the-mandarin-prompt.md`](the-mandarin-prompt.md) | The prompt |
| [`the-mandarin-scene-and-camera.md`](the-mandarin-scene-and-camera.md) | Full scene, light and camera details |
| [`objects/`](objects/) | Each object alone, as a page and a 560-token text |
| [`the-mandarin.skill`](the-mandarin.skill) | How it was made with three.js |

The object pages render on your graphics chip and need a fairly recent computer or phone.

## Objects

| Object | Page | Text | Preview |
| --- | --- | --- | --- |
| Woman | [HTML](objects/woman/the-mandarin-woman.html) | [TXT](objects/woman/the-mandarin-woman.txt) | <img src="objects/woman/the-mandarin-woman-preview.jpg" width="200" alt="Woman"> |
| Holding hand | [HTML](objects/holding-hand/the-mandarin-holding-hand.html) | [TXT](objects/holding-hand/the-mandarin-holding-hand.txt) | <img src="objects/holding-hand/the-mandarin-holding-hand-preview.jpg" width="200" alt="Holding hand"> |
| Peeling hand | [HTML](objects/peeling-hand/the-mandarin-peeling-hand.html) | [TXT](objects/peeling-hand/the-mandarin-peeling-hand.txt) | <img src="objects/peeling-hand/the-mandarin-peeling-hand-preview.jpg" width="200" alt="Peeling hand"> |
| Mandarin | [HTML](objects/mandarin/the-mandarin-mandarin.html) | [TXT](objects/mandarin/the-mandarin-mandarin.txt) | <img src="objects/mandarin/the-mandarin-mandarin-preview.jpg" width="200" alt="Mandarin"> |
| Jumper | [HTML](objects/jumper/the-mandarin-jumper.html) | [TXT](objects/jumper/the-mandarin-jumper.txt) | <img src="objects/jumper/the-mandarin-jumper-preview.jpg" width="200" alt="Jumper"> |
| Fern | [HTML](objects/fern/the-mandarin-fern.html) | [TXT](objects/fern/the-mandarin-fern.txt) | <img src="objects/fern/the-mandarin-fern-preview.jpg" width="200" alt="Fern"> |
| Café | [HTML](objects/cafe/the-mandarin-cafe.html) | [TXT](objects/cafe/the-mandarin-cafe.txt) | <img src="objects/cafe/the-mandarin-cafe-preview.jpg" width="200" alt="Café"> |

Each text is exactly 560 tokens, counted with the `o200k_base` tokenizer. Other tokenizers will give a slightly different count.

## Credit

The body, skin photo and lash shapes come from MakeHuman and its CC0 asset library (Data Collection AB, Joel Palmius, Jonas Hauquier). Ray tracing uses three-mesh-bvh.
