# Handwritten Digit Recognition

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RaghavBansal007/Handwritten-Digit-Recognition/blob/main/Handwrittendigitrecog.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)

I built a Convolutional Neural Network (CNN) using TensorFlow and Keras to recognize handwritten digits (0–9) from the MNIST dataset. To make it easy to test without uploading image files, I also added a simple HTML5 drawing canvas at the end of the notebook where you can sketch a digit and see the model's prediction and confidence for each number.

---

## What It Does
- Trains a two-block CNN on 60,000 MNIST training images and validates on 10,000 test images, reaching around **99.18% validation accuracy** in 10 epochs.
- Uses Batch Normalization and Dropout to keep the model from overfitting.
- Plots sample digits from the dataset, training vs. validation accuracy and loss curves, and test predictions.
- Includes an interactive drawing pad in Google Colab so you can draw any digit and check how confident the model is for each class (0–9).

---

## Model Overview
- **Block 1:** `Conv2D (32, 3x3, ReLU)` -> `BatchNormalization` -> `MaxPooling2D (2x2)` -> `Dropout (0.25)`
- **Block 2:** `Conv2D (64, 3x3, ReLU)` -> `BatchNormalization` -> `MaxPooling2D (2x2)` -> `Dropout (0.25)`
- **Classifier:** `Flatten` -> `Dense (128, ReLU)` -> `Dropout (0.5)` -> `Dense (10, Softmax)`

---

## Running It Yourself

### Google Colab (Easiest)
Click the **Open In Colab** badge at the top and run all cells (`Runtime -> Run all`).

### Local Setup
```bash
git clone https://github.com/RaghavBansal007/Handwritten-Digit-Recognition.git
cd Handwritten-Digit-Recognition
pip install tensorflow numpy matplotlib pillow jupyter
jupyter notebook Handwrittendigitrecog.ipynb
```
*(Note: Training, plots, and evaluation work in regular Jupyter, while the interactive drawing canvas at the bottom uses Google Colab callbacks.)*
