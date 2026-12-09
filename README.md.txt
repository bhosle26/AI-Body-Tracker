# AI Body Tracker – Gym Curl Counter

## Project Overview

AI Body Tracker is a real-time computer vision project that detects human body poses and counts bicep curl repetitions using a webcam.

It uses MediaPipe Pose Landmarker to identify body landmarks and OpenCV to display the body skeleton, joint angles, and workout information.

## Features

- Real-time body pose detection
- Bicep curl repetition counter
- Elbow angle calculation
- Left and right arm tracking
- Live workout dashboard
- FPS display
- Reset repetition counter

## Technologies Used

- Python
- OpenCV
- MediaPipe
- NumPy
- Jupyter Notebook

## How It Works

1. Captures live video through a webcam.
2. Detects body landmarks using MediaPipe.
3. Identifies shoulder, elbow, and wrist positions.
4. Calculates the elbow joint angle.
5. Detects UP and DOWN exercise stages.
6. Counts repetitions automatically.

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Run the Project

Open `Fitness.ipynb` in Jupyter Notebook and run the cells.

Make sure your webcam is connected and accessible.

The MediaPipe pose model is downloaded automatically if it is not already available.

## Keyboard Controls

- Q – Quit
- R – Reset counter
- L – Track left arm
- D – Track right arm

## Project Type

Computer Vision | Artificial Intelligence | Pose Estimation | Fitness Tracking

## Author

Ananya Bhosle
