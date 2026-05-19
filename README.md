# Facial Emotion Recognition (CNN)
## Overview

This project implements a Facial Emotion Recognition (FER) system using a Convolutional Neural Network (CNN) trained on the FER-2013 dataset. It can detect human emotions from images and in real-time using a webcam.

Features
Real-time emotion detection via webcam
Image-based emotion prediction
Custom CNN model (trained from scratch)
Face detection using OpenCV Haar Cascade
Supports 7 emotion classes
Emotions Detected
Angry
Disgust
Fear
Happy
Neutral
Sad
Surprise
Dataset
FER-2013
~35,000 grayscale images
Image size: 48×48 pixels
7 emotion categories
⚙️ Tech Stack
Python
TensorFlow / Keras
OpenCV
NumPy
Model Architecture
Convolutional Layers (32 → 64 → 128 filters)
ReLU Activation
MaxPooling
Flatten Layer
Dense Layers
Softmax Output
Performance
Validation Accuracy: ~60–70% (approx)
Performance depends on lighting, angle, and dataset balance
How to Run
1. Clone repository
git clone https://github.com/your-username/Facial-Emotion-Recognition-CNN.git
cd Facial-Emotion-Recognition-CNN
2. Install dependencies
pip install -r requirements.txt
3. Run on image
python main.py --images image.jpg
4. Run on folder
python main.py --folder test_images/
5. Run webcam
python main.py --webcam
📁 Project Structure
├── main.py
├── CCP.ipynb
├── fixed_model.keras
├── annotated_Happy.jpg
├── Sad_test.png
└── README.md
⚠️ Limitations
Haar Cascade is less accurate for extreme angles
Dataset imbalance (e.g., “disgust” class)
Moderate accuracy compared to modern models
🚀 Future Improvements
Use transfer learning (ResNet, MobileNet)
Replace Haar Cascade with MTCNN or MediaPipe
Improve dataset balance and augmentation
Optimize real-time performance
👨‍💻 Author

Abdul Ahad
