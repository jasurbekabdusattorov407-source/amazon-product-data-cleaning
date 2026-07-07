Amazon Product Data Cleaning & EDA

I built this project to clean a large, messy Amazon product dataset and explore patterns in product listings, categories, and product length before any further NLP or modeling work.

Tool: Python (Pandas, NumPy, Seaborn, Matplotlib, Plotly Express)


What's inside

Main dataset contains 2,249,698 products with 6 original columns: PRODUCT_ID, TITLE, BULLET_POINTS, DESCRIPTION, PRODUCT_TYPE_ID, PRODUCT_LENGTH. Sourced from Kaggle (piyushjain16/amazon-product-data).

Cleaning steps performed

Missing values: DESCRIPTION (51.45% missing) and BULLET_POINTS (37.22% missing) were filled with placeholder text and flagged with has_description / has_bullet_points columns. 13 rows missing TITLE were dropped.

Duplicates: checked both PRODUCT_ID and full-row duplicates. None found.

Data types: verified all columns had correct types (int64, float64, object, bool). No conversions needed.

Outliers: PRODUCT_LENGTH had a maximum of 1,885,801,000 before cleaning, an impossible value caused by data entry errors. Rows above the 99.9th percentile (72,000) were flagged and removed, cutting 2,219 broken rows.

Text cleaning: BULLET_POINTS brackets were stripped and split into a real list, with a NUM_BULLET_POINTS feature added. TITLE and DESCRIPTION were lowercased, stripped of stray symbols, and standardized for NLP use.

Impact of outlier removal

Mean PRODUCT_LENGTH before cleaning: 4,071
Mean PRODUCT_LENGTH after cleaning: 1,141
Median PRODUCT_LENGTH (unchanged): about 661
Max PRODUCT_LENGTH before cleaning: 1,885,801,000
Max PRODUCT_LENGTH after cleaning: 72,000

Exploratory Data Analysis (EDA)

Histogram: plotted the distribution of PRODUCT_LENGTH to check its overall shape. Confirmed a right-skewed distribution, most products are short, with a small number of much longer products trailing off toward the max. Also confirmed the outlier cleanup worked, since the range now tops out around 72,000 instead of billions.

Horizontal bar chart: plotted the top 15 PRODUCT_TYPE_ID categories by product count. Shows which categories dominate the dataset and where most of the 2.2 million+ products actually concentrate.

Boxplot: compared PRODUCT_LENGTH across the top 5 categories side by side. Shows whether product size differs meaningfully between categories, and highlights the spread and remaining outliers within each group.

Stacked bar chart: compared has_description against has_bullet_points to see whether listings that are missing one field also tend to be missing the other. Useful for spotting patterns in listing completeness across sellers.

Key metrics

Total products analyzed: 2,247,466 (after cleaning)
Original missing data: over half of rows missing DESCRIPTION, over a third missing BULLET_POINTS
Rows removed as broken outliers: 2,219
Distribution shape: right-skewed, most products have small lengths, a few are very large

Quick takeaways

Data was reliable for IDs and categories, but PRODUCT_LENGTH needed serious outlier cleanup due to entry errors.
Missing DESCRIPTION and BULLET_POINTS were common enough that flagging (not just filling) was necessary to preserve information.
Product length follows a right-skewed distribution, typical for real-world product data.
Text fields required standard NLP preprocessing (lowercasing, symbol removal, whitespace cleanup) before further analysis.

What I learned

Raw data at this scale (2.2 million+ rows) can contain extreme, physically impossible values that silently distort basic statistics like the mean. Percentile-based outlier detection was more reliable here than fixed thresholds, since it adapted to the actual distribution of the data rather than an arbitrary guess.

I also learned that missing data should be flagged before it is filled. Filling gaps with placeholder text is useful for readability, but without a flag column, the fact that data was ever missing is lost, along with any pattern that missingness might reveal (for example, whether incomplete listings tend to be incomplete across multiple fields at once).

How to run this

1. Open the notebook in Google Colab or Jupyter
2. Run all cells from top to bottom
3. The dataset downloads automatically via kagglehub using the handle piyushjain16/amazon-product-data

Connect with me

LinkedIn: https://www.linkedin.com/in/jasurbek-abdusattorov-46a39439b
GitHub: https://github.com/jasurbekabdusattorov407-source
