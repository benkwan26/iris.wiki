# Overview

This script clusters the Iris dataset using k-means clustering applied to petal length and width measurements. It focuses on separating Iris setosa from the other species through an unsupervised learning approach. The script includes intelligent labeling of clusters by sorting centroid positions to assign consistent class labels. It calculates a separating hyperplane based on the centroids, providing a linear decision boundary between clusters. Visualization components display the clustered data points, class centroids, the separating hyperplane, and highlight misclassified samples. Additionally, the script saves key variables—such as the data matrix, true labels, hyperplane parameters, and color map—for future analysis or reuse.

# Key Steps

1. Data Loading and Preprocessing
   * Loads the Iris dataset.
   * Extracts petal length and petal width.
   * Creates a binary label vector.

2. K-Means Clustering
   * Applies k-means clustering with 2 clusters.
   * Stores the centroid coordinates.
   * Stores the assigned cluster index.

3. Cluster Label Assignment
   * Sorts centroids based on x-coordinate.
   * Assigns the leftmost centroid as Class 1, the other as Class 0.
   * Stores binary cluster label vector.

4. Visualization
   * Uses red for class 0 and blue for class 1.
   * Plots data points, centroids, and the midpoint between them.
   * Computes the midpoint and the direction vector between centroids.
   * Adds an arrow from the midpoint toward Class 1 centroid.

5. Separating Hyperplane Calculation
   * Computes the bias term so the hyperplane passes through the midpoint.
   * Forms the augmented vector.
   * Plots the separating hyperplane using the custom `plotline` function.

6. Saving and Error Analysis
   * Saves relevant variables for later use.
   * Identifies misclassified points.
   * Circles misclassified observations in magenta on the plot.

![alt text](https://github.com/benkwan26/iris/blob/main/figures/clustering.png "Iris setosa data")

Figure 1: The visualization uses red to represent class 0 and blue for class 1. It plots the data points along with the centroids and highlights the midpoint between them. The script computes both the midpoint and the direction vector connecting the centroids, which provides insight into the cluster separation. Magenta circles highlight misclassifications. Additionally, an arrow is drawn from the midpoint pointing toward the Class 1 centroid, visually indicating the direction from one cluster center to the other.