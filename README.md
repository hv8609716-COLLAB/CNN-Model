# CNN-Model


# 🧠 Simple CNN Pattern Recognition using TensorFlow

This project demonstrates a basic **Convolutional Neural Network (CNN)** built with **TensorFlow/Keras** to classify small **4×4 binary patterns**.

It is a beginner-friendly deep learning project to understand:

* CNN (Convolutional Neural Network)
* Image-like data processing
* Binary classification
* Training and prediction using TensorFlow

---

## 📌 Project Overview

The model is trained on a tiny custom dataset containing two different 4×4 patterns.

Class labels:

* `0` → Circular / hollow style pattern
* `1` → Filled border pattern

After training, the model predicts the class of the same dataset.

---

## 🛠 Technologies Used

* Python
* NumPy
* TensorFlow
* Keras

---

## 📂 Project Structure

```bash
project-folder/
│
├── model.py
├── README.md
└── requirements.txt
```

---

## 📦 Installation

Install required libraries:

```bash
pip install tensorflow numpy
```

---

## ▶️ Run the Project

Execute:

```bash
python model.py
```

---

## 🧠 Model Architecture

```text
Input (4×4×1)
↓

Conv2D (4 filters, 2×2)
↓

MaxPooling2D
↓

Flatten
↓

Dense (8 neurons)
↓

Dense (1 neuron, Sigmoid)
```

---

## 🚀 Training

* Optimizer: Adam
* Loss Function: Binary Crossentropy
* Epochs: 500

---

## 📈 Prediction

After training:

```python
pred = model.predict(x).round()
print(pred)
```

Expected output:

```text
[[0.]
 [1.]
 [0.]
 [1.]
 [0.]
 [1.]]
```

(Results may slightly vary because of random initialization.)

---

## 🎯 Learning Goals

This project helps understand:

✔ CNN basics
✔ Feature extraction
✔ Image classification workflow
✔ TensorFlow model pipeline

---

## 📜 License

This project is open-source and available for learning and educational purposes.
