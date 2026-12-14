# Shot form analyzer

A basketball coaching tool that measures jump shot form from video, entirely in the browser.

- **Upload a clip** (side or front view, ideally filmed at 60 fps). It tracks the shooter with MediaPipe Pose, finds the dip, set point, release and follow-through, and measures knee bend, elbow angle at the set point, arm extension and angle at release, release height, follow-through hold, release timing, and (front view) elbow flare and sideways drift.
- **Live camera** scores each shot as it happens and can save it to the player's history automatically.
- Targets are editable per player. History is stored in the browser (localStorage) on the device. No video leaves the device.

## Files

- `index.html`: the whole app
- `lib/vision_bundle.mjs`, `wasm/`: `@mediapipe/tasks-vision` 1.2.3, self-hosted
- `models/`: MediaPipe pose landmarker models (full for clips, lite for live)

Serve the folder over HTTPS (GitHub Pages works). The camera needs HTTPS.
