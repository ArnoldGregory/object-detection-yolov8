# Real-Time Object Detection with YOLOv8

Real-time object detection using YOLOv8 and webcam feed.

## Features
- Live webcam object detection
- 80 COCO classes (person, car, bicycle, etc.)
- Bounding boxes with confidence scores
- FPS counter

## Requirements
```bash
pip install ultralytics opencv-python cvzone
```

## Usage
```bash
python src/yolo_webcam.py
```


## Model
Uses YOLOv8-Large (`yolov8l.pt`) - downloads automatically on first run (~84MB).

## Demo
Detects 80 object classes including:
- Vehicles: car, bus, truck, motorcycle
- People & animals
- Household items
- Electronics

## Project Structure
```
Object-Detection/
├── src/
│   └── yolo_webcam.py
├── Yolo-Weights/
│   └── yolov8l.pt
└── README.md
```

## Author
Built following YOLOv8 tutorials for computer vision portfolio.