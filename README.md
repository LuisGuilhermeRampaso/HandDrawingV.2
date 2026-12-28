# Air Canvas

Draw in the air with your hands, using only a webcam. The app finds your hands in the video and turns the movement of your index finger into strokes on the screen.

**[Open the live demo](https://desenhe.vercel.app)** (it needs a camera)

## How to use it

| Gesture or key | Action |
|---|---|
| Index finger up | Draw |
| Index and middle fingers up | Move without drawing |
| Hands together | Clear the canvas |
| `Ctrl+Z` | Undo the last stroke |
| `Ctrl+S` | Save the drawing as a PNG |

You can draw with both hands at the same time, choose from eight colors, change the brush size and darken the camera image.

## Run it locally

Requires a webcam and Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/LuisGuilhermeRampaso/HandDrawingV.2.git
cd HandDrawingV.2
npm install
npm run dev
```

Open `http://localhost:5173` and allow the camera. The first load needs internet, because the hand tracking model is downloaded from Google and its runtime from jsDelivr.

## Technical decisions

- **The video stays on your device.** [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) finds 21 points per hand inside the browser, using WebAssembly and the GPU. The app has no server.
- **Drawing does not go through React state.** Points, strokes and particles live in refs and go straight to a canvas, so React does not have to render for each new point. State is kept for the controls.
- **Smooth lines.** Hand tracking shakes a little. A moving average of the last positions reduces it, and quadratic curves join the points.
- **Undo replays the drawing.** Each stroke is saved as a list of points. Undo removes the last one and draws the others again.
- **Clearing needs two real hands.** The gesture only counts when a left and a right hand are close together, with a pause before it can happen again. This avoids clearing the drawing by accident.
- **The image fills the screen on any device.** The video is cropped to fit, so hand positions are converted to match what the user sees.

## Project structure

```
src/
├── components/AirCanvas.tsx    Camera view, canvas, gestures and controls
├── hooks/useHandTracker.ts     MediaPipe setup, camera and detection loop
└── utils/drawingLogic.ts       Smoothing, curves and drawing gesture
```

Built with React 19, TypeScript, Vite, Tailwind CSS and MediaPipe Tasks Vision.

## Known limits

- There are no automated tests yet.
- Tracking depends on the light and on the camera quality.

## License

MIT © [Luis Guilherme Rampaso](https://github.com/LuisGuilhermeRampaso)
