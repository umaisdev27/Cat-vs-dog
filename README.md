# Cat vs Dog Image Classifier

A Convolutional Neural Network (CNN) project that classifies images of cats and dogs using deep learning techniques.

## 📊 Project Overview

This project implements a binary image classifier using TensorFlow/Keras to distinguish between cats and dogs with high accuracy.

## 🖼️ Sample Visualization

Visual representation of cat and dog images from the dataset:

<img width="1182" height="504" alt="Cat and Dog sample images" src="https://github.com/user-attachments/assets/6fee5e03-e001-4fbb-92ad-749e3247dabc" />

## 🏗️ Model Architecture

The CNN model consists of:
- 4 Convolutional layers (32, 64, 128, 128 filters)
- 4 Max Pooling layers for dimensionality reduction
- Flatten layer
- Dense layer with 512 neurons
- Dropout layer (regularization)
- Output layer with sigmoid activation

### Model Summary

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ conv2d_4 (Conv2D)               │ (None, 222, 222, 32)   │           896 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d_4 (MaxPooling2D)  │ (None, 111, 111, 32)   │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ conv2d_5 (Conv2D)               │ (None, 109, 109, 64)   │        18,496 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d_5 (MaxPooling2D)  │ (None, 54, 54, 64)     │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ conv2d_6 (Conv2D)               │ (None, 52, 52, 128)    │        73,856 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d_6 (MaxPooling2D)  │ (None, 26, 26, 128)    │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ conv2d_7 (Conv2D)               │ (None, 24, 24, 128)    │       147,584 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling2d_7 (MaxPooling2D)  │ (None, 12, 12, 128)    │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ flatten_1 (Flatten)             │ (None, 18432)          │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_2 (Dense)                 │ (None, 512)            │     9,437,696 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout_1 (Dropout)             │ (None, 512)            │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_3 (Dense)                 │ (None, 1)              │           513 │
└─────────────────────────────────┴────────────────────────┴───────────────┘
```

**Total Parameters:** 9,679,041

## 📈 Training Results

### Training Progress

<img width="977" height="554" alt="Epoch training visualization" src="https://github.com/user-attachments/assets/99b606f4-5106-46ab-be4a-79a52cc36901" />

### Performance Metrics

- **Validation Accuracy:** 88.88%

## 🛠️ Tech Stack

- Python
- TensorFlow/Keras
- NumPy
- Matplotlib
- PIL

## 🚀 Getting Started


### Usage


- Load and preprocess image
- Run prediction
- Get classification result (Cat or Dog)





