
# Driver Drowsiness Detection System

A real-time Computer Vision system designed to monitor driver alertness and prevent accidents by detecting signs of drowsiness, such as eye closure, yawning, or prolonged head-down posture.

##  Overview
The system processes video feeds (webcam or video files) to detect the driver using **YOLO11** and performs facial analysis using **MediaPipe Face Landmarker**. It tracks temporal states to trigger alerts only when sustained signs of drowsiness are detected, minimizing false positives.

##  Key Technologies
- **Object Detection:** YOLO11 (Ultralytics) for driver localization.
- **Facial Analysis:** MediaPipe Face Landmarker (478 3D landmarks).
- **Computer Vision Metrics:**
    - **EAR (Eye Aspect Ratio):** Detects eye closure.
    - **MAR (Mouth Aspect Ratio):** Detects yawning.
    - **Head Pose Estimation:** Uses `solvePnP` to track pitch/yaw/roll for head-down detection.
- **State Logic:** Finite-State Machine (FSM) with temporal counters to distinguish between blinks and fatigue.
- **Alert System:** Cross-platform audio alerts with cooldown protection.

##  Pipeline Workflow
1. **Detection:** YOLO11 isolates the driver's bounding box.
2. **Landmarking:** MediaPipe extracts 3D face landmarks from the ROI.
3. **Feature Calculation:** EAR, MAR, and Head Pose are computed per frame.
4. **State Tracking:** FSM logic categorizes state as Normal, Drowsy, Yawning, Head Down, or Sleeping.
5. **Alerting:** Audible alarms are triggered based on configured severity thresholds.

##  Requirements
- Python 3.11 or 3.12 (MediaPipe limitation)
- `ultralytics`, `mediapipe`, `opencv-python`, `numpy`

##  How to Run
1. Clone the repository.
2. Create a virtual environment: `python -m venv .venv`
3. Install dependencies: `pip install -r requirements.txt`
4. Place your input video in the `/data` folder.
5. Execute the notebook or script.
