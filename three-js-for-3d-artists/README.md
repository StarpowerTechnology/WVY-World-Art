# Three.js for 3D artists

A black and white website that teaches how to make 3D art with three.js: 13 chapters, 42 live examples whose code you can edit, 44 materials, and an opening film you can fly through.

![Preview](preview.jpg)

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The whole website. Keep the `img` folder beside it |
| [`film.html`](film.html) | The opening film alone, with a free camera |
| [`prompt.md`](prompt.md) | The prompts, word for word |
| [`scene-and-camera.md`](scene-and-camera.md) | Full scene, light and camera details of the film |
| [`objects/`](objects/) | Each object of the film alone, as a page and a 560-token text |
| [`examples/`](examples/) | Each example of the website as its own page |
| [`three-js-for-3d-artists.skill`](three-js-for-3d-artists.skill) | How it was made with three.js |

## Objects

| Object | Page | Text | Preview |
| --- | --- | --- | --- |
| Malachite sphere | [HTML](objects/malachite-sphere/malachite-sphere.html) | [TXT](objects/malachite-sphere/malachite-sphere.txt) | <img src="objects/malachite-sphere/preview.jpg" width="200" alt="Malachite sphere"> |
| Gold veined cube | [HTML](objects/gold-veined-cube/gold-veined-cube.html) | [TXT](objects/gold-veined-cube/gold-veined-cube.txt) | <img src="objects/gold-veined-cube/preview.jpg" width="200" alt="Gold veined cube"> |
| Yarn ring | [HTML](objects/yarn-ring/yarn-ring.html) | [TXT](objects/yarn-ring/yarn-ring.txt) | <img src="objects/yarn-ring/preview.jpg" width="200" alt="Yarn ring"> |
| Brain coral cone | [HTML](objects/brain-coral-cone/brain-coral-cone.html) | [TXT](objects/brain-coral-cone/brain-coral-cone.txt) | <img src="objects/brain-coral-cone/preview.jpg" width="200" alt="Brain coral cone"> |
| Yarn ball and thread | [HTML](objects/yarn-ball-and-thread/yarn-ball-and-thread.html) | [TXT](objects/yarn-ball-and-thread/yarn-ball-and-thread.txt) | <img src="objects/yarn-ball-and-thread/preview.jpg" width="200" alt="Yarn ball and thread"> |
| Houndstooth cloth | [HTML](objects/houndstooth-cloth/houndstooth-cloth.html) | [TXT](objects/houndstooth-cloth/houndstooth-cloth.txt) | <img src="objects/houndstooth-cloth/preview.jpg" width="200" alt="Houndstooth cloth"> |
| Pebbles | [HTML](objects/pebbles/pebbles.html) | [TXT](objects/pebbles/pebbles.txt) | <img src="objects/pebbles/preview.jpg" width="200" alt="Pebbles"> |
| Wool cloud | [HTML](objects/wool-cloud/wool-cloud.html) | [TXT](objects/wool-cloud/wool-cloud.txt) | <img src="objects/wool-cloud/preview.jpg" width="200" alt="Wool cloud"> |
| Rippled sand | [HTML](objects/rippled-sand/rippled-sand.html) | [TXT](objects/rippled-sand/rippled-sand.txt) | <img src="objects/rippled-sand/preview.jpg" width="200" alt="Rippled sand"> |
| Painted sky | [HTML](objects/painted-sky/painted-sky.html) | [TXT](objects/painted-sky/painted-sky.txt) | <img src="objects/painted-sky/preview.jpg" width="200" alt="Painted sky"> |

Each text is exactly 560 tokens, counted with the `o200k_base` tokenizer. Other tokenizers will give a slightly different count.

## Examples

### Form

| Example | Page | Preview |
| --- | --- | --- |
| **Nest objects to move them together**<br>A child moves, turns and scales with its parent. | [HTML](examples/space/graph/graph.html) | <img src="examples/space/graph/preview.jpg" width="200" alt="Nest objects to move them together"> |
| **Choose a lens before you move the camera**<br>Field of view is your lens. | [HTML](examples/space/lens/lens.html) | <img src="examples/space/lens/preview.jpg" width="200" alt="Choose a lens before you move the camera"> |
| **Know the built-in shapes**<br>Most models start as one of these. | [HTML](examples/space/shapes/shapes.html) | <img src="examples/space/shapes/preview.jpg" width="200" alt="Know the built-in shapes"> |
| **Grow your own forms from one function**<br>A surface is a function: give it u and v from 0 to 1, and it returns a point. | [HTML](examples/space/surfaces/surfaces.html) | <img src="examples/space/surfaces/preview.jpg" width="200" alt="Grow your own forms from one function"> |

### Light

