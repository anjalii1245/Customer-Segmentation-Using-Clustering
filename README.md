## Customer Segmentation using K-means Clustering
Project Overview
This project segments mall customers into distinct groups based on their annual income and spending score using K-means clustering. The goal is to identify actionable customer personas for targeted marketing and personalized engagement.

Dataset
Publicly available "Mall Customers" dataset

Features used:

Annual Income (k$)

Spending Score (1-100)

Sample size: 200+ customers

Methodology
Data Preprocessing
Selected relevant numerical features for clustering.

Scaled features using StandardScaler for normalization.

Finding Optimal Clusters
Employed the Elbow method by plotting Within-Cluster Sum of Squares (WCSS) for k values from 1 to 10.

Optimal cluster count identified as 5, where WCSS drop slows significantly.

Clustering & Visualization
Performed K-means clustering with k=5 clusters.

Visualized clusters using PCA for 2-dimensional representation.


Elbow plot determining optimal number of clusters.
Results
Cluster	Average Annual Income (k$)	Average Spending Score	Customer Persona Description
0	55.30	49.52	Average income and spending; general segment
1	86.54	82.13	High income and high spenders; premium customers
2	25.73	79.36	Low income but high spenders; budget-conscious yet engaged
3	88.20	17.11	High income with low spending; potential upsell targets
4	26.30	20.91	Low income, low spenders; highly price-sensitive segment
Business Insights
Premium Group (Cluster 1): High income and high spending customers offer excellent potential for exclusive offers and loyalty programs.

Budget Loyalists (Cluster 2): Lower income but high engagement; targeted discounts and value deals recommended.

Low Engagement, High Earnings (Cluster 3): May respond well to upselling and premium product awareness campaigns.

Price-Sensitive Group (Cluster 4): Focus marketing on affordability and essential products.

General Cluster (Cluster 0): Suitable for broad campaigns and cross-selling.

Conclusion
Using K-means clustering on annual income and spending score data, five meaningful customer segments were identified. These insights can enhance targeted marketing strategies, driving better customer retention and optimized resource allocation.
