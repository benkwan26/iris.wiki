# Overview
This code demonstrates the application of Linear Discriminant Analysis (LDA) using MATLAB to distinguish between two classes: Setosa and all remaining data. LDA is a supervised dimensionality reduction technique that identifies a linear combination of features that best separates multiple classes. The process is applied to both sepal and petal measurements (length and width), with comparisons to K-means clustering to illustrate differences between supervised and unsupervised approaches. Additionally, classification thresholds are explored using the resulting LDA scores.

# Key Steps

1. Load and Prepare Iris Data - Sepals
   * We begin by loading the Fisher Iris dataset and extracting the sepal length and width.
   * We define two groups:
      * Group 1: Setosa
      * Group 2: Versicolor and Virginica

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-1.png "Sepal Features Colored by Species Group")

   Figure 1: Sepal Features Colored by Species Group

2. K-Means Clustering Performance
   * We apply K-means clustering as an unsupervised alternative to assess separability.

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-2.png "")

   Figure 2: K-Means Clustering Results on Sepal Features

3. Compute LDA Axis
   1. Compute class-wise means
   2. Compute within-class scatter matrix
   3. Compute between-class scatter matrix
   4. Compute Fisher’s Linear Discriminant

4. Project Data onto LDA Axis
   * We project the data onto the LDA axis to obtain LDA scores.

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-3.png "LDA Scores (Sepal Features)")

   Figure 3: LDA Scores (Sepal Features)

5. Repeat for Petal Features
   * Now we repeat the entire process using petal length and width.

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-4.png "Petal Features Coloured by Species Group")

   Figure 4: Petal Features Coloured by Species Group

   * We perform the same steps: calculate Sw, Sb, LDA vector, and LDA scores.

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-5.png "LDA Scores (Petal Features)")

   Figure 5: LDA Scores (Petal Features)

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-6.png "LDA Scores (Petal Features)")

   Figure 6: LDA Scores (Alternative separation)

6. Classification Using LDA
   * We use a threshold to classify new data based on LDA scores.

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-7.png "LDA Classification")

   Figure 7: LDA Classification with Threshold -0.3

7. Visualizing the LDA Axis
   * We visualize the LDA axis on zero-mean data.
   * We also plot the LDA direction line:

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-8.png "Zero-Mean Data")

   Figure 8: Zero-Mean Data

   ![alt text](https://github.com/benkwan26/iris/blob/main/figures/lda-9.png "Zero-Mean Data with LDA Axis")

   Figure 9: Zero-Mean Data with LDA Axis and Classification Regions