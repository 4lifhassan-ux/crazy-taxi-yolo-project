# Crazy Taxi YOLO Object Detection Project

## Overview

This project trains and deploys a custom YOLOv8n object detection model inspired by the Crazy Taxi game environment.

The model detects three classes:

- Human
- Bus
- Semi

The completed system runs on a Raspberry Pi 4 using ROS 2 and a USB camera. Camera frames are published through ROS 2, received by a YOLO inference node, and saved with bounding-box annotations.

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

Deployment was successfully completed on a Raspberry Pi 4 running Ubuntu 22.04 and ROS 2 Humble.

The deployment environment consists of:

- Raspberry Pi 4
- Ubuntu 22.04
- ROS 2 Humble
- USB Camera
- Ultralytics YOLO

The deployment implementation uses two ROS 2 nodes.

### Camera Publisher

`camera_publisher.py`

Responsibilities:

- Captures images from a USB camera
- Saves captured JPEG frames locally
- Publishes compressed image messages on

```text
/camera/image_raw/compressed
```

### YOLO Subscriber

`yolo_subscriber.py`

Responsibilities:

- Subscribes to the camera topic
- Loads the trained `best.pt` checkpoint
- Runs YOLO inference on incoming images
- Saves annotated images with bounding boxes and confidence scores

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

---

## Demonstration Results

The deployed system was successfully demonstrated using a Raspberry Pi, ROS 2, a USB camera, and the trained YOLOv8n model.

The camera was pointed at test images provided for the final project demonstration. The system successfully:

- Captured images using the USB camera
- Published images through ROS 2
- Performed YOLO inference using the trained checkpoint
- Generated annotated outputs
- Correctly detected all three target classes


Representative deployment outputs are available in:

```text
demo_results/
```

---

## Observations and Challenges

During deployment testing, some images initially produced weaker detections than expected.

Investigation revealed that the demonstration images were laminated and reflected overhead lighting. These reflections introduced glare that affected camera capture quality and reduced detection confidence for certain bus and semi images.

After adjusting camera placement and viewing angle to reduce reflections:

- Detection performance improved significantly
- Bus detections became more reliable
- Semi detections became more reliable
- All three target classes were successfully detected

An additional observation was that a small number of SUVs containing rear-mounted spare tires were occasionally classified as buses due to similar visual features.

These observations highlight the importance of image quality, viewing angle, and lighting conditions during real-world inference.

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

## Companion Deployment Repository

The Raspberry Pi deployment environment, ROS 2 implementation, camera integration, deployment documentation, and demonstration artifacts are maintained in the companion repository:

```text
https://github.com/kolkohhh/AI-Topics
```

This repository contains:

- ROS 2 deployment scripts
- Raspberry Pi setup documentation
- Camera integration workflow
- Deployment verification procedures
- Companion project documentation

Together, both repositories form the complete Crazy Taxi YOLO deployment project.

---

## Repository Structure

```text
dataset/
├── data.yaml

training_runs/
├── epoch10/
├── epoch100/
└── epoch25/

raspberry_pi/
├── camera_publisher.py
└── yolo_subscriber.py

demo_results/
├── frame1_detection.jpg
├── frame2_detection.jpg
├── frame3_detection.jpg
├── frame4_detection.jpg
├── frame5_detection.jpg
└── frame6_detection.jpg
```

---

## Project Contributions

### Ali Hassan

- Dataset creation and preparation
- Video segmentation and frame extraction
- Manual image annotation
- Training and validation dataset generation
- YOLOv8n training experiments
- Model evaluation and convergence analysis
- Selection of the final trained checkpoint


### Ismael Castillo

- ROS 2 implementation
- Raspberry Pi deployment
- USB camera integration
- Camera publisher node
- YOLO inference subscriber node
- Deployment workflow documentation
- Demonstration environment setup
- Creator of companion repository

---

## Project Requirements Completion

The project successfully met all grading criteria outlined in the assignment.

### Grading Criteria

Successfully trained a YOLO model (6 pts)

- Created a custom dataset from Crazy Taxi gameplay footage
- Trained multiple YOLOv8n models
- Performed model evaluation and convergence analysis
- Selected the best-performing checkpoint

Implemented the YOLO model on a Raspberry Pi and performed inference on test images (6 pts)

- Deployed the trained model to the Raspberry Pi
- Loaded the trained checkpoint during deployment
- Successfully performed inference on demonstration images
- Generated annotated outputs

Implemented ROS 2 nodes for image communication and message passing on Raspberry Pi (6 pts)

- Implemented camera publisher node
- Implemented YOLO subscriber node
- Verified ROS 2 topic communication
- Successfully transmitted images between nodes

Maintained a GitHub repository with commit history and project documentation (6 pts)

- Created and maintained a project repository
- Documented training, deployment, evaluation, and results
- Preserved training artifacts and model checkpoints

Completed a working demonstration and final presentation (6 pts)

- Recorded a working demonstration video
- Successfully detected all required classes
- Generated deployment outputs and annotated images
- Prepared and delivered a final project presentation

---

## AI Use Statement

Microsoft Copilot was used as a project support tool throughout the development process. Its use included assistance with project organization, workflow planning, troubleshooting, documentation structure, GitHub repository setup, and interpretation of training results.

All dataset preparation, image annotation, YOLO training, model selection, deployment testing, Raspberry Pi implementation, ROS 2 integration, demonstration activities, and project deliverables were completed and verified by the project team.

---

## Project Outcome

The project successfully achieved its objective of training and deploying a custom YOLO object detection model on a Raspberry Pi robotic platform.

The completed system:

- Trains a custom YOLO model using Crazy Taxi gameplay data
- Deploys the model on a Raspberry Pi using ROS 2
- Captures images through a USB camera
- Performs real-time object detection
- Generates annotated outputs
- Successfully detects humans, buses, and semis during demonstration testing

The final system was demonstrated successfully and produced annotated detections for all required project classes.
