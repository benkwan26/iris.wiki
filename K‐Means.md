# Overview
This script demonstrates how to apply K-means clustering to a subset of the Iris dataset using MATLAB. The code focuses on unsupervised clustering of two features—petal length and petal width—and visualizes the resulting clusters along with the computed cluster centroids and a separating line. The script follows a sequence of steps to apply K-means clustering to the Iris dataset. It begins by loading the data and visualizing the selected features (petal length and petal width) to get an initial sense of the data distribution. K-means clustering is then performed with two clusters to partition the dataset into distinct groups. After clustering, each data point is colored according to its cluster assignment, and the centroids of the clusters are plotted to highlight their positions. A linear decision boundary is computed based on the vector between the centroids to visually separate the clusters. Optionally, if the true class labels are known, the quality of the clustering can be evaluated using metrics such as accuracy or sensitivity.

# Key Steps

1. Visualizing the Data
   * Plots the 2D data points (petal length vs. petal width).
   * Provides a visual cue to help decide the number of clusters (k).

![alt text](https://github.com/benkwan26/iris/blob/main/figures/k-means-1.png "k-means 1")

Figure 1: Visualization of Iris data.

2. Applying K-Means Clustering
   * Applies K-means clustering to partition the data into 2 clusters.

3. Visualizing Clusters and Centroids
   * Displays clustered data with different colors and marks the centroids with black dots.
   * Colors are manually assigned based on cluster labels.

4. Computing a Linear Separation Between Clusters
   * To visualize a separating line between the two clusters, the script computes a normal vector and bias term that define the decision boundary.
   * This line approximates the midpoint and direction separating the two clusters.

Although K-means is unsupervised, performance can be evaluated by comparing the cluster assignments to known labels (available in the species variable). Metrics such as accuracy, precision, recall, and confusion matrix can be computed if needed.



![alt text](https://github.com/benkwan26/iris/blob/main/figures/k-means-2.png "k-means 2")

Figure 2: K-means clustering applied to the Iris dataset using petal length and petal width. Clustered points are shown in red and blue with black centroids. A separating line between the clusters, based on the centroid vector, is plotted in black.