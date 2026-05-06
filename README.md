# E-Commerce Customer Segmentation using K-Means Clustering

## Overview

This project applies K-Means clustering to segment e-commerce customers based on their purchasing behaviour. The goal is to identify distinct customer groups that can be targeted with tailored marketing and retention strategies.

---

## Dataset

**File:** `Ecommerce_KMeans_Assignment_Data.csv`  
**Records:** 250 customers

| Feature | Description |
|---|---|
| `Customer_ID` | Unique customer identifier |
| `Annual_Spend` | Total spend in a year (in currency units) |
| `Num_Orders` | Number of orders placed |
| `Avg_Basket_Value` | Average value per order |
| `Days_Since_Last_Purchase` | Recency of customer activity |
| `Discount_Usage_Percent` | Percentage of orders where a discount was used |
| `Returns_Percent` | Percentage of orders returned |

---

## Notebook

**File:** `Kmeans.ipynb`

### Steps Covered

1. **Data Loading & Inspection** — Load the CSV and check for missing/null values.
2. **Exploratory Data Analysis** — Box plots for all numeric features to understand distribution and detect outliers.
3. **Distance Metrics** — Manual computation of Manhattan and Euclidean distances between two sample customers, with a discussion on why scale affects Euclidean distance more heavily.
4. **Unscaled K-Means (k=3)** — Initial clustering without standardisation. Cluster centroids are computed and reviewed.
5. **Feature Scaling** — StandardScaler is applied to normalise all features before clustering.
6. **Scaled K-Means (k=3)** — K-Means re-run on scaled data. Cluster assignments are compared with the unscaled run via a cross-tabulation.
7. **Elbow Method** — Inertia is computed for k = 2 through 5 to determine the optimal number of clusters. K=3 is selected based on the largest drop in inertia.
8. **PCA Visualisation** — PCA reduces the scaled features to 2 components for a 2D scatter plot of the final cluster assignments.
9. **Final Clustering & Interpretation** — Final clusters are summarised by their mean feature values per segment.

---

## Cluster Summary (Scaled, k=3)

| Cluster | Label | Annual Spend | Days Since Last Purchase | Discount Usage | Return Rate | Key Trait |
|---|---|---|---|---|---|---|
| 0 | **Best Customers** | ~72k | ~82 days | 36.7% | 12.5% | Active, loyal, not deal-dependent |
| 1 | **Risky Customers** | ~89k | ~230 days | 42.4% | 17.8% | High spenders gone inactive |
| 2 | **Worst Customers** | ~65k | ~260 days | 45.4% | 8.0% | Deal-driven, nearly dormant |

### Recommended Actions

- **Cluster 0 (Best):** Introduce a loyalty programme with non-discount perks (early access, reward points) to deepen brand attachment and prevent churn.
- **Cluster 1 (Risky):** Run a targeted win-back campaign with personalised outreach. Investigate the high return rate — likely driven by product-expectation mismatch.
- **Cluster 2 (Worst):** Avoid over-investing in heavy discounting. Test whether price-independent communication can re-engage them; if not, deprioritise.

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## How to Run

1. Place `Ecommerce_KMeans_Assignment_Data.csv` in the same directory as the notebook (or update the file path inside the notebook).
2. Open `Kmeans.ipynb` in Jupyter Notebook or Google Colab.
3. Run all cells in order.

---

## Key Takeaways

- **Scaling matters.** Without standardisation, high-magnitude features like `Annual_Spend` dominate the distance calculation and distort cluster formation. Scaling produces more balanced, behaviour-based segments.
- **K=3 is optimal** for this dataset. The elbow analysis shows the steepest inertia drop between k=2 and k=3, with diminishing returns beyond that.
- **Recency and discount dependency** are the strongest differentiators between segments, not just spend alone.
