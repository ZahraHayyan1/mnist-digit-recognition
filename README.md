# mnist-digit-recognition
Neural network for handwritten digit recognition using the MNIST dataset (TensorFlow/Keras)
# MNIST Digit Recognition

A simple neural network built with TensorFlow/Keras to recognize handwritten digits (0-9) from the MNIST dataset.

---

## Project Description
This project trains a neural network on the MNIST dataset, which contains 28x28 grayscale images of handwritten digits. 
The model consists of three layers:
1. **Flatten Layer** – Converts the 2D image into a 1D vector for processing.
2. **Dense Layer** – Learns patterns and features from the image.
3. **Output Layer** – Uses softmax activation to produce probabilities for each digit (0-9).

The model is then tested on unseen images from the MNIST test set.

---

## How to Use
1. Clone or download this repository.
2. Install the requirement (see below). 
3. Run `mnist_model.py` to train the model and display predictions for random test images from the MNIST dataset.

---

## Requirements
- Python 3.x
- TensorFlow
- NumPy
- Matplotlib
