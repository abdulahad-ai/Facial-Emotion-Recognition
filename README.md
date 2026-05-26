# Facial Emotion Recognition (CNN)

## Overview

This project implements a Facial Emotion Recognition (FER) system using a Convolutional Neural Network (CNN) trained on the FER-2013 dataset. It detects human emotions from images and in real-time using a webcam.

---

## Features

- Real-time emotion detection via webcam
- Image-based emotion prediction
- Custom CNN model trained from scratch
- Face detection using OpenCV Haar Cascade
- Supports 7 emotion classes

---

## Emotions Detected

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad
- Surprise

---

## Dataset

- FER-2013
- ~35,000 grayscale images
- Image size: 48×48 pixels
- 7 emotion categories

---

## Tech Stack

- Python
- TensorFlow / Keras
- OpenCV
- NumPy

---

## Model Architecture

- Convolutional Layers (32 → 64 → 128 filters)
- ReLU Activation
- MaxPooling
- Flatten Layer
- Dense Layers
- Softmax Output

---

## Files and Their Purpose

### `main.py`
Used for:
- Loading the trained model
- Detecting faces using Haar Cascade
- Predicting emotions from images/webcam
- Displaying real-time results

### `fixed_model.keras`
Contains:
- Trained CNN architecture
- Learned weights
- Final trained model used for prediction

### `annotated_Happy.jpg` and `Sad_test.png`
Used for:
- Testing the model
- Demonstrating prediction results
- Sample input images

---

## Performance

- Validation Accuracy: ~60–70% (approx)
- Performance depends on lighting, face angle, and dataset balance


---

## Project Structure

## Project Structure

```text
├── README.md
├── Sad_test.png
├── annotated_Happy.jpg
├── fixed_model.keras
├── main.py
└── train_emotion_classifier.ipynb
```

## Limitations

- Haar Cascade is less accurate for extreme angles
- Dataset imbalance affects prediction quality
- Moderate accuracy compared to modern deep learning models

---

## Future Improvements

- Use transfer learning (ResNet, MobileNet)
- Replace Haar Cascade with MTCNN or MediaPipe
- Improve dataset balancing and augmentation
- Optimize real-time performance

---

## Author

Abdul Ahad
