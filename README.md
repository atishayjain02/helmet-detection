# YOLOv8 Object Detection on Custom Dataset

## 📌 Project Overview
This project focuses on training and evaluating a **YOLOv8-based object detection model** on a **custom annotated dataset**.  
The goal is to build an end-to-end object detection pipeline while gaining hands-on experience with **model training, evaluation, debugging, and hyperparameter tuning** using PyTorch and GPU acceleration.

The project emphasizes **practical experimentation**, performance analysis, and robustness across varied image conditions.

---

## 🧠 Key Objectives
- Train a YOLOv8 object detection model on a custom dataset
- Perform data preprocessing, augmentation, and bounding-box annotation
- Analyze model performance using standard object detection metrics
- Experiment with hyperparameters to improve accuracy and generalization

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Deep Learning Framework:** PyTorch  
- **Model:** YOLOv8 (Ultralytics)  
- **Libraries:** OpenCV, NumPy, Matplotlib  
- **Training Environment:** Google Colab (GPU)  

---

## 📂 Dataset
- Custom dataset with manually annotated bounding boxes in **YOLO format**
- Dataset split into:
  - Training set
  - Validation set
- Images include varied lighting conditions, scales, and viewpoints to improve model robustness

---

## 🔧 Data Preprocessing & Augmentation
- Image resizing and normalization
- Bounding-box validation
- Data augmentation techniques such as:
  - Horizontal flipping
  - Brightness and contrast adjustments
  - Random scaling and cropping

These steps help reduce overfitting and improve generalization.

---

## 🚀 Training Pipeline
- Used **pretrained YOLOv8 weights** (transfer learning)
- Implemented an end-to-end training loop including:
  - Forward pass
  - Loss computation
  - Backpropagation
  - Weight updates
- Training conducted on GPU for faster convergence

---

## 📉 Evaluation Metrics
Model performance was evaluated using:
- **mAP (mean Average Precision)**
- **Precision**
- **Recall**
- **Loss curves** (box loss, classification loss, objectness loss)

Loss curves were continuously monitored to detect instability, overfitting, or underfitting during training.

---

## 🧪 Experiments & Hyperparameter Tuning
Multiple experiments were conducted to improve performance:
- **Learning Rate:** Adjusted to stabilize training and reduce loss oscillations
- **Batch Size:** Tuned based on GPU memory and training stability
- **Conf**
