MNIST Classification in PyTorch

This project presents handwritten digit classification on the MNIST dataset using PyTorch.

The notebook includes:
- a baseline fully connected neural network (NN),
- a convolutional neural network (CNN),
- experiments with different dropout values,
- batch normalization tests,
- model evaluation using accuracy, confusion matrix, and F1-score.

## Project goal
The goal of the project was to compare a simple neural network with a CNN and check how architectural changes affect classification performance.

## Results
- Baseline NN achieved around **97% accuracy**
- CNN achieved around **99% accuracy**
- Batch normalization slightly improved performance
- Very high dropout (0.5) reduced model quality

## Tech stack
- Python
- PyTorch
- NumPy
- Matplotlib
- scikit-learn
