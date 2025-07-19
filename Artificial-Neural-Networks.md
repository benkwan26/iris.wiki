# Overview

This module demonstrates how to implement and train a two-layer artificial neural network (ANN) using MATLAB for supervised classification. We specifically use two features from the dataset—sepal length and sepal width—to classify between three Iris species: Setosa, Versicolor, and Virginica. The objective function measures the mismatch between predicted outputs and actual labels using a cross-entropy or squared error loss (depending on implementation). Training consists of minimizing this loss by adjusting network weights.

# Network

## Structure

The ANN follows a simple architecture:

- Input layer: 2 units (sepal length, sepal width)
- Hidden layer: 2 logistic (sigmoid) neurons
- Output layer: 1 neuron (binary classification)

This network is trained using steepest descent with a fixed step size, an approach that treats the network's training as an unconstrained optimization problem.

## Methods

1. Steepest Descent
- Iterate over weight updates using gradients
- Use a fixed learning rate (step size)
- Stop training after a set number of iterations or based on convergence

2. Gradient Calculation via Backpropagation
- Gradient of the loss with respect to each weight
- Partial derivatives through the chain rule
- Efficient computation through vectorization where possible

3. Training and Evaluation
- Confusion matrix to compare predicted vs actual class labels
- Optionally, decision boundaries can be visualized to assess separability