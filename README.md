# Amazon Sales Data Analysis

Exploratory analysis of 1,464 Amazon India products covering pricing structure, discount patterns, customer ratings, and category engagement.

---

## Key Results

| Metric | Value |
|---|---|
| Products analyzed | 1,464 |
| Average discounted price | ₹3,126 (median ₹799) |
| Average actual price | ₹5,447 (median ₹1,650) |
| Average discount | 47.7% (median 50%) |
| Max discount observed | 94% |
| Average rating | 4.10 / 5.00 |
| Price correlation (actual × discounted) | 0.96 |
| Outliers in discounted price | 217 products |
| Top category by total ratings | Headphones & Earbuds — 4,204,939 ratings |

---

## Highlights

- **Discounted and actual prices move almost in lockstep (r = 0.96):** the discount amount scales with the original price, so expensive products still cost more after discount — relative savings do not level the playing field.
- **Half of all products are discounted 50% or more**, with discounts ranging from 32% (25th percentile) to 63% (75th percentile); a small slice reaches 94%, suggesting aggressive clearance or promotional pricing on select SKUs.
- **Price does not drive ratings (r = 0.12):** consumers rate cheap and expensive products almost identically, which means quality perception is driven by factors outside of price, such as product description accuracy and post-purchase experience.
- **Higher-priced products carry lower discount percentages (r = −0.24):** premium items are positioned on perceived value, not promotional depth — discounting them heavily could signal lower quality.
- **Rating counts are extremely skewed** — mean is 18,289 but median is only 5,179 — meaning a handful of products absorb the vast majority of reviews while most receive limited visibility.
- **Electronics dominates consumer engagement:** the top four categories by total ratings are all electronics subcategories, led by Headphones (4.2M ratings), USB Accessories (3.6M), Smartphones (2.5M), and TV Accessories (1.9M).

---

## Notebook Structure

| Section | Description |
|---|---|
| Input | Dataset download from Kaggle and initial load into a DataFrame |
| Data Preparation | Null value inspection; `rating_count` converted to numeric and null rows filled with median |
| Data Cleaning | Currency symbols and formatting removed from price columns; types converted to float; one row with null rating dropped |
| EDA | Distributions of discounted price, actual price, discount percentage, rating, and rating count; scatter plot of rating vs. price; total ratings aggregated by category |
| Outlier Detection and Handling | IQR-based outlier identification for `discounted_price` (217) and `actual_price` (213); scatter plots with bounds |
| Correlation Analysis | Label encoding of `category`; heatmap of the full correlation matrix |
| Key Insights | Summary of the five main analytical findings |

---

## Stack

`pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn`

---

## How to Run

1. Open a new Kaggle notebook and attach the dataset **Amazon Sales Dataset** by karkavelrajaj.
2. Confirm the CSV path is `/kaggle/working/amazon.csv` after extraction (the notebook handles the unzip automatically).
3. Run all cells in order — no additional configuration is required.
4. The Kaggle environment already includes all required libraries; no `pip install` steps are needed.

---

## Data Source

[https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset)
