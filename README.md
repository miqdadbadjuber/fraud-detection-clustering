<div align="center">

![Project Banner](assets/banner.png)

# Unsupervised Bank Transaction Clustering

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

K-Means and PCA behavioral segmentation across 2,537 retail bank transactions (`dataset/bank_transactions.csv`) to surface anomalous account behavior such as repeated failed login attempts and unusually large transfers without pre-labeled fraud ground truth.

## Why Preprocessing Order Matters Here

Two naive steps silently break clustering on this dataset. First, because 2,396 of 2,537 transactions record LoginAttempts = 1.0, both Q1 and Q3 equal 1.0 (IQR = 0). Filtering values outside 1.5 * IQR drops every single one of the 120 records with 2 to 5 login attempts. Second, Location spans 43 city names: label-encoding it to integers 0..42 alongside standardized (-1.5..+2.5) numeric columns forces K-Means and PCA to group transactions alphabetically by city instead of financial behavior.

In [fraud_detection_clustering.ipynb](fraud_detection_clustering.ipynb), missing values and duplicates are dropped (2,135 rows retained, keeping 101 records with LoginAttempts > 1), Location and ID columns stay excluded from Euclidean distance, and the five numeric metrics (TransactionAmount, CustomerAge, TransactionDuration, LoginAttempts, AccountBalance) are scaled uniformly via `StandardScaler`.

## Exploratory Distributions

<p align="center">
  <img src="assets/correlation-matrix.png" alt="Correlation matrix of numeric transaction features" width="620">
</p>

<p align="center">
  <img src="assets/feature-distributions.png" alt="Histograms for transaction amount, age, duration, login attempts, and balance" width="780">
</p>

<p align="center">
  <img src="assets/transaction-boxplot.png" alt="Transaction amount distribution by customer occupation" width="700">
</p>

## Cluster Selection (k = 4) & PCA Projection

Evaluating k = 2..7 across inertia and silhouette criteria reaches silhouette 0.2608 (inertia 5,672.4) at k = 4, aligning the elbow inflection with separation of anomalous sub-populations. Projecting the five standardized variables onto two principal components retains 47.55% of total variance (PC1 = 26.72%, PC2 = 20.83%).

<p align="center">
  <img src="assets/silhouette-score.png" alt="K-Means distortion elbow and silhouette score across k=2..7" width="760">
</p>

<p align="center">
  <img src="assets/cluster-visualization.png" alt="Four behavioral clusters projected onto 2D PCA" width="720">
</p>

## Discovered Behavioral Profiles

Because the source log includes no audited fraud ground truth, resulting groups describe behavioral cohorts rather than confirmed fraud classifications. Segment 1 isolates high-retry login sessions (mean 3.95 attempts), while Segment 3 isolates high-value transfers (mean $882.09):

| Cluster | Transactions | Mean Amount | Mean Age | Mean Duration | Mean Login Attempts | Mean Balance | Modal Occupation / Channel |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 0 | 703 | $232.35 | 27.6 yrs | 122.4 s | 1.01 | $1,864.46 | Student / Branch |
| 1 | 77 | $279.49 | 43.9 yrs | 134.4 s | 3.95 | $5,452.11 | Engineer / Online |
| 2 | 1,081 | $194.16 | 55.2 yrs | 118.3 s | 1.01 | $7,163.26 | Doctor / Branch |
| 3 | 274 | $882.09 | 46.6 yrs | 117.5 s | 1.02 | $5,112.37 | Retired / Online |

Exported CSV files (`dataset/data_clustering.csv` and `dataset/data_clustering_inverse.csv`) feed directly into the companion supervised classification repository: [fraud-detection-classification](https://github.com/miqdadbadjuber/fraud-detection-classification).

## Running Locally

```bash
pip install -r requirements.txt
jupyter notebook fraud_detection_clustering.ipynb
```

LICENSE: [MIT](LICENSE)
