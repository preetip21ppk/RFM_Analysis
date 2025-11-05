# 🛍️ Customer Segmentation using RFM Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-yellow)
![NumPy](https://img.shields.io/badge/Library-NumPy-lightblue)
![Scikit-learn](https://img.shields.io/badge/ML-Scikit--learn-orange)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-green)
![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-teal)
![Jupyter](https://img.shields.io/badge/Tool-Jupyter%20Notebook-brown)

---
## 📌 Overview

This project implements **RFM Analysis (Recency, Frequency, Monetary)** to segment customers based on their purchasing behavior using an **eCommerce dataset from Kaggle**.  

By analyzing RFM metrics, the project identifies distinct customer groups and provides **data-driven insights** for targeted marketing, customer retention, and strategic business growth.  

✅ **Impact:**  
The analysis uncovered high-value customers, inactive buyers, and spending patterns, enabling **personalized marketing campaigns** and **improved engagement strategies**.

---

## 🚀 Workflow & Methodology

### 🧹 Data Preprocessing
- Processed a dataset with **~540K rows and 8 columns**.  
- Handled missing values, standardized date formats, cleaned column names, and removed duplicates to ensure data quality.

### 📊 RFM Calculation
- **Recency:** Days since the customer’s most recent purchase.  
- **Frequency:** Total number of transactions.  
- **Monetary:** Total amount spent.  
- Computed RFM scores for **4,372 unique customers**.

### 🏷️ RFM Segmentation
- Assigned quartile-based RFM scores (1–4).  
- Created composite RFM codes (e.g., `432`) for behavior-based segmentation.

### 🤖 Customer Clustering (K-Means)
- Standardized RFM metrics using **StandardScaler**.  
- Determined optimal clusters (**k = 3**) using the **Elbow Method**.  
- Segmented customers into **three behavioral clusters**.

### 👥 Segment Profiling
| Cluster | Description |
|----------|--------------|
| **Cluster 1** | Recent but infrequent high spenders |
| **Cluster 2** | **“Champions”** – frequent and high-value customers |
| **Cluster 3** | Dormant/low-value customers needing re-engagement |

### 📉 Visualization
- Bar charts for average RFM metrics.  
- Scatter plots (R vs F, F vs M, R vs M).  
- Heatmap of RFM correlations to visualize behavioral relationships.

### 💡 Marketing Recommendations
- **Loyalty programs** for Champions.  
- **Reactivation campaigns** for Dormant users.  
- **Upselling offers** for Recent but Infrequent buyers.  
- **Premium bundles** for High Spenders.  
- **Educational promos** for Low-Value customers.

---

## 📊 Key Highlights

✅ **RFM Analysis:** Segmentation using Recency, Frequency, and Monetary metrics.  
✅ **K-Means Clustering:** Data-driven behavioral grouping.  
✅ **Behavioral Insights:** Identification of Champions, Dormant users, and High Spenders.  
✅ **Actionable Strategies:** Personalized marketing and retention recommendations.  
✅ **Visual Analytics:** Heatmaps, scatter plots, and bar charts to support insights.

---

## 🧠 Insights & Impact

The RFM and clustering approach empowers businesses to:
- Recognize **high-value and at-risk customers**.  
- **Optimize marketing spend** with tailored campaigns.  
- Improve **retention rates and lifetime value (LTV)**.  
- Support **data-driven decision-making** in customer relationship management.

---

## ⭐ Contribute & Connect

💡 If you found this repository useful, consider **starring ⭐ it** and connecting with us for collaboration and feedback!

