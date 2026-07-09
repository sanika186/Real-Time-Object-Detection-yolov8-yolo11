# 🚀 Real-Time Object Detection using YOLOv8, YOLO11 & OpenCV

## 📌 Project Overview

This project demonstrates real-time object detection using **YOLOv8**, **YOLO11**, **OpenCV**, and **Python**. The application detects multiple objects in images and videos using pre-trained YOLO models trained on the COCO dataset.

The project showcases how modern Computer Vision models can accurately identify and localize objects by drawing bounding boxes, displaying class labels, and showing confidence scores.

---

## ✨ Features

- ✅ Real-time Object Detection
- ✅ Image Object Detection
- ✅ Video Object Detection
- ✅ YOLOv8 Nano Model
- ✅ YOLO11 Nano Model
- ✅ Bounding Box Visualization
- ✅ Object Class Labels
- ✅ Confidence Score Display
- ✅ COCO Dataset (80 Object Classes)
- ✅ OpenCV Integration

---

## 🛠️ Tech Stack

- Python
- OpenCV
- Ultralytics YOLOv8
- Ultralytics YOLO11
- NumPy

---

## 📂 Project Structure

```
Real-Time-Object-Detection/
│
├── images/
│   └── 1.jpg
│
├── video/
│   ├── video_sample1.mp4
│   └── video_sample2.mp4
│
├── utils/
│   └── coco.txt
│
├── yolov8n.pt
├── yolo11n.pt
│
├── 1.yolo_check.py
├── 2.yolov8_basics.py
├── 3.yolov8_n_opencv.py
│
├── requirements.txt
└── README.md
```

---

## 📦 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Real-Time-Object-Detection.git

cd Real-Time-Object-Detection
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

**Windows**

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install ultralytics
pip install opencv-python
```

---

## ▶️ Run the Project

### Check YOLO Installation

```bash
python 1.yolo_check.py
```

### Image Detection

```bash
python 2.yolov8_basics.py
```

### Video Detection

```bash
python 3.yolov8_n_opencv.py
```

---

## 🤖 Models Used

### YOLOv8 Nano
- Lightweight
- Fast inference
- Real-time detection

### YOLO11 Nano
- Latest Ultralytics model
- Improved accuracy
- Better real-time performance

---

## 🎯 Object Detection Output

The model detects objects and displays:

- Bounding Boxes
- Object Labels
- Confidence Scores

Example detected objects:

- Person
- Car
- Bus
- Bicycle
- Traffic Light
- Backpack
- Truck
- Motorcycle

and many more...

---

## 📊 Dataset

This project uses the **COCO (Common Objects in Context)** pre-trained dataset.

- 80 Object Classes
- Pre-trained YOLO Models

---

## 📚 Key Learnings

- Computer Vision Fundamentals
- Deep Learning based Object Detection
- YOLOv8 & YOLO11
- OpenCV Image Processing
- Video Processing
- Real-Time Object Detection
- Working with Pre-trained Models
- Bounding Boxes & Confidence Scores

---

## 🚀 Future Enhancements

- Live Webcam Detection
- Custom Dataset Training
- Object Counting
- Vehicle Counting
- FPS Counter
- Streamlit Web Application
- FastAPI Integration
- Model Performance Comparison Dashboard

---

## 👩‍💻 Author

**Sanika Kulkarni**

---

## ⭐ If you found this project useful, don't forget to Star this repository.