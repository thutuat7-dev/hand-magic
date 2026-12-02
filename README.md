# Hand Magic

Interactive single-file HTML5 `<canvas>` + Web Audio API experiments controlled with hand gestures (MediaPipe Hands).

## Live Demo (GitHub Pages)

- **Launcher**: https://thutuat7-dev.github.io/hand-magic/
- **Hand-Controlled ASCII Christmas Tree**: https://thutuat7-dev.github.io/hand-magic/ascii-christmas-tree-hands.html
- **12s Auto-Play ASCII Short Film** *(zero network requests)*: https://thutuat7-dev.github.io/hand-magic/ascii-christmas-tree-film.html

## ASCII Christmas Tree — 6 Hand Gestures

Open `ascii-christmas-tree-hands.html` in Chrome (over `https://` or `http://localhost`), click **Enable Camera & Start**, and perform the 6 gestures in sequence (hold ~0.2s per step):

| Step | Gesture | Effect |
|---|---|---|
| 1 | **Open Palm** 🖐️ | Falling light lands, golden stage disc spreads, trunk rises |
| 2 | **Lift Hand Up** (hold in upper frame) | Growth ring climbs and grows the 150,000-point 3D tree |
| 3 | **Pinch 👌/🤏** *(or 1 Finger ☝️ / 2 hands together)* | Ring closes into the tip and champagne star blooms |
| 4 | **Peace Sign ✌️** *(or lower hand down)* | Twin comets spiral down and ignite 5,000 rainbow & gold lights |
| 5 | **Closed Fist ✊** | Five ASCII gifts pop up one by one |
| 6 | **Open Palm 🖐️** | White running reindeer leaps out of the tree and orbits continuously |

*(Press `Space` at any time for a silent manual step advance.)*

## Run Locally

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/` in Chrome.
