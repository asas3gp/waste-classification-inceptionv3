# ♻️ Waste Classification using InceptionV3

This project implements a deep learning image classification model using Transfer Learning with InceptionV3 to classify waste images into:

- Organic
- Recyclable

---

## 🧠 Model Architecture
- Pretrained InceptionV3 (ImageNet)
- Frozen base layers
- GlobalAveragePooling2D
- Dense(128, ReLU)
- Output Dense(1, Sigmoid)

---

## ⚙️ Tech Stack
- Python
- TensorFlow / Keras
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📊 Model Performance
- Test Accuracy: 87.39%
- Test Loss: 0.2750
- Evaluation performed on unseen test dataset


Example:
- Test Accuracy: 94.21%
- Loss: 0.1834

---

## 📈 Evaluation
- Accuracy & Loss Graph
- Confusion Matrix
- Classification Report

---

## 🔗 Google Colab Notebook
https://colab.research.google.com/drive/1tzEHZzqko5iVcxYCj3Bn7RDykuwCs82x?usp=sharing

---

## 🧠 What I Learned
- Transfer Learning with pretrained CNN
- Data augmentation
- EarlyStopping & ModelCheckpoint
- Learning rate scheduling
- Model evaluation using confusion matrix
