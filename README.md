# Shot form analyzer

A basketball coaching tool that measures jump shot form from video, entirely in the browser.

- **Upload a clip** (side or front view, ideally filmed at 60 fps). It tracks the shooter with MediaPipe Pose, finds the dip, set point, release and follow-through, and measures knee bend, elbow angle at the set point, arm extension and angle at release, release height, follow-through hold, release timing, and (front view) elbow flare and sideways drift.
- **Live camera** scores each shot as it happens and can save it to the player's history automatically.
- **Shot videos are kept.** Every saved shot keeps its video (the uploaded clip, or a recording of the live shot that starts a couple of seconds before it). Watch it again at ¼, ½ or full speed, or download it, from the player's history.
- **Shooting sessions.** Set a number of shots (say 10) and film them with Live camera, as several clips, or as one long video (the app finds each shot in it). The session report shows each measure shot by shot, flags **habits** (out of target on most shots), **inconsistencies** (too much spread from shot to shot), measures that differ between **makes and misses** once shots are tagged, and measures that **fade late in the session**. It then ranks the top three fixes, each with what the data shows, why it matters, a cue and a drill, and compares with the player's previous session. Shots that weren't real shots or tracked badly can be left out.
- **60 fps measuring.** Uploaded clips and every shot found in a long video are measured frame by frame at 60 fps. Live camera asks the phone for 60 fps and tracks as fast as the device can; when live stops, each saved shot's recording is re-measured frame by frame at 60 fps, so the saved numbers don't depend on the phone's speed.
- **Wide, sideways filming.** Turn the phone sideways for a wider view; the view follows the phone when it turns. Phones that list their lenses (such as iPhones in Safari) get a Camera picker with the ultra wide (0.5×) lens, and phones that zoom below 1× get a Zoom out button.
- If the camera is blocked, the app explains why (preview page, permission turned off, camera in use) with steps for iPhone, Android and computers, and offers recording with the phone's own camera app instead.
- Targets are editable per player. History is stored in the browser (localStorage, videos in IndexedDB) on the device. No video leaves the device.

## Files

- `index.html`: the whole app
- `lib/vision_bundle.mjs`, `wasm/`: `@mediapipe/tasks-vision` 1.2.3, self-hosted
- `models/`: MediaPipe pose landmarker models (full for clips, lite for live)

Serve the folder over HTTPS (GitHub Pages works). The camera needs HTTPS.
