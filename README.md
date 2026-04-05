# wastetime

An interactive 3D particle system built with Three.js and MediaPipe Hands.

## Controls

- 🙌 Raise both hands: expand the particle field
- ⬇️ Move both hands downward: contract the particle field
- 👌 Pinch with either hand: switch particle shapes

## Run locally

1. Start a local server in the project folder:
   ```bash
   python3 -m http.server 8123
   ```
2. Open `http://127.0.0.1:8123/Index.html`
3. Allow webcam access when your browser asks

## Stack

- Three.js
- MediaPipe Hands
- Vanilla HTML / JavaScript

## Credits

Based on the original interactive particle demo by [Muhammad Zeeshan Islam](https://github.com/zeeshan020dev), adapted here with dual-hand expansion and contraction controls.
