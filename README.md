# Credit Card Customer Segmentation

This project performs customer segmentation on a real-world dataset of credit card holders using **KMeans Clustering**. The goal is to identify distinct groups of customers based on their usage behavior to help with targeted marketing strategies.

## 📊 Dataset
The dataset is the **Credit Card Dataset for Clustering** from Kaggle. It contains information for ~9,000 customers with 18 behavioral features such as:
- `BALANCE`: Balance amount left in their account to make purchases.
- `PURCHASES`: Amount of purchases made from account.
- `CASH_ADVANCE`: Cash in advance given by the user.
- `CREDIT_LIMIT`: Limit of Credit Card for user.
- `PAYMENTS`: Amount of Payment done by user.

## 🛠️ Process
1. **Data Preprocessing**: Handled missing values (`MINIMUM_PAYMENTS`, `CREDIT_LIMIT`) using median imputation.
2. **Feature Engineering**: Standardized and Normalized the features for optimal KMeans performance.
3. **Elbow Method**: Determined the optimal number of clusters (K=4).
4. **Clustering**: Applied KMeans algorithm to group customers.
5. **Dimensionality Reduction**: Used **PCA** to visualize high-dimensional clusters in 2D space.

## 📈 Visualizations

### 1. Elbow Method (Finding K)
Used the Within-Cluster Sum of Square (WCSS) to find the "elbow" point.
![Elbow Method](elbow_method.png)

### 2. Customer Segments (PCA Projection)
Visual representation of the four identified clusters.
![Customer Segments](customer_segments.png)

## 🔍 Key Findings (Segments)
- **Cluster 0 (Premium Spenders)**: High credit limits, high balances, and very high purchase frequency.
- **Cluster 1 (Budget Conscious)**: Lower balances and moderate purchases; sensitive to limits.
- **Cluster 2 (Inactive/High-Balance)**: High balances but low purchase activity; likely use for cash advances.
- **Cluster 3 (Active Small Spenders)**: Low balances but frequent/active purchasing relative to their account size.

## 📁 Repository Structure
- `Credit_Card_Data.csv`: The raw dataset.
- `Customer_Segmentation_Analysis.ipynb`: Detailed Jupyter Notebook with code and outputs.
- `Customer_Segmentation_Report.md`: Formal high-level report.
- `elbow_method.png`: Visualization of the Elbow Method.
- `customer_segments.png`: PCA scatter plot of segments.

---
*Created as part of the ARCH TECHNOLOGIES Internship Task.*
