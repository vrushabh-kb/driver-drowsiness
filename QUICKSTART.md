# Quick Start

## Clone repo
```bash
git clone <your_repo_url>
cd driver_drowsiness
```

## Create virtual environment
```bash
py -3.10 -m venv venv
venv\Scripts\activate
```

## Install dependencies
```bash
pip install opencv-python imutils scipy dlib pygame
```

## Ensure files exist
- Drowsiness_Detection.py
- music.wav
- models/shape_predictor_68_face_landmarks.dat

## Run project
```bash
python Drowsiness_Detection.py
```