# Gesture-Controlled-Digital-Classroom
# Stria

**A touchless, gesture-controlled virtual classroom that runs on a standard webcam.**

Stria lets a teacher control the computer, write on a whiteboard, and share the lecture with students using only hand gestures. No mouse, keyboard, stylus, smart board or depth camera is needed.

> Project for ENGG 102, Department of Computer Science and Engineering, Kathmandu University.
> **Status:** In development (Week 1: setup).

---

## Why Stria?

Teachers are often tied to their laptops during lectures, because every slide change, volume adjustment or written note needs a physical device. Existing gesture projects usually do only one job (air drawing or slide control), and digital whiteboards still need a mouse, stylus or touchscreen. Stria combines both in one low-cost system. It also helps with hygiene (touch-free), accessibility, and freedom of movement.

## Features

**Navigation and system control**
- Virtual cursor using the index finger
- Pinch-to-click and drag (thumb + index)
- Slide navigation with a horizontal swipe
- Volume control using thumb-index distance

**Air whiteboard**
- Draw in the air with one finger
- Hover/move mode without drawing (two fingers)
- Air eraser (three fingers)
- Clear the whole canvas with a fist
- Smart shape snapping (circle, rectangle, triangle, line)

**Classroom tools**
- Touchless hand-raise alert (open palm hold)
- Live student view through a room code or QR link
- One-click PDF lecture handout export

## Gesture guide

| Gesture | Action |
|---|---|
| Index finger up | Move cursor / draw |
| Index + middle fingers up | Hover (move without drawing) |
| Three fingers up | Eraser |
| Fist | Clear canvas |
| Thumb + index pinch | Click / drag |
| Thumb-index spacing (volume mode) | Adjust volume |
| Horizontal swipe | Previous / next slide |
| Open palm held still | Hand-raise alert |

*Mode switching between cursor mode and whiteboard mode: [to be decided].*

## How it works

```
Webcam -> OpenCV -> MediaPipe (21 hand landmarks) -> NumPy (mapping + smoothing + gesture logic) -> PyAutoGUI / Pycaw / Whiteboard / Student view
```

1. **OpenCV** captures each frame, mirrors it, and converts BGR to RGB.
2. **MediaPipe Hands** finds 21 landmarks on the hand.
3. **NumPy** maps camera coordinates to screen coordinates and smooths the cursor with an exponential moving average to reduce jitter.
4. **Gesture rules** (finger states and landmark distances) decide the action.
5. **PyAutoGUI** and **Pycaw** run the OS actions. The whiteboard layer is streamed to students and can be exported as a PDF.

## Tech stack

Python, OpenCV, MediaPipe, NumPy, PyAutoGUI, Pycaw, Flask

## Requirements

- Windows 10 or 11 (Pycaw volume control is Windows-only)
- Python [3.x]
- Webcam, 720p at 30 fps or better
- Good lighting and a plain background for best accuracy

## Installation

```bash
git clone [your-repo-url]
cd stria
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash
python src/main.py
```

Press `q` to quit. *(Update this section as the application develops.)*

## Project structure

```
stria/
├── docs/            # proposal, diagrams, report drafts
├── src/             # application source code
├── tests/           # tests
├── experiments/     # small test scripts
├── requirements.txt
└── README.md
```

## Limitations

- Accuracy depends on good ambient lighting and a clear background.
- Tracks one presenter's hand. If two hands appear, the larger one is used.
- Volume control works on Windows only.

## Roadmap

- [ ] Environment setup and webcam test
- [ ] Hand tracking and finger-state detection
- [ ] Cursor control, smoothing, pinch-to-click
- [ ] Slide swipe and volume control
- [ ] Air whiteboard (draw, hover, erase, clear)
- [ ] Smart shape snapping
- [ ] Hand-raise alert
- [ ] Live student view (room code / QR)
- [ ] PDF handout export
- [ ] Integration and testing
- [ ] Final report and presentation

## Team

| Name | Role |
|---|---|
| Pritisha Thapa | [role] |
| Kismat Thapa | [role] |
| Rabin Timalsina | [role] |
| Pranjal Upadhyay | [role] |
| Milan Yonjan | [role] |

## Documentation

Project proposal: [`docs/Project-Proposal.pdf`](docs/Project-Proposal.pdf)

## Acknowledgements

- [MediaPipe Hands](https://arxiv.org/abs/2006.10214) by Google
- OpenCV, NumPy, PyAutoGUI, Pycaw, Flask

