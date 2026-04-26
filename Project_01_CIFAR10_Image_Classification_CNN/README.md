# Project 01 — CIFAR-10 Image Classification using CNN

![DL](https://img.shields.io/badge/Type-Deep%20Learning%20%7C%20Computer%20Vision-orange)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Framework](https://img.shields.io/badge/Framework-TensorFlow%20%7C%20Keras-red)
![Dataset](https://img.shields.io/badge/Dataset-CIFAR--10%20%7C%2060K%20Images-blue)
![Best Accuracy](https://img.shields.io/badge/Best%20Accuracy-70.62%25%20%28Adam%29-green)

## Business Objective

Manual image classification is expensive, inconsistent, and impossible to scale. This project builds an **automated image classification system using a Convolutional Neural Network (CNN)** trained on the CIFAR-10 benchmark dataset — capable of recognizing 10 distinct object categories with 70.62% accuracy.

**Real-world applications of this system:**
- **E-commerce:** Auto-tag product images (vehicle, animal, vehicle type)
- **Content Moderation:** Flag and classify uploaded images at scale
- **Autonomous Vehicles:** Object recognition — cars, trucks, animals on road
- **Inventory Management:** Classify goods from warehouse camera feeds

---

## Dataset — CIFAR-10

| Property | Details |
|----------|---------|
| **Full Name** | Canadian Institute For Advanced Research — 10 Classes |
| **Total Images** | 60,000 colour images |
| **Image Size** | 32 × 32 pixels · RGB (3 channels) |
| **Training Set** | 50,000 images |
| **Test Set** | 10,000 images |
| **Classes** | 10 — balanced (6,000 images per class) |
| **Source** | `keras.datasets.cifar10` |

### 10 Classes

| Label | Class | Label | Class |
|-------|-------|-------|-------|
| 0 | ✈️ Airplane | 5 | 🐕 Dog |
| 1 | 🚗 Automobile | 6 | 🐸 Frog |
| 2 | 🐦 Bird | 7 | 🐴 Horse |
| 3 | 🐱 Cat | 8 | 🚢 Ship |
| 4 | 🦌 Deer | 9 | 🚛 Truck |

---

## CNN Architecture

```
Input Layer        →  (32, 32, 3)  RGB image

Conv2D (32 filters, 3×3, ReLU)    →  Extract low-level features (edges, textures)
MaxPooling2D (2×2)                 →  Downsample — reduce spatial dimensions
Dropout (0.25)                     →  Regularization — prevent overfitting

Conv2D (64 filters, 3×3, ReLU)    →  Extract high-level features (shapes, objects)
MaxPooling2D (2×2)                 →  Downsample
Dropout (0.25)                     →  Regularization

Flatten                            →  Convert 2D feature maps → 1D vector

Dense (512 units, ReLU)            →  Fully connected classification layer
Dropout (0.5)                      →  Heavy regularization before output

Output Layer (10 units, Softmax)   →  Probability distribution across 10 classes
```

**Total Parameters:** Calculated at model build time
**Loss Function:** Categorical Crossentropy
**Metric:** Accuracy

---

## Project Workflow

**Step 1 — Data Exploration & Visualization**
- Loaded CIFAR-10 using `keras.datasets.cifar10`
- Displayed sample images from each of the 10 classes
- Verified dataset shape: `(50000, 32, 32, 3)` train | `(10000, 32, 32, 3)` test
- Confirmed balanced class distribution (6,000 images per class)
- Plotted label distribution bar chart

**Step 2 — Data Preprocessing**
- **Normalization:** Scaled pixel values from `[0, 255]` → `[0, 1]` by dividing by 255.0
  - Faster convergence · Stable gradients · Better generalization
- **One-Hot Encoding:** Converted integer labels to categorical vectors using `to_categorical`
  - Required for Softmax output with Categorical Crossentropy loss

**Step 3 — Build CNN Model**
- Constructed sequential CNN using Keras `Sequential` API
- Architecture: 2 × (Conv2D → ReLU → MaxPooling → Dropout) → Flatten → Dense → Output
- Compiled with Adam optimizer (lr=0.001), Categorical Crossentropy loss

**Step 4 — Train Model (Adam Optimizer)**
- Trained for **15 epochs** with batch size 64
- Used 20% of training data as validation set
- Monitored training and validation accuracy/loss per epoch
- Plotted accuracy and loss curves to detect overfitting

**Step 5 — Evaluate Model**
- Evaluated on 10,000 test images
- Generated **Confusion Matrix** — heatmap of predicted vs actual classes
- Generated **Classification Report** — Precision, Recall, F1 per class
- Visualized correct and incorrect predictions with actual vs predicted labels

**Step 6 — Optimizer Experimentation (Adam vs SGD)**
- Re-built identical CNN architecture
- Re-trained using **SGD optimizer** (lr=0.01, momentum=0.9) for 15 epochs
- Compared training curves side-by-side: Adam vs SGD
- Quantified performance difference on test set

---

## Results

### Adam Optimizer — Training Summary

| Metric | Value |
|--------|-------|
| Training Epochs | 15 |
| Final Training Accuracy | ~75%+ |
| **Test Accuracy** | **70.62% ⭐** |
| Convergence | Fast — high accuracy from epoch 3–4 |

### SGD Optimizer — Training Summary

| Metric | Value |
|--------|-------|
| Training Epochs | 15 |
| Final Training Accuracy | ~55%+ |
| **Test Accuracy** | **52.92%** |
| Convergence | Slow — gradual improvement across all epochs |

### Full Comparison

| Optimizer | Test Accuracy | Convergence Speed | Notes |
|-----------|-------------|------------------|-------|
| **Adam** | **70.62% ⭐** | Fast | Best for CNN — adaptive learning rate |
| SGD | 52.92% | Slow | ~18% lower accuracy in same epochs |

**Adam outperforms SGD by ~17.7 percentage points** on CIFAR-10 with identical architecture and training duration.

---

## Key Insights

**Why Adam wins over SGD:**
- Adam uses **adaptive learning rates per parameter** — each weight updates at its own optimal rate
- Adam incorporates **momentum** (first moment) and **RMSprop** (second moment) — combining the best of both optimizers
- SGD uses a **fixed global learning rate** — fine-tuning requires careful manual scheduling
- For image classification tasks with complex loss landscapes, Adam navigates more efficiently

**Architecture Insights:**
- **Dropout layers** successfully reduced overfitting — gap between training and validation accuracy stayed small
- **MaxPooling** effectively reduced spatial dimensions while preserving dominant features
- **64 filters in Conv2D layer 2** captured more complex feature combinations than 32 filters in layer 1

**Dataset Insights:**
- **Cat, Bird, and Deer** classes showed the lowest per-class F1 scores — visually similar animals in 32×32 resolution are hard to distinguish
- **Automobile, Ship, and Airplane** showed highest per-class accuracy — man-made objects with distinct structural features
- 32×32 image resolution is a limiting factor — higher resolution would significantly boost accuracy

---

## Per-Class Performance (Adam — Illustrative)

| Class | Accuracy Range | Notes |
|-------|--------------|-------|
| Automobile ✅ | High | Distinct shape — easy to classify |
| Ship ✅ | High | Unique silhouette |
| Airplane ✅ | High | Clear structural features |
| Horse 🟡 | Medium | Confused with Deer sometimes |
| Dog 🟡 | Medium | Confused with Cat |
| Cat ❌ | Lower | Most confused class — similar to Dog/Deer |

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Core programming language |
| TensorFlow 2.x | Deep learning framework |
| Keras | High-level neural network API (via TensorFlow) |
| NumPy | Numerical operations and array manipulation |
| Matplotlib | Training curve plots, prediction visualization |
| Seaborn | Confusion matrix heatmap |
| Scikit-learn | Classification report, confusion matrix |
| Jupyter Notebook | Development and experimentation environment |
| Google Colab | GPU-accelerated training (optional) |

---

## Files

```
Project_01_CIFAR10_Image_Classification_CNN/
├── image_classification_using_CNNs.ipynb   ← Full notebook — EDA, CNN, Adam, SGD, evaluation
├── image_classification_using_cnns.py      ← Python script version
├── project_task.pdf                        ← Original project task specification
└── README.md                               ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/Deep-Learning-Computer-Vision-Portfolio.git

# Navigate to this project
cd Deep-Learning-Computer-Vision-Portfolio/Project_01_CIFAR10_Image_Classification_CNN

# Install dependencies
pip install tensorflow numpy matplotlib seaborn scikit-learn

# Open notebook
jupyter notebook Image_Classification_Using_CNNs.ipynb
```

**Google Colab (Recommended for GPU):**
1. Upload `Image_Classification_Using_CNNs.ipynb` to Google Colab
2. Runtime → Change runtime type → **GPU**
3. Run all cells — training will be significantly faster

---

## Next Steps & Improvements

| Improvement | Expected Impact |
|-------------|----------------|
| Data Augmentation (flip, rotate, crop) | +3–5% accuracy — reduce overfitting |
| Transfer Learning (VGG16 / ResNet50) | +15–20% accuracy — pre-trained features |
| Learning Rate Scheduler with Adam | +2–3% — better convergence at late epochs |
| Batch Normalization layers | +2–4% — faster, more stable training |
| Train for 50+ epochs | +5–8% — model hasn't fully converged at 15 |

---

[⬅ Back to Portfolio](../README.md)
