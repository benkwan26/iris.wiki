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

# Results and Visualizations

To better understand the performance of both MATLAB’s built-in network and the custom implementation, we present the following visualizations:

![alt text](https://github.com/benkwan26/iris/blob/main/figures/ann-1.png "I. versicolor sepal data")
Figure 1: This scatter plot shows the two input features (sepal length and sepal width) for all 150 Iris samples. Each point is colour-coded Versicolor and other. This 2D view reveals partial overlap between Versicolor and other, making classification a non-trivial task.

![alt text](https://github.com/benkwan26/iris/blob/main/figures/ann-2.png "I. versicolor sepal data: MATLAB network")
Figure 2: This figure illustrates the class predictions produced by MATLAB’s built-in neural network. The decision boundaries reflect the trained network’s attempt to separate Versicolor from the other species using the default toolbox configuration.

![alt text](https://github.com/benkwan26/iris/blob/main/figures/ann-3.png "I. versicolor sepal data: custom network")
Figure 3: This plot shows the classification output of the custom-built neural network trained via steepest descent and backpropagation. While the boundaries may differ slightly from the MATLAB network, the performance is comparable. Minor discrepancies may result from differences in initialization, learning rate, or the gradient implementation.