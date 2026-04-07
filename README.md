# 🌿 Plant Disease Classification

<p align="center">
  <img src="assets/logo.png" width="150"/>
</p>

An AI-powered deep learning system that detects plant leaf diseases using Convolutional Neural Networks (CNNs). This project focuses on identifying potato leaf diseases with high accuracy and providing a scalable solution for smart agriculture.

---

## 📌 Overview

In modern agriculture, early disease detection is crucial to prevent crop loss and improve productivity. This project uses deep learning and computer vision to classify plant leaf images into:

* 🟢 Healthy
* 🟠 Early Blight
* 🔴 Late Blight

The system automates disease diagnosis, reducing manual effort and enabling faster decision-making for farmers.

---

## 🚀 Features

* 📸 Image-based disease detection
* 🤖 CNN-based deep learning model
* 📊 Real-time prediction with confidence score
* 🔄 Data augmentation for improved accuracy
* 📈 Training & validation visualization
* 🌐 Scalable for web/mobile deployment

---

## 🧠 Model Architecture

The model is built using TensorFlow’s Sequential API:

* Conv2D Layers (32 → 64 → 128 filters)
* ReLU Activation
* MaxPooling Layers
* Dropout Layer (reduces overfitting)
* Flatten Layer
* Dense Layers with Softmax (3-class output)

---

## 📊 Dataset

* Source: [PlantVillage Dataset (Kaggle)](https://www.kaggle.com/datasets/arjuntejaswi/plant-village?utm_source=chatgpt.com)
* Size: ~20,000+ images (~340MB) ([Kaggle][1])
* Categories:

  * Healthy
  * Early Blight
  * Late Blight

The PlantVillage dataset is widely used in research for plant disease detection and contains labeled images of crop leaves under controlled conditions. ([Kaggle][2])

---

## ⚙️ Data Preprocessing

* Resized images to **256×256**
* Normalized pixel values to [0,1]

### Augmentation:

* Random flipping
* Rotation (±20%)
* Zoom & contrast adjustments

---

## 🏋️ Model Training

* Optimizer: Adam
* Loss: Sparse Categorical Crossentropy
* Epochs: 10
* Metric: Accuracy

Training and validation curves are plotted using Matplotlib.

---

## 📈 Results

* ✅ Validation Accuracy: ~95%
* 📊 Balanced classification performance
* ⚠️ Slight confusion between Early & Late Blight
* 🔥 Strong generalization on unseen data

---

## 💻 Tech Stack

* Python
* TensorFlow / Keras
* Matplotlib
* OS Module

---

## 📁 Project Structure

```id="projstruct"
plant-disease-classification/
│
├── dataset/
├── model/
├── training/
├── app/
├── assets/
├── requirements.txt
├── README.md
```

---

## 🛠️ Installation

```bash id="install123"
git clone https://github.com/deepticodez/plant-disease-classification.git
cd plant-disease-classification
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash id="run123"
python app.py
```
---

## 🌍 Real-World Impact

* 🌱 Early disease detection
* 💰 Reduced pesticide costs
* 📈 Improved crop yield
* 📱 Accessible for rural farmers
* 🌍 Promotes sustainable agriculture

---

## 🔮 Future Improvements

* 📱 Mobile app integration
* 🌐 Multi-language support
* 📷 Real-time camera detection
* 📊 Disease severity prediction
* 🌾 Multi-crop disease detection

---

## 🙌 Acknowledgement

* Dataset: [PlantVillage Dataset](https://www.kaggle.com/datasets/arjuntejaswi/plant-village?utm_source=chatgpt.com)

---

## 👩‍💻 Author

**GitHub:** https://github.com/deepticodez

---

## ⭐ Conclusion

This project demonstrates how AI can transform agriculture by enabling fast, accurate, and automated disease detection—helping farmers reduce losses and improve productivity.


