# ✍️ Handwritten Digit Recognition (CNN + Interactive Canvas)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RaghavBansal007/Handwritten-Digit-Recognition/blob/main/Handwrittendigitrecog.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)

A Convolutional Neural Network (CNN) trained on the **MNIST** dataset to recognize handwritten digits (`0–9`), complete with an **interactive HTML5 drawing canvas** inside Google Colab that predicts your drawn digit in real time with per-class confidence bars.

---

## ✨ Features
- **High-Accuracy CNN:** Achieves **~99.18% validation accuracy** in 10 epochs using TensorFlow/Keras.
- **Regularization:** Uses `BatchNormalization` and `Dropout` layers to prevent overfitting.
- **Interactive Drawing Canvas:** Draw any digit (`0–9`) directly in Google Colab using mouse or touch and view live predictions + confidence scores for all 10 classes.
- **Visualizations:** Displays sample MNIST images, training/validation accuracy & loss curves, and test predictions.

---

## 🧠 Model Architecture
1. **Conv Block 1:** `Conv2D (32 filters, 3×3, ReLU)` → `BatchNormalization` → `MaxPooling2D (2×2)` → `Dropout (0.25)`
2. **Conv Block 2:** `Conv2D (64 filters, 3×3, ReLU)` → `BatchNormalization` → `MaxPooling2D (2×2)` → `Dropout (0.25)`
3. **Classifier Head:** `Flatten` → `Dense (128, ReLU)` → `Dropout (0.5)` → `Dense (10, Softmax)`

---

## 🚀 How to Run
### Option 1: Google Colab *(Recommended — 1 Click)*
Click the **Open In Colab** badge at the top of this README, then run all cells (`Runtime → Run all`).

### Option 2: Run Locally
```bash
git clone https://github.com/RaghavBansal007/Handwritten-Digit-Recognition.git
cd Handwritten-Digit-Recognition
pip install tensorflow numpy matplotlib pillow jupyter
jupyter notebook Handwrittendigitrecog.ipynb
```
*(Note: The interactive Colab callback canvas at the end requires Google Colab; all training, evaluation, and plotting cells run in standard Jupyter).*
