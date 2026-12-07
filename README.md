# MNIST Handwritten Digit Classification using CNN

## Overview
This project uses a Convolutional Neural Network (CNN) to recognize and classify handwritten digits from 0 to 9 using the MNIST dataset.

## Dataset
The MNIST dataset contains grayscale images of handwritten digits.

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Number of classes: 10 (digits 0–9)

**Dataset Source:** Built-in MNIST dataset loaded using TensorFlow/Keras.

## Project Workflow
1. Load the MNIST dataset.
2. Explore and prepare the image data.
3. Build a CNN model using convolutional and pooling layers.
4. Compile the model using the Adam optimizer and sparse categorical crossentropy loss.
5. Train the model.
6. Evaluate the model on test data.
7. Predict handwritten digits.

## CNN Architecture
- Conv2D – 32 filters
- MaxPooling2D – 2 × 2
- Flatten
- Dense – 100 neurons with ReLU activation
- Output Dense – 10 neurons with Softmax activation

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Key Learning Outcomes
- Understanding CNN fundamentals
- Working with image datasets
- Applying convolution and pooling operations
- Building and training a digit classification model
- Evaluating a deep learning model
