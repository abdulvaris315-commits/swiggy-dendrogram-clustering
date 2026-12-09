<div align="center">
  <h1>🍔 Swiggy Customer Segmentation (Dendrogram & K-Means)</h1>
  <p><b>Unsupervised food delivery customer segmentation using Ward hierarchical clustering, K-Means, and silhouette score validation.</b></p>
</div>

---

### 📌 Overview
Segments 200 food delivery customers across four behavioral personas—Occasional Budget Hunters, Frequent Premium Spenders, Midnight Cravers, and Regular Mainstream Users—using standardized order frequency, average order value, late-night ordering, and discount usage.

### ✨ Key Features
- **Feature Standardization:** Scales behavioral metrics (`Orders_Per_Month`, `Avg_Order_Value`, `Late_Night_Orders`, `Discount_Usage_Pct`) with `StandardScaler`.
- **Ward Hierarchical Clustering:** Visualizes cluster merge structure via a dendrogram and cuts into 4 clusters.
- **K-Means & Cluster Comparison:** Fits a 4-cluster K-Means model, compares assignments against hierarchical clustering via cross-tabulation, and evaluates cluster separation using silhouette scores.

### 🚀 Run Locally
```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```
