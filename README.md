# VisionLabs: OpenCV Real-Time Toolkit

A collection of Python scripts demonstrating **real-time computer vision** tasks using OpenCV.  
This repository covers face detection, object tracking, color detection, and various camera-based interactive features — perfect for learning and experimenting with computer vision concepts.

---

## Features
- **Face Detection** using Haar cascades in live camera feeds.  
- **Object Tracking** based on color thresholds and contour detection.  
- **Color Detection** from webcam input using HSV masking.  
- **Video Capture & Display** with custom frame processing.  
- **Real-Time Visualization** with OpenCV drawing tools.  

---

## Tools & Libraries Used
- **Python 3.x** – Core programming language for all scripts.  
- **OpenCV** – Computer vision library for image/video processing.  
- **NumPy** – Array and matrix operations for efficient pixel-level processing.  

---

## How It Works
1. **Live Video Input**  
   - Captures frames from webcam using `cv2.VideoCapture()`.  
   
2. **Frame Processing**  
   - Applies grayscale conversion, HSV masking, or edge detection based on the script.  

3. **Detection & Tracking**  
   - Face detection via Haar cascades (`cv2.CascadeClassifier`).  
   - Object and color tracking using contour detection.  

4. **Visualization**  
   - Annotates frames with bounding boxes, labels, and live feedback.  

---

