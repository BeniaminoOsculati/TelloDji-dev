# TelloDji-dev

## Project Name and Description

**TelloDji-dev**  
A Python-based toolkit for controlling and interacting with DJI Tello drones.  
This project provides a collection of scripts for basic drone movements, keyboard-based control, image capture, face tracking, and mapping functionalities using the [djitellopy](https://github.com/damiafuentes/DJITelloPy) library. It enables real-time drone control, video streaming, and computer vision tasks, making it ideal for prototyping drone automation and educational robotics.

---

## Technology Stack

- **Python** (3.x)
- **djitellopy** (DJI Tello Python SDK)
- **OpenCV** (`cv2`) for image processing and computer vision
- **pygame** for keyboard input handling
- **numpy** for numerical operations

> **Warning:**  
> Please ensure you are using the latest versions of all dependencies, especially `djitellopy` and `OpenCV`, for security and compatibility.  
> Some scripts may reference older APIs or methods.

---

## Project Architecture

The project is organized as a set of standalone Python scripts, each implementing a specific drone control or vision feature. The architecture is modular, with a shared keyboard input module and scripts for different control modes.

```
+---------------------+
|   KeyPressModule.py | <--- Keyboard input abstraction (pygame)
+---------------------+
           |
           v
+---------------------+      +---------------------+      +---------------------+
| BasicMovements.py   |      | KeyboardControl.py  |      | Mapping.py          |
| Simple drone moves  |      | Keyboard control    |      | Path mapping        |
+---------------------+      +---------------------+      +---------------------+
           |
           v
+---------------------+      +---------------------+      +---------------------+
| ImageCapture.py     |      | FaceTracking.py     |      | KeyBoardControlImageCaputre.py |
| Video streaming     |      | Face detection      |      | Keyboard + image cap|
+---------------------+      +---------------------+      +---------------------+
```

---

## Getting Started

### Prerequisites

- Python 3.x
- DJI Tello drone
- [djitellopy](https://github.com/damiafuentes/DJITelloPy)
- OpenCV (`cv2`)
- pygame
- numpy

### Installation

1. **Clone the repository:**
   ```bash
   git clone /Users/bosculsh/Documents/Private/dev/TelloDji-dev
   cd TelloDji-dev
   ```

2. **Install dependencies:**
   ```bash
   pip install djitellopy opencv-python pygame numpy keyboard
   ```

3. **Setup Resources:**
   - For face tracking, ensure `Resources/haarcascade_frontalface_default.xml` is available.
   - For image capture, create `Resources/Images/` directory.

### Running a Script

- **Basic Movements:**
  ```bash
  python BasicMovements.py
  ```
- **Keyboard Control:**
  ```bash
  python KeyboardControl.py
  ```
- **Face Tracking:**
  ```bash
  python FaceTracking.py
  ```
- **Mapping:**
  ```bash
  python Mapping.py
  ```

### Example: Basic Drone Movement

```python
from djitellopy import tello
from time import sleep

me = tello.Tello()
me.connect()
print(me.get_battery())

me.takeoff()
me.send_rc_control(0,50,0,0)
sleep(2)
me.send_rc_control(0,0,0,30)
sleep(2)
me.send_rc_control(0,0,0,0)
me.land()
```

---

## Project Structure

```
TelloDji-dev/
├── BasicMovements.py                # Script for basic drone movement commands
├── FaceTracking.py                  # Face detection and tracking with OpenCV
├── ImageCapture.py                  # Real-time video streaming and image display
├── KeyBoardControlImageCaputre.py   # Keyboard control with image capture
├── KeyboardControl.py               # Keyboard-based drone control
├── KeyPressModule.py                # Keyboard input abstraction using pygame
├── Mapping.py                       # Drone path mapping and visualization
├── main.py                          # Sample script (template)
└── Resources/
    ├── haarcascade_frontalface_default.xml  # Face detection model
    └── Images/                             # Saved images from drone
```

---

## Key Features

- **Basic Drone Movements:**  
  Move, takeoff, land, and rotate the drone using simple commands.

- **Keyboard Control:**  
  Real-time drone control using keyboard input (arrow keys, WASD, etc.).

- **Image Capture & Streaming:**  
  Stream video from the drone and display it using OpenCV; capture images on command.

- **Face Tracking:**  
  Detect and track faces in the drone's camera feed using Haar cascades and OpenCV.

- **Path Mapping:**  
  Visualize the drone's movement path on a 2D map, showing position updates.

- **Modular Keyboard Input:**  
  Abstracted keyboard input handling via pygame for cross-script reuse.

---

## Development Workflow

- **Modular Scripts:**  
  Each feature is implemented as a separate script for easy testing and prototyping.

- **Keyboard Input Abstraction:**  
  Shared `KeyPressModule.py` enables consistent keyboard handling.

- **No explicit branching strategy**  
  (Single directory, no version control workflow described.)

---

## Coding Standards

- **PEP8 Compliance:**  
  Most scripts follow standard Python conventions (indentation, naming).
- **Modularization:**  
  Keyboard input logic is abstracted for reuse.
- **Comments:**  
  Minimal comments; code is mostly self-explanatory.

---

## Testing

- **Manual Testing:**  
  Scripts are designed for manual execution and real-time observation.
- **No automated unit tests or coverage tools found.**
- **Testing Frameworks:**  
  None specified.
- **Code Coverage:**  
  Not measured; recommend aiming for 80% coverage if adding tests.

---

## Additional Resources

- [djitellopy Documentation](https://github.com/damiafuentes/DJITelloPy)
- [OpenCV Documentation](https://docs.opencv.org/)
- [pygame Documentation](https://www.pygame.org/docs/)

---

**For more details, see individual script files.**  
**Contributions and improvements are welcome!**