# Crazy Taxi YOLO Object Detection Project

## Overview

This project trains and deploys a custom YOLOv8 object detection model inspired by the Crazy Taxi game environment.

The model detects three classes:

- Human
- Bus
- Semi

The final system runs on a Raspberry Pi using ROS 2 and a USB camera. Camera frames are published through ROS 2, received by a YOLO inference node, and saved with bounding-box annotations.

---

## Dataset Creation

A custom dataset was created using Crazy Taxi gameplay footage.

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

Class mapping:

```text
0 = human
1 = bus
2 = semi
```

---

## YOLO Training

Training was performed using Ultralytics YOLOv8n.

Training experiments:

- 10 epochs
- 25 epochs
- 100-epoch maximum with early stopping

Early stopping terminated training at epoch 48.

The best-performing model was obtained at epoch 33.

### Best Validation Results

| Metric | Value |
|----------|----------|
| Precision | 0.887 |
| Recall | 0.646 |
| mAP50 | 0.808 |
| mAP50-95 | 0.526 |

### Class-Specific Results

| Class | Precision | Recall | mAP50 | mAP50-95 |
|----------|----------|----------|----------|----------|
| Human | 0.899 | 0.744 | 0.868 | 0.544 |
| Bus | 0.763 | 0.767 | 0.899 | 0.576 |
| Semi | 1.000 | 0.427 | 0.657 | 0.457 |

The trained checkpoint used by the deployment system is:

```text
training_runs/epoch100/weights/best.pt
```

Although the final training run was configured for a maximum of 100 epochs, early stopping determined that the best model occurred at epoch 33.

---

## Raspberry Pi Deployment

The Raspberry Pi deployment and ROS 2 integration are maintained through a companion deployment repository created by the project partner.

The deployment environment consists of:

- Raspberry Pi 4
- Ubuntu 22.04
- ROS 2 Humble
- USB camera
- Ultralytics YOLO

The deployment implementation includes two ROS 2 nodes.

### Camera Publisher

`camera_publisher.py`

Responsibilities:

- Captures images from a USB camera.
- Saves captured JPEG frames locally.
- Publishes compressed image messages on:

```text
/camera/image_raw/compressed
```

### YOLO Subscriber

`yolo_subscriber.py`

Responsibilities:

- Subscribes to the camera topic.
- Loads the trained `best.pt` checkpoint produced by this repository.
- Runs YOLO inference on incoming images.
- Saves annotated images with bounding boxes and confidence scores.

System architecture:

```text
USB Camera
    ↓
camera_publisher.py
    ↓
ROS 2 Topic
    ↓
yolo_subscriber.py
    ↓
Annotated Images
```

The deployment workflow uses the trained `best.pt` checkpoint generated from this repository's YOLO training experiments. The subscriber node loads the checkpoint and performs detection for the three project classes:

```text
0 = human
1 = bus
2 = semi
```

The final demonstration uses the Raspberry Pi camera system to capture images and perform live inference against the project model. Detection results are saved locally and used for the final project demonstration video and presentation.

---

## Running the Project

### Start the Camera Publisher

```bash
python3 camera_publisher.py
```

### Start YOLO Inference

```bash
python3 yolo_subscriber.py --ros-args -p weights:=./best.pt
```

### Verify ROS 2 Communication

```bash
ros2 node list

ros2 topic info /camera/image_raw/compressed --verbose
```

---

## Repository Structure

```text
dataset/
├── data.yaml

training_runs/
├── epoch10/
├── epoch25/
└── epoch100/

raspberry_pi/
├── camera_publisher.py
└── yolo_subscriber.py
```

---

## Project Contributions

### Ali Hassan

- Dataset creation and preparation
- Video segmentation and frame extraction
- Manual image annotation
- Train and validation dataset generation
- YOLOv8 training experiments
- Model evaluation and convergence analysis
- Selection of the final trained checkpoint
- Repository maintenance and documentation

### Ismael Castillo

- ROS 2 implementation
- Raspberry Pi deployment
- USB camera integration
- Camera publisher node
- YOLO inference subscriber node
- Deployment workflow documentation
- Demonstration environment setup

---

## Final Demonstration

The final system is evaluated by running the Raspberry Pi deployment and pointing the attached camera toward test images provided for the project demonstration.

The camera captures images, publishes them through ROS 2, performs YOLO inference using the trained checkpoint, and saves annotated detection results. The resulting detection output is used for the final demonstration video and presentation.
