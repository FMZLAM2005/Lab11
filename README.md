# Lab11

# Credit Card Customer Segmentation using K-Means Clustering

## Overview
This project applies K-Means clustering on credit card customer data to identify different customer segments based on their spending and financial behavior.

This is an unsupervised learning project because the dataset does not contain predefined customer group labels.

## Dataset Information
The dataset contains customer credit card behavior information, including:
- BALANCE
- PURCHASES
- CASH_ADVANCE
- CREDIT_LIMIT
- PAYMENTS
- PURCHASES_FREQUENCY
- TENURE
- Other financial behavior features

## Tasks Performed

### 1. Data Exploration
Used:
- head()
- info()
- describe()

to understand the dataset structure and feature distributions.

### 2. Data Cleaning
- Removed the `CUST_ID` column because it is only an identifier
- Checked for missing values
- Applied mean imputation to handle missing values

### 3. Exploratory Data Analysis (EDA)
Created:
- Histograms
- Correlation heatmap
- Scatter plots between important variables

to understand customer behavior patterns.

### 4. Feature Scaling
Applied `StandardScaler` to standardize the dataset before clustering.

Scaling is important because K-Means is distance-based and features have different ranges.

### 5. Choosing the Optimal Number of Clusters
Used:
- Elbow Method
- Silhouette Score

to compare clustering performance for different K values.

### 6. K-Means Clustering
- Trained the final K-Means model with K = 4
- Added cluster labels to the dataset

### 7. Cluster Analysis
Generated summary statistics for each cluster using groupby() to understand customer segments.

### 8. PCA Visualization
Applied PCA to reduce dimensions and visualize clusters in a 2D plot.

## Customer Segments
Example cluster interpretations:
- Cluster 0: Low spending and low balance customers
- Cluster 1: Active customers with high purchases
- Cluster 2: Customers relying heavily on cash advances
- Cluster 3: High-value customers with high balances and spending

## Results
The clustering process successfully grouped customers into meaningful segments that can support marketing and business strategies.

## Business Applications
The company can use these customer segments for:
- Personalized marketing
- Customer retention strategies
- Financial product recommendations
- Targeted promotions

## Libraries Used
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
