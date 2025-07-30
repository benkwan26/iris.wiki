# Overview
This MATLAB script demonstrates the application of Kernel Principal Component Analysis (PCA) using a Gaussian kernel, and compares it to Conventional PCA on the well-known Iris dataset. Both dimensionality reduction techniques are used to project high-dimensional data into a lower-dimensional space, followed by clustering using K-means to observe how well the data separates.

Principal Component Analysis (PCA) is a technique used to reduce the dimensionality of a dataset while preserving as much of its variance as possible. Kernel PCA builds upon this approach by enabling the analysis of data that is not linearly separable, projecting it into a higher-dimensional feature space through the use of a nonlinear kernel—commonly the Gaussian (RBF) kernel. In this script, the Iris dataset is used to demonstrate both methods. The data is first loaded and preprocessed, then conventional PCA is applied, followed by K-means clustering on the reduced data. Next, Kernel PCA is performed using a Gaussian kernel, again followed by clustering. Finally, the results of both approaches are compared using two-dimensional scatter plots that visualize the cluster structures in the reduced spaces.

# Key Steps

1. Data Preparation
   * The Iris dataset contains 150 samples of 3 species, each described by 4 features.
   * The data is standardized using z-scores for kernel-based methods and mean-centered for conventional PCA.
   * A binary label vector y is also prepared for optional supervised evaluation, though it is not used directly in this unsupervised pipeline.

2. Conventional PCA
   * PCA is performed by applying Singular Value Decomposition (SVD) to the zero-mean data.
   * The data is projected onto the first two principal components.
   * K-means clustering is applied to the reduced 2D representation.
   * A scatter plot shows the cluster assignments in PCA space.

![alt text](https://github.com/benkwan26/iris/blob/main/figures/kernel-pca-1.png "kernel pca 1")

Figure 1: K-means clustering after dimensionality reduction via conventional PCA.

3. Kernel PCA with Gaussian Kernel

   Kernel PCA generalizes linear PCA by computing principal components in a high-dimensional feature space defined implicitly by a kernel function. The Gaussian kernel is used to construct the Gram matrix, which captures the pairwise similarity of points in the transformed space.

   * The Gram matrix W is constructed using pairwise Gaussian similarities between data points.
   * The observation-based scatter matrix Su is calculated using a centering operation.
   * Eigen decomposition is applied to Su to extract principal components in the kernel-induced space.
   * The top two eigenvectors are used to compute the 2D projection of the data.
   * K-means clustering is performed on this projection, and the results are visualized.

![alt text](https://github.com/benkwan26/iris/blob/main/figures/kernel-pca-2.png "kernel pca 2")

Figure 2: K-means clustering after dimensionality reduction via Kernel PCA with a Gaussian kernel. The Kernel PCA method shows improved class separation due to its ability to model nonlinear structures.

# Comparison and Insights

Both methods attempt to reduce the data from four dimensions to two for visualization and clustering. Conventional PCA assumes linear structure and may not effectively separate nonlinearly separable data. Kernel PCA, by operating in a higher-dimensional space via the Gaussian kernel, can capture more complex, nonlinear patterns in the data.

In this script:

   * Conventional PCA uses the covariance matrix approach via SVD, where eigenvectors of the feature covariance matrix define the principal directions.
   * Kernel PCA replaces the feature covariance matrix with the centered Gram matrix, capturing relationships in a nonlinear feature space without explicitly computing the higher-dimensional mapping (a key advantage known as the "kernel trick").