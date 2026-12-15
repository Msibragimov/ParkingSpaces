# ParkingSpaces — OpenCV Occupancy Detector

> 📦 **Archived early project (2023)** — preserved as part of my learning timeline.

A two-stage computer-vision prototype in **Python + OpenCV + cvzone** that counts free vs. occupied parking spots from overhead CCTV footage without neural networks.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.7-5C3EE8?logo=opencv&logoColor=white)
![cvzone](https://img.shields.io/badge/cvzone-1.5.6-2C3E50)

![ParkingSpaces CV threshold preview](docs/demo.gif)

## How It Works

1. **Interactive ROI Picker (`parking_space_picker.py`)**
   Opens `car_parking.jpg` so you can left-click to place `40×80` parking slot bounding boxes or right-click to remove them, persisting coordinates to a `parking_position` pickle file.
2. **Video Occupancy Classifier (`main.py`)**
   Loops `car_parking.mp4` and passes every frame through:
   `BGR → Grayscale → GaussianBlur (3×3) → Adaptive Threshold → MedianBlur (5) → Dilate`
   Each saved `40×80` crop is evaluated with `cv2.countNonZero(crop)`: slots with `< 400` edge pixels are drawn in **green (free)** and `>= 400` in **red (occupied)**, updating the live `Free: X/N` HUD counter.

## Getting Started

```bash
pip install -r requirements.txt

# 1. Mark parking slots on car_parking.jpg (left-click add, right-click delete)
python parking_space_picker.py

# 2. Run live occupancy detection on car_parking.mp4
python main.py
```

---

Part of [Muhammadsaid Ibragimov's portfolio](https://msibragimov.github.io)