| Example | Page | Preview |
| --- | --- | --- |
| **Light from behind, fill from the sky**<br>The same head under five setups. | [HTML](examples/surface/light/light.html) | <img src="examples/surface/light/preview.jpg" width="200" alt="Light from behind, fill from the sky"> |
| **One physical material makes most things**<br>MeshPhysicalMaterial covers metal, lacquer, glass, velvet and soap film. | [HTML](examples/surface/pbr/pbr.html) | <img src="examples/surface/pbr/preview.jpg" width="200" alt="One physical material makes most things"> |
| **Write a shader when the material runs out**<br>A shader is two small programs on the graphics chip. | [HTML](examples/surface/shader/shader.html) | <img src="examples/surface/shader/preview.jpg" width="200" alt="Write a shader when the material runs out"> |
| **Paint the sky with moving strokes**<br>Each patch of sky holds one brush stroke. | [HTML](examples/surface/sky/sky.html) | <img src="examples/surface/sky/preview.jpg" width="200" alt="Paint the sky with moving strokes"> |

### Characters

| Example | Page | Preview |
| --- | --- | --- |
| **Start with proportions**<br>Artists measure a body in heads. | [HTML](examples/characters/figure/figure.html) | <img src="examples/characters/figure/preview.jpg" width="200" alt="Start with proportions"> |
| **Put bones inside**<br>A skinned mesh is one skin that follows many bones. | [HTML](examples/characters/bones/bones.html) | <img src="examples/characters/bones/preview.jpg" width="200" alt="Put bones inside"> |
| **Mix a face from a few shapes**<br>Morph targets store other versions of the same mesh. | [HTML](examples/characters/face/face.html) | <img src="examples/characters/face/preview.jpg" width="200" alt="Mix a face from a few shapes"> |
| **Make eyes that look back**<br>Living eyes have depth: a coloured iris behind a clear bulging lens, and one sharp highlight on top. | [HTML](examples/characters/eyes/eyes.html) | <img src="examples/characters/eyes/preview.jpg" width="200" alt="Make eyes that look back"> |
| **Simulate long hair**<br>Only 220 hairs are simulated. | [HTML](examples/characters/hair/hair.html) | <img src="examples/characters/hair/preview.jpg" width="200" alt="Simulate long hair"> |

### Animation

| Example | Page | Preview |
| --- | --- | --- |
| **Give each move a weight**<br>Three balls chase the same target. | [HTML](examples/animation/motion/motion.html) | <img src="examples/animation/motion/preview.jpg" width="200" alt="Give each move a weight"> |
| **Blend between moods**<br>Keyframe clips come from Blender files or from arrays you type. | [HTML](examples/animation/clips/clips.html) | <img src="examples/animation/clips/preview.jpg" width="200" alt="Blend between moods"> |
| **Build a walk cycle**<br>A walk is a controlled fall. | [HTML](examples/animation/walk/walk.html) | <img src="examples/animation/walk/preview.jpg" width="200" alt="Build a walk cycle"> |
| **Reach for a point**<br>Inverse kinematics works backwards. | [HTML](examples/animation/reach/reach.html) | <img src="examples/animation/reach/preview.jpg" width="200" alt="Reach for a point"> |
| **Let the rest follow**<br>Only the head of this serpent is animated. | [HTML](examples/animation/follow/follow.html) | <img src="examples/animation/follow/preview.jpg" width="200" alt="Let the rest follow"> |
| **Move a crowd with three rules**<br>Don’t bump your neighbours. | [HTML](examples/animation/flock/flock.html) | <img src="examples/animation/flock/preview.jpg" width="200" alt="Move a crowd with three rules"> |

### Water

| Example | Page | Preview |
| --- | --- | --- |
| **Raise an ocean**<br>Open water is many waves added together. | [HTML](examples/water/ocean/ocean.html) | <img src="examples/water/ocean/preview.jpg" width="200" alt="Raise an ocean"> |
| **Touch the surface**<br>This is a real simulation. | [HTML](examples/water/ripples/ripples.html) | <img src="examples/water/ripples/preview.jpg" width="200" alt="Touch the surface"> |
| **Float things on it**<br>The boats don’t know about physics. | [HTML](examples/water/floating/floating.html) | <img src="examples/water/floating/preview.jpg" width="200" alt="Float things on it"> |
| **Pour a waterfall**<br>Falling water is streaks, not a sheet. | [HTML](examples/water/falls/falls.html) | <img src="examples/water/falls/preview.jpg" width="200" alt="Pour a waterfall"> |
| **Fill a tank with liquid**<br>Here the water is 1,100 drops that push when crowded and pull when apart. | [HTML](examples/water/liquid/liquid.html) | <img src="examples/water/liquid/preview.jpg" width="200" alt="Fill a tank with liquid"> |

### Physics

