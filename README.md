# 🧠 Improving Small Object Detection in Real-Time using YOLOv5 and Feature Fusion Techniques

This project focuses on enhancing the accuracy of small object detection — particularly for **person detection** — using **YOLOv5** with **Feature Fusion Techniques** (like PANet/BiFPN). The implementation is designed to be lightweight, accurate, and deployable in real-time using **PyTorch** in **Google Colab**.

---

## 🚀 Objective

Detecting small objects such as distant or occluded persons in real-time video/image feeds is a challenging task. This project improves upon standard YOLOv5 by applying feature fusion enhancements to better preserve fine-grained information during inference.

---

## 🛠️ Technologies Used

- **Framework**: PyTorch
- **Model**: YOLOv5s (customizable)
- **Fusion Techniques**: PANet (default), extendable to BiFPN
- **Dataset**: COCO128 (for demo)
- **Metrics**: Precision, Recall, F1-score, mAP, Loss curves
- **Platform**: Google Colab