# Squat Rep Tracker

Webcam-based squat counter using MediaPipe Pose (Tasks API) + OpenCV.

> Originally planned around CMU OpenPose via `cv2.dnn`, but the CMU weights server is offline. Switched to MediaPipe Pose, which ships a 6 MB `.task` model from Google's storage.

## Setup

```
pip install -r requirements.txt
python squat_tracker.py
```

On first run, the script downloads `pose_landmarker_lite.task` (~6 MB) into `./models/` automatically.

## Hotkeys

| Key | Action |
|-----|--------|
| q   | Quit   |
| r   | Reset rep counter |
| p   | Pause / resume |

Focus the video window before pressing keys.

## Tips

- Stand 6–8 ft from the camera so your full body fits in frame.
- A side-on stance gives the cleanest hip/knee/ankle landmarks.
- MediaPipe Pose runs ~20–30 FPS on CPU — plenty for live use.
- If the HUD shows `Step into view`, the model can't locate your legs. Move back or improve lighting.

## How counting works

The script computes the angle at your knee from the hip → knee → ankle vectors (averaging left and right when both are visible). A rep is counted when the knee angle:

1. Drops below **100°** (you've squatted down), then
2. Rises above **160°** (you've stood back up).

The two thresholds prevent jitter at the midpoint from inflating the count. The minimum angle reached during the rep drives the form cue (`Great depth!`, `Good rep`, `Go lower`).

## Files

| File | Purpose |
|------|---------|
| `squat_tracker.py` | Main script (pose detection, rep counter, HUD, auto-downloads model) |
| `requirements.txt` | Python dependencies |
| `models/`          | Created on first run; holds the MediaPipe pose model |
