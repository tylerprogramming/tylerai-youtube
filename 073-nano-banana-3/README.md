# 073: I Tested Nano Banana 3 on 8 Image Tasks

Video: link coming.

Eight image tests on Google's Nano Banana 3, run through [Kie AI](https://kie.ai/nano-banana-3). Model `nano-banana-3`, except test 2 which also uses `nano-banana-3-layer-decomposition`. Prompts are listed in the order the video shows them, with the resolution and aspect ratio used.

Some prompts came from other creators. Each one says who, links the source, and says whether the text is exact or adapted. Exact means the words match what they published. Adapted means the idea is theirs and the words were changed.

Credits: [Higgsfield AI](https://www.youtube.com/watch?v=Lu8XtPFV2gw), [CyberJungle](https://www.youtube.com/watch?v=6Mu7AoGCYBY), [Nate Herk](https://www.youtube.com/watch?v=7DuqiSJj5kA), [Nick Saraev](https://www.youtube.com/watch?v=8ng0vpfJ1YU).

## 1. Swap one can

Idea from Higgsfield AI, who did it on a supermarket shelf ([source, 0:34](https://www.youtube.com/watch?v=Lu8XtPFV2gw&t=34s)). The shelf is ours. The edit prompt is their exact text.

**A. Make the shelf. Ours. 2K, 16:9, no input image.**

```
Straight-on commercial photograph, a full refrigerated store display of aluminum soda cans. Three horizontal rows of eleven cans each, all upright, evenly spaced, no overlaps or cropping, every can front visible. Exactly one red can labeled FOX in white with a white fox icon in the exact center of the middle row. The other cans are a varied mix of cobalt blue, white, teal, mint and black, with vivid unique typography and fruit symbols. No other red cans. Slim white shelf edges with small black price labels. Crisp photoreal detail throughout, bright even supermarket lighting, no people.
```

**B. Edit the shelf. Higgsfield AI, exact. 2K, auto, input: the shelf from A.**

```
Replace the red can with a yellow one called SUNNY. Touch nothing else.
```

What happened: only the middle can changed and the price stayed. The small "12 fluid ounces" line under the can was dropped. Results: [before](results/01-shelf-before.jpg), [after](results/01-shelf-after-sunny.jpg).

## 2. A mountain in layers

Idea from Nate Herk, who split an image into planes and moved them for parallax ([source, 2:22](https://www.youtube.com/watch?v=7DuqiSJj5kA&t=142s)). The landscape, the layer list and the Claude Code brief are ours. The website was built with his [scroll-craft](https://github.com/nateherkai/scroll-craft) plugin.

**A. Make the landscape. Ours. 2K, 16:9, no input image.**

```
A cinematic editorial landscape photograph at dawn in the Dolomites. Layered silhouettes with clearly separated depths. Pale apricot sky with broad clean open space in the upper left, distant blue mountain ranges in mist, a jagged sunlit limestone peak on the right, dark pine forest across the valley, and a dark, close rocky ledge rising on the lower right with a single small hiker in a bright orange jacket seen from behind, boots planted on the ledge. Dramatic scale. Natural film grain. Wide landscape, photoreal, no text, no logos, no graphics.
```

**B. Split it. Ours. Model `nano-banana-3-layer-decomposition`, 2K, input: the landscape from A. Sent as a `layer_prompts` array, not one sentence.**

```
["sky and distant blue mountain ranges", "sunlit limestone peak", "pine forest across the valley", "foreground rock ledge with the orange jacket hiker standing on it"]
```

**C. Build the page. Ours, run in Claude Code with the scroll-craft plugin loaded and the layers in an `assets/` folder.**

```
Use Nate Herk's scroll-craft skill from the loaded plugin. Build one offline, scroll-driven trail story called First Light, using only the existing assets in this folder. Use ridge0.jpg from the assets folder as a reference and reduced-motion fallback. Stack planes0.jpg, planes1.png, planes2.png and planes3.png in that order, full canvas, one shared crop. Start by matching the reference. Set real selectable FIRST LIGHT type behind the limestone peak. As I scroll, move the ledge faster than the forest and the peak, keeping the hiker on the rock. Reveal the words, then let me toggle Original and Layers at the starting position. Leave a visible keyboard-accessible control to replay. Keep the hiker visible on phones. No remote assets, image generation, provider calls, installs, deployment, git or edits outside this folder. Write index.html here with inline CSS and JavaScript, using the supplied local images. Stop if those assets are insufficient. Report what you actually checked.
```

Results: [original](results/02-mountain-original.jpg), [the four layers](results/02-mountain-layers.jpg). The built page is in [code/mountain-website/](code/mountain-website/). Open `index.html` and scroll. The images in its `assets/` folder are half size (1360 px wide) to keep the repo small.

## 3. My thumbnails

Adapted from Nick Saraev, who reused a thumbnail that worked as the style reference for a new one ([source, 7:27](https://www.youtube.com/watch?v=8ng0vpfJ1YU&t=447s)). His brief was spoken; this text is ours, written in the same shape for our inputs.

**Three inputs in this order: an old thumbnail, a portrait, a frame from the camera. 2K, 16:9. The same request was sent four times as four separate calls, not an edit chain.**

```
I'm making a YouTube video about Nano Banana 3 and I need a thumbnail. Image 1 is a well-performing thumbnail I made before. Stick to the same general style: the same dark background, the same man on the right at the same size, a heavy white condensed headline stacked on the left with one line on a bright yellow box. Images 2 and 3 are photos of the same man. Keep his face exactly as it is in them: same hair, same beard, same age. Make three changes. One: the headline reads "NANO BANANA 3" on three lines, and only the "3" sits on the yellow box (#FCF506). Two: where the app icon floated above his open hand, he now holds one ripe yellow banana in that hand. Three: he looks at the banana with his eyebrows raised and a half smile, like he is impressed. No other text, no logos, no extra objects.
```

The input photos and the results are pictures of Tyler, so they are not in this repo.

## 4. Brand color and a sign

From CyberJungle, who repainted a machine and changed sign lettering ([source, 4:27](https://www.youtube.com/watch?v=6Mu7AoGCYBY&t=267s)). All four prompts are exact text from their published prompt document. Each edit takes the previous result as its only input.

**A. Make the cafe. CyberJungle, exact. 2K, 16:9, no input image.**

```
Cinematic 16:9 film still, photoreal. A tiny corner café at blue hour seen from the customer side of the counter. A woman barista in her late twenties with dark curly hair tied back, olive green apron over a cream shirt, stands behind the counter looking down as she tamps coffee. On the counter to her left a glossy red espresso machine. Above the counter a single brass pendant lamp that is switched off. On the wall behind her a hand-painted sign with brush lettering reading exactly "OPEN LATE". In the foreground on a polished white marble counter that mirrors it, a white paper takeaway cup with a curved kraft label reading "CORNER CAFÉ". On the right a large window onto a wet street with soft blue dusk light and a few warm street lamps. 35 mm lens, shallow depth of field, natural practical light, fine film grain, rich but natural colour. No other text.
```

**B. The hex color. CyberJungle, exact. 2K, auto, input: A.**

```
Make the espresso machine #7A5CFF. Change nothing else.
```

**C. The sign. CyberJungle, exact. 2K, auto, input: B.**

```
Change the sign to read "OPEN ALL NIGHT". Keep the hand-painted brush lettering and the wooden board. Change nothing else.
```

**D. The font. CyberJungle, exact. 2K, auto, input: C.**

```
Set the sign text in Futura Extra Bold. Same words, same board. Change nothing else.
```

What happened: the machine turned purple and nothing else moved, but the color measured #553479 in the lit band, not #7A5CFF. Result: [the four steps side by side](results/04-cafe-sequence.jpg).

## 5. The running cat

From Higgsfield AI, who made a sprite sheet and played it in a browser ([source, 5:14](https://www.youtube.com/watch?v=Lu8XtPFV2gw&t=314s)). Exact text. The player page is ours.

**Higgsfield AI, exact. 2K, 8:1, transparent background, no input image.**

```
Game sprite sheet, one single horizontal row of exactly 8 equal square cells, transparent background, no grid lines, no text. A samurai cat in a hand-painted cel-shaded style, side view facing right: grey-blue cat, straw hat, dark indigo armour with gold trim, long red scarf, sheathed katana on the back. The 8 frames are a run cycle in order, feet on the same baseline in every cell, character centred in each cell. No motion lines, no effects, no shadows.
```

The sheet came back as 5632 x 704 px, eight 704 px squares with real transparency. Open [code/sprite-player/play.html](code/sprite-player/play.html) and hold the right arrow. The `run.png` next to it is a half-size copy (2816 x 352) to keep the repo small; the page scales it, so it plays the same.

## 6. Lighting and camera angle

From Higgsfield AI, who tried new camera positions and new light on a still ([source, 6:49](https://www.youtube.com/watch?v=Lu8XtPFV2gw&t=409s)). The input was a frame from Tyler's own camera in his studio. Both calls used the original frame, not each other's output. The video shows the relight first, then the top-down request.

**A. Relight. Higgsfield AI, adapted: their text said "the house", ours says "the room". 2K, auto, input: the camera frame.**

```
Relight this exact frame. Change only the lighting: the room is dark, one hard spotlight from above.
```

**B. New camera. Higgsfield AI, exact. 2K, auto, input: the camera frame.**

```
Same scene, same moment, new camera position: top-down.
```

What happened: the spotlight was convincing. "Top-down" came back as a high angle, not overhead; face, shirt and doors still visible.

Then three room swaps, all starting from the high-angle image B returned, never from each other. These prompts are ours.

**C. Greenhouse. Ours. 2K, auto, input: B.**

```
Keep me, my chair, pose, clothing and camera angle fixed. Replace the entire room with a sunlit tropical greenhouse. Tall arched iron and glass roof, lush oversized emerald banana leaves, terracotta tiled floor, dappled morning sunlight and small orange flowers. Leaves frame the outside edges only. No text or logos. Photorealistic interior photography. Keep my face, eyes, hair, beard, expression, grey shirt, arms, hands, body scale and exact position pixel-aligned to this input. Only edit the background. No new people, no foreground obstructions. Preserve this high-angle 16:9 camera framing without moving or cropping in.
```

**D. Mountain lodge. Ours. 2K, auto, input: B.**

```
Keep me, my chair, pose, clothing and camera angle fixed. Replace the entire room with a firelit mountain lodge. Warm walnut beams, a real stone fireplace glowing bright amber on the left, red woven rug and floor-to-ceiling windows onto snowy pine trees at blue hour on the right. No text or logos. Photorealistic interior photography. Keep my face, eyes, hair, beard, expression, grey shirt, arms, hands, body scale and exact position pixel-aligned to this input. Only edit the background. No new people, no foreground obstructions. Preserve this high-angle 16:9 camera framing without moving or cropping in.
```

**E. Lunar observatory. Ours. 2K, auto, input: B.**

```
Keep me, my chair, pose, clothing and camera angle fixed. Replace the entire room with a lunar observatory. Huge curved panoramic viewport behind the man with a luminous blue Earth high on the left above a cratered lunar horizon, white ribbed spacecraft interior, dark graphite floor and warm amber practical lights. A believable physical movie set, no holograms. No text or logos. Photorealistic interior photography. Keep my face, eyes, hair, beard, expression, grey shirt, arms, hands, body scale and exact position pixel-aligned to this input. Only edit the background. No new people, no foreground obstructions. Preserve this high-angle 16:9 camera framing without moving or cropping in.
```

The input frame and the results show Tyler and his room, so they are not in this repo.

## 7. The menu

From CyberJungle's published prompt document, a companion prompt to the newspaper test in their video ([source, 8:21](https://www.youtube.com/watch?v=6Mu7AoGCYBY&t=501s)). Exact text.

**CyberJungle, exact. 4K, 3:4, no input image.**

```
Photoreal photograph of a printed restaurant menu on cream paper lying on a linen tablecloth, fully readable. Top: "OSTERIA LUNA" and under it "Dinner menu". Section "STARTERS": "Burrata, blood orange, pistachio · 12", "Grilled octopus, potato, paprika oil · 16", "Beef carpaccio, rocket, parmesan · 15". Section "PASTA": "Tagliatelle al ragù · 18", "Cacio e pepe · 15", "Ravioli, ricotta, lemon, sage butter · 19". Section "MAINS": "Sea bass, fennel, salsa verde · 27", "Veal milanese, lemon, capers · 29". Section "DESSERT": "Tiramisù · 9", "Panna cotta, sour cherry · 8". Footer in small italics: "Please tell us about any allergies. Service is not included." A fork and a wine glass at the edge of frame.
```

What happened: all ten dishes, prices and accents came back right. "Dinner menu" came back in capitals. Result: [menu, reduced to 1200 px](results/07-menu-1200.jpg).

## 8. Five shots from one image

From Higgsfield AI, who cut several shots out of one village frame ([source, 9:32](https://www.youtube.com/watch?v=Lu8XtPFV2gw&t=572s)). Exact text. The five crops are ours, each a native 1920 x 1080 cut from the 10880 x 6120 result.

**Higgsfield AI, exact. 8K, 16:9, no input image.**

```
A small Japanese fishing village on a rocky coast in late-afternoon light: a harbour with three boats, a fisherman mending a net, a gate on a rock offshore.
```

Results: [the full frame at 1080p](results/08-village-1080p.jpg), [the five crops](results/08-five-shots-sheet.jpg). The 8K original is 39 MB and is not in the repo.

## Cost

Everything in the video cost under $2 in Kie credits.
