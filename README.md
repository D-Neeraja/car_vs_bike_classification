# 🚗🛵 Car vs Bike Classifier - Neural Network Model

This project is a **Convolutional Neural Network (CNN)** that classifies images as either a **car** or a **bike**. It was built using TensorFlow/Keras and trained on a labeled dataset of car and bike images.

---

## 📦 Model Download

Since GitHub has a 25MB upload limit, the trained model is hosted on **Hugging Face**:

👉 [**Download car_vs_bike_model.h5**](https://huggingface.co/D-Neeraja/car_vs_bike_classifier/resolve/main/car_vs_bike_model.h5)

---

## 🚀 How to Use

### 1. Clone the Repository
```bash
git clone https://github.com/D-Neeraja/car_vs_bike_classifier.git
cd car_vs_bike_classifier
```

### 2: Install Required Libraries
```bash
pip install tensorflow numpy pillow
```

### 3. Load and Predict with the Model
```bash
from tensorflow.keras.models import load_model
from tensorflow.keras.preprocessing import image
import numpy as np

# Load the model
model = load_model('car_vs_bike_model.h5')

# Load and preprocess the image
img = image.load_img('path_to_image.jpg', target_size=(128, 128))
img_array = image.img_to_array(img) / 255.0
img_array = np.expand_dims(img_array, axis=0)

# Predict
prediction = model.predict(img_array)
if prediction[0][0] > 0.5:
    print("Prediction: Car 🚗")
else:
    print("Prediction: Bike 🛵")
```

### 🧠 Model Architecture
Input: 128x128x3 image  
Conv2D + MaxPooling layers  
Flatten + Dense(128) layer  
Output: Sigmoid (binary classifier) 

### 🧪 Dataset Overview
Binary image dataset: Car vs Bike  
Images were resized and normalized  
Augmented for better generalization

### 📚 Requirements
tensorflow  
numpy

### 👩‍💻 Author
Neeraja Dakkata  
📧 dakkataneeraja0031@gmail.com  
🔗 Hugging Face: [D-Neeraja](https://huggingface.co/D-Neeraja)

### ⭐ Support
If you find this project useful, consider giving it a ⭐ on GitHub — it helps others find it too!

