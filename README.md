# Real-Time ASL Recognition System: YOLOv12x & RT-DETR

This project focuses on implementing and comparing two state-of-the-art Object Detection models, YOLOv12x and RT-DETR, for real-time American Sign Language (ASL) alphabet recognition.

Instead of only classifying static images, the system is designed to automatically detect hand positions and translate ASL signs directly from live webcam video streams.

---

## 🚀 Key Features

### Multi-Object Detection

Detects and localizes ASL hand signs using bounding boxes in real time.

### Real-Time Performance

* **YOLOv12x:** Achieved 25.82 FPS with high stability performance (85.99%).
* **RT-DETR:** Utilizes a real-time Transformer-based architecture to deliver stable accuracy under challenging lighting conditions.

### Generalization Capability

The models were fine-tuned to minimize performance degradation when transitioning from controlled laboratory environments to real-world scenarios.

---

## 📊 Implemented Models

This system focuses on two core architectures:

### YOLOv12x (Attention-Centric)

Leverages advanced attention mechanisms to better capture subtle finger movements and fine-grained hand features. It provides the best balance between inference speed and recognition accuracy.

### RT-DETR (Real-Time Detection Transformer)

Eliminates the need for Non-Maximum Suppression (NMS), enabling smoother and more efficient inference on real-time video streams.

---

## 📁 Training Dataset

The system was trained using the **ASL Alphabet Dataset** from Kaggle by **Akash Nagaraj**.

### Dataset Information

* **Training Images:** 87,000
* **Classes (29):**

  * A–Z
  * SPACE
  * DELETE
  * NOTHING

---

## 🛠️ Technologies Used

* Python
* PyTorch
* YOLOv12x
* RT-DETR
* OpenCV
* Computer Vision
* Deep Learning

---

## 👥 Authors

* Ngo Binh Xuyen
* Phan Ton Loc Nguyen
* Nguyen Quoc Viet
* Le Thanh Dao

### Supervisor

* Le Thi Vinh Thanh

---

## 🎥 Demo

![Recording-2025-11-16-154042 (1)](https://github.com/user-attachments/assets/9d13d8e9-d0a7-4ad8-b97a-18d086f27c32)

