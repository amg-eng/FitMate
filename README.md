<p align="center">
  <img src="media/banner.png" alt="FitMate Banner" width="800">
</p>

<h1 align="center">FitMate: Desktop Application</h1>

<p align="center">
  Empower your workout with real-time AI analysis and feedback.
</p>

---

## Overview

**FitMate** is a desktop application that provides instant feedback, repetition counting and form correction during strength exercises. It uses 3D pose estimation from **MediaPipe** on a standard webcam stream, so no wearables or special hardware are needed.

For each supported exercise, the application computes the relevant joint angles from detected body landmarks, tracks the movement phase (for example up and down), counts repetitions, and warns when posture is unsafe or incorrect. Feedback can also be spoken through text-to-speech.

## App Interface Mockup

<p align="center">
  <img src="media/mockup.png" alt="FitMate Desktop App Mockup" width="800">
</p>

## Key Features

- Real-time pose analysis from a webcam.
- Automatic repetition counting.
- Form feedback: positive confirmation for correct form and warnings for unsafe or incorrect posture.
- Automated side detection (left/right) for each exercise.
- Audio feedback through speech synthesis.
- Support for both frontal and side camera views, depending on the exercise.

### Supported Exercises

- Bicep Curl
- Lunge
- Squat
- Push-Ups
- Shoulder Press
- Deadlift

### Demo Previews

| Exercise        | Demo                                    |
|----------------|----------------------------------------|
| Bicep Curl      | ![](media/bicep.gif)                   |
| Squat           | ![](media/squat.gif)                   |
| Lunge           | ![](media/lunge.gif)                   |
| Push-Ups        | ![](media/pushup.gif)                  |
| Shoulder Press  | ![](media/shoulder_press.gif)          |
| Deadlift        | ![](media/deadlift.gif)                |

### How FitMate Works

1. Captures video input from the webcam.
2. Detects 33 body landmarks in real time using MediaPipe's 3D pose model.
3. Calculates joint angles relevant to the selected exercise.
4. Tracks movement through exercise phases (for example up and down).
5. Provides positive feedback, posture warnings and automatic rep counting.
6. Offers audio feedback via speech synthesis.

## Tech Stack

- Python 3
- OpenCV: video capture and processing
- MediaPipe Pose (3D landmark model): pose estimation
- PyQt5: graphical user interface
- NumPy: numerical computation
- pyttsx3: text-to-speech audio feedback

## Repository Structure

```
FitMate/
├── main.py              # Application entry point
├── one-shot.py          # Single-file version of the application
├── gui/
│   ├── mainwindow_ui.py       # Main window and exercise selection
│   └── exercises_widget_ui.py # Video thread, angle computation and per-exercise analysis
├── utils/
│   └── helpers.py       # Stylesheet loading and text-to-speech helper
├── media/               # Banner, mockup, demo GIFs and Qt stylesheet (style.qss)
├── requirements.txt     # Python dependencies
└── README.md
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Ziyad-HF/FitMate.git
   cd FitMate
   ```

2. Install dependencies (a virtual environment is recommended):
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the application from the repository root:

```bash
python main.py
```

Choose an exercise in the main window and stand in front of the webcam. Tips for best results:

- Ensure full body visibility in the camera frame.
- Use a well-lit space to improve detection accuracy.
- Keep an appropriate distance from the camera (about 1.5-2 meters).
- Choose a frontal or side view depending on the exercise.

The repository also contains `one-shot.py`, a single-file version of the same application.

## Data

FitMate does not use a dataset or any training data. Pose landmarks are estimated at runtime from the live webcam stream by the pre-trained MediaPipe Pose model, and no video is stored by the repository.

## Future Directions

- Mobile app development for portability
- Integration with cloud services for progress tracking
- Enhanced body alignment calibration
- Custom AI models (for example Vision Transformers, YOLO) for improved pose accuracy
- Health metrics analysis and long-term monitoring

## Team / Credits

<p align="center">
  Made with ❤️ by Team FitMate
</p>
<table>
  <tr align="center">
      <td align="center">
      <a href="https://github.com/Ziyad-HF" target="_black">
      <img src="https://avatars.githubusercontent.com/u/99608059?v=4" width="150px;" alt="Ziyad El Fayoumy"/>
      <br />
      <sub><b>Ziyad El Fayoumy</b></sub></a>
      </td>
      <td align="center">
      <a href="https://github.com/" target="_black">
      <img src="https://avatars.githubusercontent.com/u/96977876?v=4" width="150px;" alt="Ahmad Kamal"/>
      <br />
      <sub><b>ِAhmad Kamal</b></sub></a>
      </td>
      <td align="center">
      <a href="https://github.com/AbdulrahmanGhitani" target="_black">
      <img src="https://avatars.githubusercontent.com/u/114954706?v=4" width="150px;" alt="Abdulrahman Shawky"/>
      <br />
      <sub><b>Abdulrahman Shawky</b></sub></a>
      </td>
      <td align="center">
      <a href="https://github.com/omarnasser0" target="_black">
      <img src="https://avatars.githubusercontent.com/u/100535160?v=4" width="150px;" alt="omarnasser0"/>
      <br />
      <sub><b>Omar Abdulnasser</b></sub></a>
      </td>
      <td align="center">
      <a href="https://github.com/amg-eng" target="_black">
      <img src="https://avatars.githubusercontent.com/u/101107538?v=4" width="150px;" alt="omarnasser0"/>
      <br />
      <sub><b>Amgad Atef</b></sub></a>
      </td>
    </tr>
 </table>

## Contact

Ziyad ElFayoumy: [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy) | [GitHub](https://github.com/Ziyad-HF)