| Example | Page | Preview |
| --- | --- | --- |
| **Write gravity yourself**<br>A physics engine does three things over and over: speed changes by gravity, place changes by speed, and overlaps get pushed apart. | [HTML](examples/physics/gravity/gravity.html) | <img src="examples/physics/gravity/preview.jpg" width="200" alt="Write gravity yourself"> |
| **Use an engine for boxes**<br>Boxes that stack, topple and spin are hard to write well, so use a library. | [HTML](examples/physics/smash/smash.html) | <img src="examples/physics/smash/preview.jpg" width="200" alt="Use an engine for boxes"> |
| **Drop a sheet and let it fold**<br>Cloth is a net of points joined by threads. | [HTML](examples/physics/cloth/cloth.html) | <img src="examples/physics/cloth/preview.jpg" width="200" alt="Drop a sheet and let it fold"> |
| **Make it soft**<br>Take the cloth idea and close it into a bag. | [HTML](examples/physics/jelly/jelly.html) | <img src="examples/physics/jelly/preview.jpg" width="200" alt="Make it soft"> |

### Nature

| Example | Page | Preview |
| --- | --- | --- |
| **Raise mountains from noise**<br>Add noise at many sizes, fold it so the peaks turn sharp, and you have a range. | [HTML](examples/nature/land/land.html) | <img src="examples/nature/land/preview.jpg" width="200" alt="Raise mountains from noise"> |
| **Grow a tree**<br>A branch is a stick that ends in smaller branches. | [HTML](examples/nature/tree/tree.html) | <img src="examples/nature/tree/preview.jpg" width="200" alt="Grow a tree"> |
| **Draw 24,000 blades in one call**<br>InstancedMesh draws one shape many times, each with its own place, turn, size and colour. | [HTML](examples/nature/grass/grass.html) | <img src="examples/nature/grass/preview.jpg" width="200" alt="Draw 24,000 blades in one call"> |
| **Grow real fur, then print the coat**<br>These are 46,000 curved hairs. | [HTML](examples/nature/fur/fur.html) | <img src="examples/nature/fur/preview.jpg" width="200" alt="Grow real fur, then print the coat"> |
| **Light a fire**<br>Fire and smoke have no surface, so each pixel walks through a box of moving noise and adds up the glow it meets. | [HTML](examples/nature/fire/fire.html) | <img src="examples/nature/fire/preview.jpg" width="200" alt="Light a fire"> |
| **Move 80,000 specks with a formula**<br>Give each particle a few random numbers, and let the vertex shader work out where it is at time T. | [HTML](examples/nature/dust/dust.html) | <img src="examples/nature/dust/preview.jpg" width="200" alt="Move 80,000 specks with a formula"> |
| **Melt shapes together**<br>Here there are no triangles at all. | [HTML](examples/nature/blobs/blobs.html) | <img src="examples/nature/blobs/preview.jpg" width="200" alt="Melt shapes together"> |

### Games

| Example | Page | Preview |
| --- | --- | --- |
| **Let the viewer touch it**<br>A Raycaster shoots a line from the camera through the pointer and reports what it hits and where. | [HTML](examples/games/touch/touch.html) | <img src="examples/games/touch/preview.jpg" width="200" alt="Let the viewer touch it"> |
| **Steer a character**<br>Hold anywhere on the ground and he runs there. | [HTML](examples/games/control/control.html) | <img src="examples/games/control/preview.jpg" width="200" alt="Steer a character"> |
| **Finish a tiny game**<br>Slide the bowl, catch the gold, avoid the black. | [HTML](examples/games/play/play.html) | <img src="examples/games/play/preview.jpg" width="200" alt="Finish a tiny game"> |

### Film

| Example | Page | Preview |
| --- | --- | --- |
| **Finish the picture after it is drawn**<br>An EffectComposer draws the scene to a hidden picture, then passes it through effects in order: bloom, then your own grade, then output. | [HTML](examples/cinema/grade/grade.html) | <img src="examples/cinema/grade/preview.jpg" width="200" alt="Finish the picture after it is drawn"> |
| **Pull focus from one thing to the next**<br>Tap an object to focus on it. | [HTML](examples/cinema/focus/focus.html) | <img src="examples/cinema/focus/preview.jpg" width="200" alt="Pull focus from one thing to the next"> |
| **Direct a camera that feels held**<br>A film is a list of shots. | [HTML](examples/cinema/rig/rig.html) | <img src="examples/cinema/rig/preview.jpg" width="200" alt="Direct a camera that feels held"> |

### Ship

| Example | Page | Preview |
| --- | --- | --- |
| **Count draw calls first**<br>The same 1,600 blocks, drawn three ways. | [HTML](examples/ship/speed/speed.html) | <img src="examples/ship/speed/preview.jpg" width="200" alt="Count draw calls first"> |

The 44 materials are in the Materials chapter of [`index.html`](index.html), each with its code.
