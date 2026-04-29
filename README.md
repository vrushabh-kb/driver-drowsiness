# Driver Drowsiness Detection using dlib

## Overview
This project detects driver drowsiness in real time using facial landmarks, Eye Aspect Ratio (EAR), and threshold-based classification.

## Features
- Real-time eye tracking
- Drowsiness detection
- Audio alert system
- Webcam monitoring using OpenCV

## Tech Stack
- Python
- OpenCV
- dlib
- scipy
- pygame

## Model Used
- dlib 68-point facial landmark model
- Eye Aspect Ratio (EAR)
- Threshold classifier

## Project Structure
driver_drowsiness/
├── Drowsiness_Detection.py  
├── music.wav  
└── models/
    └── shape_predictor_68_face_landmarks.dat

## How It Works
1. Webcam captures face
2. dlib detects eye landmarks
3. EAR is calculated
4. If eyes remain closed for threshold frames:
5. Alarm is triggered

## Run
```bash
python Drowsiness_Detection.py
```

## Future Improvements
- Yawning detection
- Head pose monitoring
- CNN/YOLO based comparisons