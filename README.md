# Crazy Taxi YOLO Object Detection Project

## Project Overview

The goal of this project is to train and deploy a YOLO object detection model capable of recognizing objects relevant to the Crazy Taxi game environment. The final deployment target is a mobile robot controlled by a Raspberry Pi running YOLO inference on live camera footage.

Target classes:

- Human
- Bus
- Semi

---

## Dataset Creation

A custom dataset was created using gameplay footage from Crazy Taxi.

Dataset preparation steps:

1. Downloaded the source gameplay video.
2. Limited the dataset to the first 40 minutes of gameplay.
3. Extracted frames at 1 Hz using FFmpeg.
4. Removed irrelevant frames and sections.
5. Manually annotated all remaining frames using YOLO-format bounding boxes.
6. Split the dataset into training and validation sets.

Dataset statistics:

- Total images: 1610
- Training images: 1288
- Validation images: 322

Classes:

\`\`\`text
0 = human
1 = bus
2 = semi
\`\`\`

---

## YOLO Training

Training was performed using Ultralytics YOLOv8n.

Several training runs were performed to evaluate convergence:

- 10 epochs
- 25 epochs
- 100 epoch maximum with early stopping

Early stopping terminated training at epoch 48.

The best-performing model was obtained at epoch 33.

---

## Best Validation Results

| Metric | Value |
|----------|----------|
| Precision | 0.887 |
| Recall | 0.646 |
| mAP50 | 0.808 |
| mAP50-95 | 0.526 |

Class-specific performance:

| Class | Precision | Recall | mAP50 | mAP50-95 |
|----------|----------|----------|----------|----------|
| Human | 0.899 | 0.744 | 0.868 | 0.544 |
| Bus | 0.763 | 0.767 | 0.899 | 0.576 |
| Semi | 1.000 | 0.427 | 0.657 | 0.457 |

---

## Repository Structure

\`\`\`text
dataset/
├── data.yaml

training_runs/
├── epoch10/
├── epoch25/
└── epoch100/
\`\`\`

---

## Future Work

Remaining project tasks include:

- Raspberry Pi deployment
- Camera integration
- ROS2 image communication
- YOLO inference node implementation
- Robot testing and demonstration

---

## Author

Ali Hassan
