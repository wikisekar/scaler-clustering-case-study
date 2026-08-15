# Scaler Learner Clustering Case Study

## Overview

This project applies exploratory data analysis, data preprocessing, feature engineering, and unsupervised machine learning to segment learners into meaningful groups.

The project uses K-Means Clustering and Hierarchical Clustering to identify learner segments based on professional experience, compensation, job position, company information, and CTC update behavior.

## Objectives

- Perform exploratory data analysis
- Handle missing values and duplicates
- Detect and treat extreme outliers
- Perform feature engineering
- Transform skewed compensation data
- Standardize clustering features
- Evaluate clustering tendency using Hopkins Statistic
- Determine the optimal number of clusters using the Elbow Method
- Build K-Means clusters
- Perform Hierarchical Clustering
- Evaluate cluster compactness using WCSS and BCSS
- Visualize clusters using PCA
- Compare unsupervised clusters with manually defined clusters using ARI and NMI
- Generate business recommendations from the cluster profiles

## Data Preprocessing

The analysis includes:

- Duplicate removal
- Cleaning company and job-position strings
- Missing-value imputation
- Extreme-outlier treatment using percentile-based filtering
- Years-of-experience feature engineering
- CTC capping
- Frequency encoding of company and job-position
- Creation of the `no_of_ctc_update` feature
- Log transformation of CTC
- Feature scaling using `StandardScaler`

## Features Used for Clustering

The final clustering features include:

- Years of Experience
- Number of CTC Updates
- Company Frequency Encoding
- Job Position Frequency Encoding
- Log-transformed CTC

## Machine Learning Approach

### 1. Hopkins Statistic

The Hopkins Statistic was used to evaluate whether the dataset contains meaningful clustering structure.

The analysis indicated a strong clustering tendency.

### 2. K-Means Clustering

The Elbow Method was used to identify the appropriate number of clusters.

The analysis selected:

**5 clusters**

K-Means was then applied using `random_state=42`.

### 3. Hierarchical Clustering

Hierarchical clustering was performed using Ward linkage.

A representative sample of 10,000 observations was used to generate the dendrogram and reduce memory requirements.

Both the Elbow Method and the dendrogram supported a five-cluster solution.

## Cluster Evaluation

The project evaluates clustering using:

- WCSS (Within-Cluster Sum of Squares)
- BCSS (Between-Cluster Sum of Squares)
- PCA visualization
- Cluster-size analysis
- ARI (Adjusted Rand Index)
- NMI (Normalized Mutual Information)

The reported WCSS for five clusters was approximately:

**341,816.65**

Comparison with the manually defined clusters produced:

- **ARI: 0.096**
- **NMI: 0.125**

These values indicate low agreement between the manual clustering and the unsupervised clustering.

## Cluster Insights

### Cluster 0

- Mid-level experience
- Moderately high compensation
- Backend and FullStack roles are prominent

### Cluster 1

- Similar experience to Cluster 0
- Lower average compensation
- FullStack and Frontend roles are prominent
- Largest cluster, representing approximately 33% of learners

### Cluster 2

- High compensation
- Above-average experience
- Backend Engineering is prominent

### Cluster 3

- Highest compensation
- Highest experience
- Leadership roles are prominent

### Cluster 4

- Lower compensation
- Slightly lower experience
- Backend Engineering and other roles are common

## Business Recommendations

The identified learner segments can support:

- Personalized learning paths
- Targeted marketing campaigns
- Career development recommendations
- Technical upskilling programs
- Leadership and executive learning programs
- Retention strategies
- Career path recommendations

The analysis also recommends periodically re-running clustering as learner behavior, compensation, roles, and business requirements change.

## Visualizations

The project includes:

- Box plots
- Distribution plots
- Correlation heatmaps
- Elbow Method visualization
- Hierarchical clustering dendrogram
- PCA cluster visualization
- Cluster-size distribution
- Compensation distribution across clusters
- Years-of-experience distribution
- CTC-update distribution

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Yellowbrick
- Jupyter Notebook

## Project Files

| File | Description |
|---|---|
| `vignesh_Scaler_Clustering_caseStudy.ipynb` | Complete exploratory analysis and clustering workflow |
| `vignesh_scaler_clustering_casestudy.py` | Python version of the analysis |
| `README.md` | Project documentation |
| `requirements.txt` | Python dependencies |

## Dataset

The notebook currently expects the dataset file:

`scaler_clustering.csv`

The dataset is not included in this repository at this stage.

Place the dataset in the project directory before running the notebook.

## How to Run

Install the required Python packages:

```bash
pip install -r requirements.txt