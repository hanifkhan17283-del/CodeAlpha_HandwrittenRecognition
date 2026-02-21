# Handwritten Digit Recognition using CNN

## Objective
Recognize handwritten digits (0-9) using Convolutional Neural Networks.

## Dataset
- MNIST dataset (built-in from Keras)
- 28x28 grayscale images
- Training samples: 60,000
- Test samples: 10,000

## Model
- CNN with 2 convolutional layers + 2 max pooling layers + 1 dense hidden layer
- Activation: ReLU
- Output layer: Softmax (10 classes)

## Results
- Test Accuracy: ~98–99%
- Confusion matrix shows most predictions are correct

## Instructions to Run
1. Clone the repo
2. Install dependencies:
```bash
pip install -r requirements.txt