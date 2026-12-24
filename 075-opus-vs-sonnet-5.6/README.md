# 075: Claude Opus 5.6 vs Sonnet 5.6: Same 7 Builds, Same Prompts

Video: link coming.

Seven prompts, each sent once to Claude Opus 5.6 and once to Claude Sonnet 5.6 through Claude Code. The model had no file tools. It returned one HTML document and a local recorder wrote it to `index.html`. Nothing in `first-tries/` was edited after it came back.

## Prompts

The files in `prompts/` are exactly what each model received, including the wrapper lines about delivery. Three tests also had an input file, included next to the prompt.

| # | Test | Prompt | Input |
|---|---|---|---|
| 1 | The surf game | [1-surf-game.txt](prompts/1-surf-game.txt) | none |
| 2 | An ad in the style of a Stripe launch | [2-launch-ad.txt](prompts/2-launch-ad.txt) | `stripe-wordmark.svg`, not included (see below) |
| 3 | The exploding watch | [3-exploding-watch.txt](prompts/3-exploding-watch.txt) | [3-dial.png](prompts/3-dial.png) |
| 4 | Sketch to 3D room | [4-sketch-to-3d-room.txt](prompts/4-sketch-to-3d-room.txt) | [4-studio.png](prompts/4-studio.png) |
| 5 | The escape room | [5-escape-room.txt](prompts/5-escape-room.txt) | none |
| 6 | Explaining the median | [6-explain-the-median.txt](prompts/6-explain-the-median.txt) | none |
| 7 | The dashboard trap | [7-dashboard-trap.txt](prompts/7-dashboard-trap.txt) | [7-views.csv](prompts/7-views.csv) |

## First tries

`first-tries/<test>/opus/index.html` and `first-tries/<test>/sonnet/index.html` are the first attempt from each model, unedited. Each one is a single file. Open it in Chrome by double-clicking; the inputs it needs (`dial.png`, `studio.png`, `views.csv`) are in the same folder.

| Test | Opus | Sonnet |
|---|---|---|
| 1 Surf game | [opus](first-tries/1-surf-game/opus/index.html) | [sonnet](first-tries/1-surf-game/sonnet/index.html) |
| 3 Exploding watch | [opus](first-tries/3-exploding-watch/opus/index.html) | [sonnet](first-tries/3-exploding-watch/sonnet/index.html) |
| 4 Sketch to 3D room | [opus](first-tries/4-sketch-to-3d-room/opus/index.html) | [sonnet](first-tries/4-sketch-to-3d-room/sonnet/index.html) |
| 5 Escape room | [opus](first-tries/5-escape-room/opus/index.html) | [sonnet](first-tries/5-escape-room/sonnet/index.html) |
| 6 Explaining the median | [opus](first-tries/6-explain-the-median/opus/index.html) | [sonnet](first-tries/6-explain-the-median/sonnet/index.html) |
| 7 Dashboard trap | [opus](first-tries/7-dashboard-trap/opus/index.html) | [sonnet](first-tries/7-dashboard-trap/sonnet/index.html) |

Test 2, the ad, is not in `first-tries/`. The prompt asked the model to inline Stripe's official wordmark, so the returned HTML contains Stripe's logo. That file and `stripe-wordmark.svg` stay out of this repo. The prompt itself is included. Get the wordmark from Stripe if you want to run the test yourself.

## Improved surf game

The surf game you see played in the video is not the first try. It came from 11 more agent runs on top of the Opus first try. That version is in [improved/surf-final/index.html](improved/surf-final/index.html). It is labeled here so nobody mistakes it for a one-shot result.

## Controls

- Surf game: A/D or arrows to steer, W to pump, Space to jump, R to restart.
- Escape room: click to lock the mouse, WASD or arrows to walk, E or click to interact.
- Watch: drag the slider to take the watch apart.
- Room: drag to orbit, buttons for overhead and the camera's view.
