# Basketball Video Analytics | YOLO & Pose Estimation

**Engineering portfolio | Video analytics, pose estimation and custom detection workflows.**

## Project at a glance

```mermaid
flowchart LR
    A["Video frames"] --> B["Ball detection and pose estimation"] --> C["Temporal rules and review overlay"]
```

*High-level workflow derived from the project documentation, not a runtime trace.*

## Scope and validation

Experimental rule detection; not certified officiating. Validate against labeled video before relying on alerts. Existing implementation and setup notes are retained below. No new performance measurements are claimed.

---

A computer vision research prototype exploring travel and double-dribble detection using basketball detection and player pose estimation.

## Project scope

This is experimental decision support, not a validated officiating system. Accuracy across different camera positions, lighting and gameplay conditions requires evaluation.

The implementation notes below describe the original project. Setup and live performance have not been independently retested during this documentation update.

---


## 🎯 Purpose
Basketball is one of the most dynamic sports, but also one of the most criticized for referee decisions that can change the outcome of championships.  
While other sports like **Tennis** (ball tracking) and **Track & Field** (finish line detection) have embraced computer vision, basketball has lagged behind.

The **AI Basketball Referee** project aims to bring fairness and data-driven analysis to basketball by:
- Detecting **travels** and **double dribbles** in real time.  
- Supporting referees with instant decision feedback.  
- Collecting valuable gameplay data for **machine learning models** and **sports analytics**.

---

## ⚙️ How It Works
The system combines **YOLO object detection** and **pose estimation** to track both the basketball and players’ body movements.

1. **Basketball Detection**  
   - A custom-trained YOLO model (trained on **3,000 annotated images**) detects basketballs in real time.  
   - Handles diverse poses, lighting, and backgrounds.  
   - Outputs bounding boxes for detected basketballs.

2. **Pose Estimation**  
   - Uses YOLO pose estimation to track keypoints (ankles, knees, hips, elbows, wrists).  
   - Enables analysis of player movement and interaction with the ball.

3. **Travel Detection**  
   - Analyzes player movement across frames.  
   - Detects when a player takes steps without dribbling or exceeds allowed movement.  

4. **Double Dribble Detection**  
   - Monitors ball-hand interactions.  
   - Detects if a player dribbles, stops, then dribbles again without passing or opponent interference.  

5. **Real-Time Feedback**  
   - Highlights violations directly on the video feed.  
   - Generates logs/alerts for post-game review or coaching analysis.  

---

## 🛠️ Setup

1. **Clone the repository**  
   ```bash
   git clone https://github.com/Kavintha-Wijesinghe/Real-time-Basketball-Violation-Detection.git
   cd Real-time-Basketball-Violation-Detection
   ```

2. **Create a conda environment**  
   ```bash
   conda create -n exercise-tracking python=3.11
   conda activate exercise-tracking
   ```

3. **Install dependencies**  
   ```bash
   pip install ultralytics
   ```

4. **Run the referee scripts**  
   ```bash
   python double_dribble.py
   python travel_detection.py
   ```

5. **Choose your input source**  
   - Webcam:
     ```python
     cv2.VideoCapture(0)
     ```
   - Video file:
     ```python
     cv2.VideoCapture("video.mp4")
     ```

---


## 🔮 Customizability & Expansion
- Adjustable thresholds for detection sensitivity.  
- Expandable to detect **additional violations** (e.g., fouls, out-of-bounds).  
- Potential for integration into **coaching tools** or **live referee assistance**.  

---

## 🚀 Summary
The **AI Basketball Referee v2.0** leverages **YOLO + pose estimation** to detect:
- ✅ Travels  
- ✅ Double Dribbles  

It provides **real-time visual feedback** and is fully extensible for future rule detection, making basketball fairer, smarter, and more data-driven.
