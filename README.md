# K-Means Clustering on Iris Dataset with Elbow Method

This repository demonstrates unsupervised clustering on the classic Iris dataset using **K-Means** in R. It features an approach to select the optimal number of clusters (*k*) with the **Elbow Method**, visualizes clustering results using PCA, and provides clear step-by-step R code and explanations.

## Features

- **Data Preparation:** Loads and pre-processes the Iris dataset for clustering tasks.
- **Elbow Method:** Implements the Elbow Method to objectively determine the best number of clusters.
- **K-Means Clustering:** Performs clustering based on selected *k*, outputting cluster centers and sizes.
- **Visualization:** Utilizes PCA and ggplot2 to visualize clusters and compare them with true species labels.
- **Interpretation:** Includes analytical commentary to help interpret clustering results and their alignment with actual classes.

## Folder Contents

- `README.md` — Project overview and instructions
- `kmeans-clustering-iris.R` — Main R script with commented code for all steps
- `cover.png` — Optional cover image for documentation or notebook thumbnail

## Getting Started

1. Clone this repository:
    ```
    git clone https://github.com/<your-username>/kmeans-iris-elbow-method.git
    ```
2. Open `kmeans-clustering-iris.R` in RStudio or your preferred R environment.
3. Run the script to perform clustering and visualize results.
4. Optionally, upload the project as a Kaggle notebook for wider sharing.

## Usage Example

Load libraries and data
library(datasets)
library(ggplot2)
data(iris)
iris_data <- iris[, -5]

Elbow method: select optimal k
wss <- sapply(1:10, function(k) kmeans(iris_data, centers=k, nstart=25)$tot.withinss)
plot(1:10, wss, type='b', pch=19, xlab='Number of Clusters K', main='Elbow Method For Optimal k')

Run K-Means with chosen k
kmeans_result <- kmeans(iris_data, centers=3, nstart=25)

<img width="588" height="519" alt="image" src="https://github.com/user-attachments/assets/9b664310-2f2d-4331-b467-b93b9fbd440f" />

<img width="616" height="533" alt="image" src="https://github.com/user-attachments/assets/c3f67c28-958e-401e-9ff1-196d5e0bd922" />


## Visual Output

Clusters are visualized using PCA reduction, allowing comparison between K-Means clusters and true Iris species.

## Tags

`k-means clustering` · `elbow method` · `iris dataset` · `clustering` · `R` · `PCA` · `data visualization` · `machine learning`

## License

This project is licensed under the [Apache-2.0 License](LICENSE).

---

Feel free to fork, contribute, or use as a template for your clustering projects!
