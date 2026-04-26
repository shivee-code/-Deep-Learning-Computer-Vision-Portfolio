# Deep Learning & Computer Vision Portfolio

![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow%20%7C%20Keras-orange)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Status](https://img.shields.io/badge/Status-Active-green)
![Projects](https://img.shields.io/badge/Projects-1%20%28Growing%29-purple)

A curated collection of **end-to-end Deep Learning and Computer Vision projects** — covering Convolutional Neural Networks (CNNs), image classification, optimizer experimentation, and model evaluation using TensorFlow and Keras.

---

## About This Portfolio

This portfolio demonstrates practical Deep Learning skills — from building and training CNN architectures to evaluating model performance and comparing optimization strategies on real benchmark datasets. Each project follows an end-to-end workflow: data exploration → model architecture → training → evaluation → experimentation → business insight.

**Target Roles:** Deep Learning Engineer · AI/ML Engineer · Computer Vision Engineer · Data Scientist (AI/DL Track)

---

## Projects Overview

| # | Project | Domain | Architecture | Dataset | Best Result |
|---|---------|--------|-------------|---------|-------------|
| 01 | [CIFAR-10 Image Classification using CNN](#project-01--cifar-10-image-classification-using-cnn) | Computer Vision | CNN — Conv2D · MaxPooling · Dropout · Dense | CIFAR-10 (60,000 images · 10 classes) | Adam: **70.62%** accuracy |

---

## Project Details

### Project 01 — CIFAR-10 Image Classification using CNN

**Business Problem:** Build an automated image recognition system capable of classifying real-world objects across 10 categories — enabling use cases like product image tagging, autonomous vehicle object detection, and visual content moderation.

**Approach:** Designed and trained a multi-layer CNN using TensorFlow/Keras on the CIFAR-10 benchmark dataset. Experimented with two optimizers (Adam vs SGD) to quantitatively compare convergence speed and final accuracy.

**CNN Architecture:**
```
Input (32×32 RGB) → Conv2D + ReLU → MaxPooling → Dropout
                  → Conv2D + ReLU → MaxPooling → Dropout
                  → Flatten → Dense → Output (10 classes, Softmax)
```

**Optimizer Comparison Results:**

| Optimizer | Test Accuracy | Notes |
|-----------|-------------|-------|
| **Adam** | **70.62% ⭐** | Faster convergence, best final accuracy |
| SGD | 52.92% | Slower convergence, ~18% lower accuracy |

**Key Skills:** CNN · TensorFlow · Keras · Image Classification · Optimizer Comparison · Dropout Regularization · Confusion Matrix · Transfer Learning (upcoming)

📁 [View Project](./Project_01_CIFAR10_Image_Classification_CNN/)

---

## Deep Learning Pipeline — How Each Project Works

```
Raw Image Data
      ↓
Data Exploration        (sample visualization, class distribution, shape)
      ↓
Preprocessing           (normalization [0,1], one-hot encoding labels)
      ↓
CNN Architecture        (Conv2D → ReLU → MaxPooling → Dropout → Dense)
      ↓
Model Training          (optimizer, loss function, epochs, batch size)
      ↓
Evaluation              (accuracy, loss curves, confusion matrix)
      ↓
Experimentation         (optimizer comparison, hyperparameter tuning)
      ↓
Business Insights       (what the results mean in real-world context)
```

---

## Tech Stack

| Category | Tools & Libraries |
|----------|------------------|
| Language | Python 3.8+ |
| Deep Learning Framework | TensorFlow 2.x · Keras |
| Data Manipulation | NumPy · Pandas |
| Visualization | Matplotlib · Seaborn |
| Model Evaluation | Scikit-learn (Confusion Matrix · Classification Report) |
| Environment | Jupyter Notebook · Google Colab |
| Version Control | Git · GitHub |

---

## Repository Structure

```
Deep-Learning-Computer-Vision-Portfolio/
│
├── Project_01_CIFAR10_Image_Classification_CNN/
│   ├── image_classification_using_CNNs.ipynb
│   ├── image_classification_using_CNNs.py
│   ├── project_task.pdf
│   └── README.md
│
└── README.md   ← You are here
```

---

## Key Skills Demonstrated

- **CNN Architecture Design:** Conv2D · MaxPooling · Dropout · Dense layers
- **Image Preprocessing:** Normalization · One-hot encoding · Data loading
- **Model Training:** Epoch management · Batch size tuning · Callback usage
- **Optimizer Comparison:** Adam vs SGD — quantitative performance analysis
- **Model Evaluation:** Test accuracy · Loss curves · Confusion Matrix · Classification Report
- **Regularization:** Dropout to prevent overfitting
- **Visualization:** Training/validation accuracy & loss plots · Prediction samples

---

## Roadmap — Upcoming Projects

| # | Planned Project | Technique | Status |
|---|----------------|-----------|--------|
| 02 | Transfer Learning — VGG16/ResNet on Custom Dataset | Pre-trained CNN fine-tuning | Planned |
| 03 | Object Detection using YOLO | Real-time object detection | Planned |
| 04 | Facial Expression Recognition | CNN + Data Augmentation | Planned |

---

## Connect With Me

**Name:** Shivam Kumar
**LinkedIn:** [linkedin.com/in/shivam-kumar-2a0371246](https://www.linkedin.com/in/shivam-kumar-2a0371246/)
**GitHub:** [github.com/shivee-code](https://github.com/shivee-code)

---

> *"Deep Learning is giving computers the ability to learn from images the way humans do — and then scale it to millions."*
