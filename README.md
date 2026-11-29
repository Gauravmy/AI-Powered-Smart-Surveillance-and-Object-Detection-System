# 🛡️ AI-Powered Smart Surveillance and Object Detection System

An AI-powered Smart Surveillance and Object Detection System built using Computer Vision and Machine Learning techniques. This project integrates image processing, object detection, face detection, motion detection, object tracking, and OCR to demonstrate an intelligent video surveillance pipeline.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![YOLO](https://img.shields.io/badge/YOLO-Ultralytics-purple)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 📌 Project Overview

The **AI-Powered Smart Surveillance and Object Detection System** is a Computer Vision project designed to demonstrate intelligent analysis of images and video streams.

It combines multiple computer vision algorithms and AI techniques to process visual data, detect objects and faces, identify motion, track moving objects, and extract text from images and video frames.

The project is developed as part of the **CSE 423 – Computer Vision** course for B.Tech CSE (AI & ML), Sanskriti University.

## 🚀 Key Features

- **Image Processing:** Image resizing, grayscale conversion, histogram equalization, CLAHE, Gaussian blur, median blur, sharpening, and gamma correction.
- **Image Segmentation:** Sobel, Canny, Laplacian edge detection, Otsu thresholding, adaptive thresholding, contours, and K-Means segmentation.
- **Feature Extraction:** HOG, SIFT, ORB, and HOG + SVM classification.
- **Face Detection:** Viola-Jones algorithm using Haar Cascade classifiers.
- **Object Detection:** YOLO-based object detection using Ultralytics.
- **Motion Detection:** Background subtraction using MOG2.
- **Optical Flow:** Dense Farneback and Sparse Lucas-Kanade optical flow.
- **Object Tracking:** YOLO + ByteTrack with persistent object IDs and tracking trails.
- **OCR Integration:** Text extraction using Tesseract OCR.
- **Visualization Dashboard:** Integrated surveillance pipeline with Matplotlib visualizations.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core Programming Language |
| OpenCV | Image and Video Processing |
| NumPy | Numerical Operations |
| Pandas | Data Handling |
| Matplotlib | Visualization |
| Scikit-learn | Machine Learning and SVM |
| Scikit-image | HOG Feature Extraction |
| Ultralytics YOLO | Object Detection and Tracking |
| Tesseract OCR | Text Recognition |
| PyTesseract | Python OCR Integration |
| Jupyter Notebook | Development Environment |
| Google Colab | Cloud Execution |

## 📂 Project Structure

```text
Smart_Surveillance_CV_Project/
│
├── Smart_Surveillance_CV_Project.ipynb
│
└── README.md
```

The notebook automatically creates the following directories during execution:

```text
assets/       # Input images and videos
outputs/      # Generated results and visualizations
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/eshu077/Smart_Surveillance_CV_Project.git
```

### 2. Navigate to the Project Folder

```bash
cd Smart_Surveillance_CV_Project
```

### 3. Install Required Dependencies

Run the following command in a Jupyter Notebook or Google Colab cell:

```python
!apt-get -qq install -y tesseract-ocr
!pip install ultralytics pytesseract scikit-image
```

### 4. Run the Notebook

Open the following file:

```text
Smart_Surveillance_CV_Project.ipynb
```

Run all cells sequentially.

**Recommended Environment:** Google Colab with T4 GPU (GPU is optional).

## 🔄 System Workflow

The integrated surveillance pipeline follows this workflow:

```text
        Input Image / Video
                |
                v
          Image Processing
                |
                v
          Image Segmentation
                |
                v
          Feature Extraction
                |
                v
          Motion Detection
                |
                v
       YOLO Object Detection
                |
                v
        ByteTrack Tracking
                |
                v
          Face Detection
                |
                v
             OCR
                |
                v
       Dashboard & Visualization
                |
                v
          Output Results
```

## 📚 Project Modules

| Module | Description |
|---|---|
| Module 1 | Image Processing |
| Module 2 | Image Segmentation |
| Module 3 | Feature Extraction |
| Module 4 | Face Detection |
| Module 5 | YOLO Object Detection |
| Module 6 | Motion Detection |
| Module 7 | Real-time Object Tracking |
| Module 8 | OCR Integration |
| Module 9 | Dashboard and Visualization |

## 🎯 Applications

- Smart CCTV Surveillance
- Automated Object Detection
- Motion Monitoring
- Pedestrian Detection
- Video Analytics
- Traffic Monitoring
- Text Recognition from Video Frames

## 🔮 Future Improvements

- Real-time CCTV camera integration.
- License plate detection using a custom-trained YOLO model.
- Advanced face recognition integration.
- Multi-camera object tracking.
- Cloud-based surveillance dashboard.
- Automated alerts for suspicious activities.
- Improved detection accuracy in low-light environments.

## ⚠️ Limitations

- Haar Cascade may perform poorly with side-facing faces.
- OCR accuracy depends on image quality and preprocessing.
- License plate recognition requires a dedicated plate detection model.
- Tracking performance depends on detection quality and video conditions.

## 👨‍💻 Contributors

**Course:** CSE 423 – Computer Vision  
**Program:** B.Tech CSE (AI & ML)  
**University:** Sanskriti University

**Group Members:**
- Add your name and enrollment number here.
- Add other team members here.

## 📜 License

This project is developed for educational and academic purposes.

---

⭐ If you find this project interesting, consider giving it a star on GitHub!
