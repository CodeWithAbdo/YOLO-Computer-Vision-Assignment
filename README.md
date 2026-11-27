
# YOLO Computer Vision Assignment

A practical Computer Vision project implementing four different object detection and video analysis tasks using **YOLO (You Only Look Once)**, Python, and OpenCV.

## Project Overview

This repository contains four practical tasks demonstrating the use of YOLO models in real-world computer vision applications, including object detection, object tracking, counting, and custom object detection.

## Project Structure

```text
YOLO-Computer-Vision-Assignment/
│
├── Subtask-1-Fire-Smoke/
│   ├── abdulrahman-adel-fire-smoke-detection.ipynb
│   ├── best.pt
│   ├── last.pt
│   ├── istockphoto.mp4
│   └── istockphoto_orignal.mp4
│
├── Subtask-2-Object-Counting/
│   ├── abdulrahman-adel-object-counting.ipynb
│   ├── Los Angeles_ Traffic_ California.mp4
│   ├── output_counting.mp4
│   └── frame.jpg
│
├── Subtask-3-VisionEye/
│   ├── abdulrahman_adel_visioneye_mapping.ipynb
│   ├── Los Angeles_ Traffic_ California.mp4
│   └── visioneye_output_v3.mp4
│
└── Subtask-4-Neural-Ocean/
    ├── abdulrahman-adel-neural-ocean-detection1.ipynb
    ├── best.pt
    ├── last.pt
    ├── data.yaml
    ├── results.csv
    ├── results.png
    ├── confusion_matrix.png
    └── Prediction Images
```

## Subtasks

### 1. Fire and Smoke Detection

- Applied YOLO object detection for identifying fire and smoke.
- Trained and evaluated a detection model.
- Tested the trained model on video input.
- Saved the trained model weights (`best.pt` and `last.pt`).
- Generated an output video containing detection results.

### 2. Object Counting

- Applied YOLO object detection to traffic videos.
- Used object tracking and line-crossing logic.
- Counted vehicles entering and leaving the defined region.
- Displayed counting results by object class.
- Generated a processed output video.

### 3. VisionEye Mapping

- Implemented YOLO VisionEye functionality.
- Selected the car class for detection.
- Used a fixed vision point to visualize connections between the point and detected objects.
- Generated a processed video showing the VisionEye mapping results.

### 4. Neural Ocean – Custom Object Detection

- Used a custom Neural Ocean dataset containing 15 object classes.
- Trained a YOLOv8n object detection model.
- Used AdamW optimizer with a learning rate of 0.001.
- Trained the model for 60 epochs with early stopping.
- Evaluated model performance using Precision, Recall, mAP50, and mAP50-95.
- Tested the trained model on multiple images.
- Saved model weights, training results, and prediction images.

**Final Validation Results:**

| Metric | Score |
|---|---:|
| Precision | 0.812 |
| Recall | 0.671 |
| mAP50 | 0.742 |
| mAP50-95 | 0.460 |

## Technologies and Libraries

- Python
- Ultralytics YOLOv8
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Kaggle Notebooks
- Roboflow

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/CodeWithAbdo/YOLO-Computer-Vision-Assignment.git
```

2. Open the required Jupyter Notebook.

3. Install the required libraries:

```bash
pip install ultralytics opencv-python numpy pandas matplotlib
```

4. Make sure the required input videos, images, datasets, and model weights are available.

5. Run the notebook cells sequentially.

**Note:** The Neural Ocean dataset is not included in this repository. It must be downloaded separately through Roboflow. The notebook uses Kaggle Secrets for the Roboflow API key.

## Author

**Abdulrahman Adel**

Computer Science Student

---

*This repository was created as part of a practical YOLO Computer Vision assignment.*