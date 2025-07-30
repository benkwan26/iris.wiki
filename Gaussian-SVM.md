# Overview
This script demonstrates the use of Support Vector Machines (SVM's) with a Gaussian (RBF) kernel to classify data and visualize decision boundaries. The script is divided into three sections, each applying the same SVM methodology to different datasets: synthetic datasets with 6 and 7 samples, and the Iris dataset. It begins by visualizing two-dimensional datasets using scatter plots to display the distribution of data points by class. Next, it trains an SVM classifier using MATLAB’s `fitcsvm` function, applying a Gaussian kernel without standardizing the features. Once the model is trained, it predicts class scores over a dense grid of points, allowing for fine-grained evaluation of the decision surface. Finally, it plots the SVM decision boundary—defined as the contour where the predicted score is zero—using MATLAB’s contour function, effectively separating the two classes visually.

# Key Steps
1. Classification on 6-Point Dataset
   * Displays the dataset in a scatter plot with class labels -1 and 1.
   * Trains an SVM classifier using an RBF kernel, with no standardization and a kernel scale of 1.
   * Computes the SVM decision boundary and overlays it as a contour plot on the scatter diagram.

2. Classification on 7-Point Dataset
   * Visualizes a similar two-class dataset with 7 points.
   * Trains the SVM on this dataset.
   * Again, the decision boundary is plotted.

3. Classification of Iris Dataset
   * Plots the Iris data using selected features and binary class labels (e.g., classifying Virginica vs others).
   * Fits an SVM using a Gaussian kernel.
   * Computes and plots the nonlinear decision boundary for the binary classification.

![alt text](https://github.com/benkwan26/iris/blob/main/figures/gaussian-svm.png "gaussian svm")

Figure 1: Visualization of SVM classification using a Gaussian kernel on various datasets. The scatter plot of the data points coloured by class label, with the SVM decision boundary overlaid as a black contour line representing the zero-level decision score. The boundary separates the two classes based on the learned non-linear decision surface.