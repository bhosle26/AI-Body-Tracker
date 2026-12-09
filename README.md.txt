### **# AI Body Tracker – Gym Curl Counter**



##### Project Overview



AI Body Tracker is a real-time computer vision project that detects human body poses and counts bicep curl repetitions using a webcam.



It uses MediaPipe Pose Landmarker to identify body landmarks and OpenCV to display the body skeleton, joint angles, and workout information.


### Features


- Real-time body pose detection

- Bicep curl repetition counter

- Elbow angle calculation

- Left and right arm tracking

- Live workout dashboard

- FPS display

- Reset repetition counter

###### Architecture

- Real-Time Video Processing Pipeline: Webcam-based video capture using OpenCV with continuous frame processing.

- Pose Estimation Engine: MediaPipe Pose detects body landmarks and tracks shoulder, elbow, and wrist coordinates.

- Joint Angle Computation: Calculates elbow angles using geometric calculations to identify bicep curl movements.

- Repetition Detection System: State-based logic identifies arm extension and contraction to count completed repetitions accurately.

- Live Feedback Interface: Displays pose landmarks, elbow angles, repetition counts, and exercise status in real time.

- Performance Optimization: Lightweight frame processing ensures smooth video streaming and responsive repetition tracking.


#####  Workflow

- Video Acquisition: Captures real-time video through the system webcam.

- Frame Processing: OpenCV reads and processes individual video frames.

- Pose Detection: MediaPipe identifies shoulder, elbow, and wrist landmarks.

- Angle Calculation: Computes the elbow joint angle using detected landmark coordinates.

- Movement Classification: Identifies arm contraction and extension based on angle thresholds.

- Repetition Counting: Updates the curl counter when a complete movement cycle is detected.

- Real-Time Visualization: Displays pose landmarks, elbow angle, and repetition count on the video feed.




######  Technologies Used



- Python

- OpenCV

- MediaPipe

- NumPy

- Jupyter Notebook



###### How It Works



1. Captures live video through a webcam.

2. Detects body landmarks using MediaPipe.

3. Identifies shoulder, elbow, and wrist positions.

4. Calculates the elbow joint angle.

5. Detects UP and DOWN exercise stages.

6. Counts repetitions automatically.



###### Installation



Install the required libraries:



```bash

pip install -r requirements.txt

```



###### ## Run the Project



Open `Fitness.ipynb` in Jupyter Notebook and run the cells.



Make sure your webcam is connected and accessible.



The MediaPipe pose model is downloaded automatically if it is not already available.



######  Keyboard Controls



- Q – Quit

- R – Reset counter

- L – Track left arm

- D – Track right arm



######  Project Type



Computer Vision | Artificial Intelligence | Pose Estimation | Fitness Tracking

###### 

######  Author



Ananya Bhosle
