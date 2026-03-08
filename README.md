# AI-Object-Detection-CMPG313
YOLOv8 AI detection lab
# YOLOv8 Object Detection Lab - CMPG 313 Artificial Intelligence

## 📌 Overview
This repository contains my practical assessment for the Artificial Intelligence module (CMPG 313). The project demonstrates object detection and tracking using YOLOv8 on images, videos, and webcam feed.

## 🎯 Learning Objectives
- Gain hands-on experience with Python scripting for AI
- Understand data collection principles and their impact on model accuracy
- Analyse strengths and limitations of computer vision in AI
- Identify potential real-world applications of trained models

## 🛠️ Technologies Used
- **Python** - Core programming language
- **YOLOv8** - State-of-the-art object detection model
- **OpenCV** - Computer vision library for image/video processing
- **Ultralytics** - YOLOv8 implementation framework

## 📂 Repository Structure

## 🚀 Features Implemented

### 1. Image Object Detection
- Loads YOLOv8 pre-trained model
- Detects objects in static images
- Draws bounding boxes with class labels and confidence scores
- Saves annotated output image

### 2. Video Object Tracking
- Processes video frames sequentially
- Tracks objects across frames with unique IDs
- Maintains tracking consistency
- Saves output video with tracking visualization

### 3. Real-time Webcam Detection
- Captures live webcam feed
- Performs real-time object detection
- Shows myself in the video (as required)
- Records demonstration of functionality

## 💻 How to Run

### Prerequisites
 Install required libraries
pip install ultralytics opencv-python
-------------------------------------------------
1. For Image Detection:
# In Lab_1.py, set:
source = "test_image.jpg"
# Then run:
python Lab_1.py
--------------------------------------------------
2. For Video Tracking:
# In Lab_1.py, set:
source = "test_video.mp4"
# Then run:
python Lab_1.py
-------------------------------------------------
3. For Webcam Detection:
# In Lab_1.py, set:
source = 0
# Then run:
python Lab_1.py


