# Customer Personality Segmentation

Unsupervised learning project that segments a retail company's customer base into actionable groups, enabling targeted marketing, retention and product strategies.

> Project completed as part of the **MIT IDSS — AI and Data Science** professional certificate program.

## Problem

A retail company with a fast-growing customer base wants to move from one-size-fits-all marketing to segment-specific strategy. The goal is to group customers by demographics, purchasing behaviour and campaign responsiveness, then translate each segment into a business recommendation.

## Data

- Customer-level records: demographics (income, age, household), spending across product categories, purchase channels (web / catalog / store), and marketing campaign responses.
- Tab-separated source file.
- *Derived from the public "Customer Personality Analysis" dataset. See [`data/README.md`](data/README.md).*

## Approach

- Data cleaning (missing values, feature engineering on dates/age/total spend) and **feature scaling** with `StandardScaler`.
- Exploratory data analysis: univariate distributions and bivariate/correlation analysis.
- **K-Means clustering**, with the number of clusters chosen via the **elbow method** (`KElbowVisualizer`) and validated with **silhouette analysis**.
- Profiling and business interpretation of each resulting segment.

## Results

- Segmented customers into **4 interpretable clusters**, e.g.:
  - **High-value customers** — high income, strong spend, high campaign responsiveness → retention, loyalty and upsell/cross-sell.
  - **High-potential customers** — strong purchasing power, lower current engagement → re-engagement campaigns.
  - Plus budget-conscious and low-engagement segments with tailored recommendations.
- Each segment was mapped to a concrete marketing action, turning the clustering into a decision tool rather than just a model.

## Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` (KMeans, StandardScaler, silhouette_score) · `yellowbrick` · `scipy` · `matplotlib` · `seaborn`

## Run it

```bash
pip install -r requirements.txt
# place the dataset in data/ then:
jupyter notebook customer_segmentation.ipynb
```
