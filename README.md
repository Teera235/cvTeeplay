<p align="center">
  <img src="docs/images/hero.png" alt="cvTeeplay: learning computer vision in small steps" width="100%">
</p>

<p align="center">
  <img alt="library" src="https://img.shields.io/badge/library-OpenCV-222222?style=flat-square">
  <img alt="tracking" src="https://img.shields.io/badge/tracking-MediaPipe-222222?style=flat-square">
  <img alt="language" src="https://img.shields.io/badge/language-Python-222222?style=flat-square">
  <img alt="level" src="https://img.shields.io/badge/level-beginner-222222?style=flat-square">
</p>

<p align="center">
  <b>Six short OpenCV exercises, then hand and head tracking from a webcam.</b><br>
  The notebook of how I started with computer vision.
</p>

---

## Why this exists

Computer vision looks complicated until you have opened an image, changed it and drawn on it yourself. These scripts go from that first step to real time hand tracking, one idea per file, with comments in Thai.

## How it works

![Six OpenCV basics, then MediaPipe hand and head tracking. Diagram by the author.](docs/images/path.png)

`train/bassic1.py` to `bassic6.py` cover showing an image, temporary windows, resizing, colour modes, drawing shapes and opening the camera. `play/HandTracking.py` and `play/HeadTracking.py` use MediaPipe on a live webcam.

## Features

- Each script is short enough to read in a minute.
- Live hand landmark tracking with MediaPipe.
- Sample images in `image/`.

## Quickstart

```bash
pip install opencv-python mediapipe
python train/bassic1.py
python play/HandTracking.py   # press the key shown in the script to quit
```

## Repository layout

```
train/   six OpenCV basics
play/    hand and head tracking
image/   sample images
```

## Limitations and next steps

- Paths assume you run from the repository root.
- A natural next step is gesture recognition on top of the hand landmarks.

## Credits

Built by Teerathap Yaisungnoen.

## License

No license file yet. All rights reserved until one is added.
