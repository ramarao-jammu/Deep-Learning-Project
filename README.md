#Fake Currency Detection Using FCD-HANet

## Overview

This project implements a Hybrid Deep Learning Framework for Counterfeit Currency Detection using Adaptive Attention-Based Feature Fusion (FCD-HANet).

The system automatically classifies Indian currency notes as Genuine or Counterfeit by combining features extracted from multiple pre-trained Convolutional Neural Networks (CNNs). An adaptive attention mechanism is used to emphasize the most important features before classification.

The project was developed and trained using TensorFlow and Keras in Google Colab.

---

## Dataset

Dataset: Indian Currency Images for Fake Currency Detection

Source:
https://www.kaggle.com/datasets/devanandjoly/indian-currency-images-for-fake-currency-detection

Dataset Classes:

* Genuine Currency Notes
* Counterfeit Currency Notes

Training Images: 2774

Validation Images: 592

---

## Deep Learning Models Used

* VGG16
* ResNet50
* EfficientNet-B0

Each network extracts different visual characteristics:

* VGG16 → Texture Features
* ResNet50 → Structural Features
* EfficientNet-B0 → Multi-scale Features

The extracted features are combined through an Adaptive Attention-Based Feature Fusion module.

---

## Data Augmentation

To improve model generalization, the following augmentation techniques are applied:

* Random Rotation
* Random Zoom
* Random Contrast
* Random Brightness

---

## Model Architecture

Input Image
↓
Image Preprocessing
↓
VGG16 + ResNet50 + EfficientNet-B0
↓
Global Average Pooling
↓
Feature Concatenation
↓
Adaptive Attention Layer
↓
Dense Layer (512)
↓
Dropout (0.4)
↓
Dense Layer (128)
↓
Sigmoid Output Layer
↓
Real / Fake Currency Classification

---

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Google Colab

---

## Training Configuration

Image Size: 192 × 192

Batch Size: 32

Optimizer: Adam

Loss Function: Binary Crossentropy

Callbacks:

* Early Stopping
* Reduce Learning Rate on Plateau

Transfer Learning:

* Partial Fine-Tuning of Pre-trained Models

---

## Performance

| Model           | Validation Accuracy |
| --------------- | ------------------- |
| VGG16           | 81.1%               |
| ResNet50        | 71.9%               |
| EfficientNet-B0 | 93.0%               |
| FCD-HANet       | 95.8%               |

Additional Metrics:

* Precision: 0.96
* Recall: 0.96
* F1-Score: 0.96
* ROC-AUC: 0.999

---

## How to Run

1. Open the notebook in Google Colab.
2. Install required libraries.
3. Download the Kaggle dataset.
4. Run all notebook cells.
5. Train the model.
6. Evaluate performance.
7. Test with new currency images.

---

## Applications

* Automated Currency Verification
* Banking Systems
* Financial Security
* Counterfeit Detection
* Digital Forensics

---

## Author

Jammu Ramarao

B.Tech – Electronics and Communication Engineering

Aditya Engineering College

---

## Research Paper

A Hybrid Deep Learning Framework for Counterfeit Currency Detection Using Adaptive Attention-Based Feature Fusion (FCD-HANet)

Presented at ICAGEC-2K26 International Conference.
