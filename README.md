# Finger Counter

> Computer vision experiments in Python with OpenCV and MediaPipe: count raised fingers from a webcam in real time, and count jumping jacks in a video.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.11-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-0097A7)

---

## Scripts

### `finger_counter.py`: raised fingers

Reads frames from a webcam, detects one hand with **MediaPipe Hands** and draws its 21 landmarks with their numbers.

A finger counts as raised when its tip is above the joint two landmarks below it (tips 8, 12, 16 and 20). The thumb counts when its tip (4) is to the left of joint 2. The total is drawn on the frame.

### `jumping_jack_counter.py`: jumping jacks

Reads `polichinelos.mp4`, detects the body with **MediaPipe Pose** and draws the skeleton.

On every frame it measures the distance between the hands and between the feet. One repetition is counted when the hands come together (≤ 150 px) while the feet are apart (≥ 150 px). The counter is armed again when the hands separate and the feet come back together, so a single jump is not counted twice. The running total is shown as `QTD` (quantity).

## Tech Stack

| Area | Technologies |
|---|---|
| Language | Python 3.12 |
| Vision | OpenCV, MediaPipe (Hands, Pose) |

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python finger_counter.py         # webcam; press Ctrl+C in the terminal to stop
python jumping_jack_counter.py   # sample video polichinelos.mp4
```

`finger_counter.py` opens camera index `2` (`cv2.VideoCapture(2)`). On most computers the built-in webcam is `0`: change the index if no image appears. `jumping_jack_counter.py` can use a webcam too, by switching to the commented `VideoCapture` line.

The 150 px thresholds in the jumping jack counter depend on the video resolution and the distance to the camera.

---

<details>
<summary>🇧🇷 Em português</summary>

Experimentos de visão computacional com OpenCV e MediaPipe: `finger_counter.py` conta dedos levantados pela webcam em tempo real, e `jumping_jack_counter.py` conta polichinelos em um vídeo, comparando a distância entre as mãos e entre os pés.

</details>
