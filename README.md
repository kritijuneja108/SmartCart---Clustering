# SmartCart---Clustering
Unsupervised Machine Learning Model for customer segmentation using KMeans Clustering, Agglomerative Clustering, and PCA to drive personalized marketing and retention for SmartCart

## Project Goal:
Replace generic marketing campaigns with data-driven customer segmentation by grouping SmartCart's 2,240 customers into distinct behavioral segments using unsupervised machine learning, enabling personalized promotions and early churn prevention. 

## Dataset Summary:
**Source File:**: [smartcart_customers.csv](./smartcart_customers.csv) 
**Scale**: 2,240 customer records across 22 features.
**Key Signals**: - Demographics (Income, Education, Marital status, etc.)
                 - Product spending (Mntwines, Mntmeatproducts, etc.)
                 - Purchase channels (Numwebpurchases, Numstorepurchases, etc.)
                 - Loyalty Indicators (Recency, Dt_customer)
                 
## Methods and workflow:
**Data Cleaning**: Missing value handling, Outlier removal, feature engineering, dropping irrelevant features.
**Data Exploration**: Correlation Heatmap and Analysis
**Pre-processing**: one-hot encoder and standard scaler 
**Unsupervised learning clustering models:** K-means and agglomerative clustering
**Analyzing K values**: elbow method and silhouette score
**Visualization**: 2D and 3D visualization after PCA 

## Result:
- Grouped customers into four clusters, from high spending to least spending customers with strategies to increase engagement.
