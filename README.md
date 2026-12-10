# Amazon E-commerce Product Performance and Customer Review Analysis

A data analytics capstone project that studies customer reviews of Amazon Fashion products to find which products, product types and stores perform well or badly, and which factors (price, review length, helpful votes, time) are related to ratings.

**Domain:** E-commerce – Product Performance and Customer Reviews
**Author:** Jishna K
**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, Jupyter Notebook

---

## Problem Statement

An online fashion marketplace sells thousands of products, and customers leave reviews after buying them. The business wants to know which products perform well, which do not, and how customers rate them, so it can improve its catalogue, pricing and customer experience.

## Objectives

1. Understand the overall customer rating pattern and how it changes over time.
2. Find which product types, price bands and stores perform best and worst.
3. Check whether price, review length and helpful votes relate to ratings.
4. Find which products and stores have the highest and lowest ratings.
5. Give clear, data-backed recommendations.

## Dataset

- **Source:** [Amazon Reviews 2023 – Amazon Fashion category](https://amazon-reviews-2023.github.io/) (McAuley Lab, UCSD)
- **Raw files:** `Amazon_Fashion.jsonl.gz` (reviews, about 25 lakh rows) and `meta_Amazon_Fashion.jsonl.gz` (products, about 8 lakh rows). They share the column `parent_asin` (product ID).
- **Sample used:** The full files are too large for a standard PC, so a random 2% sample of the reviews was taken (`random_state=42`), and only the products matching those reviews were kept. This gave **50,019 reviews** and **41,318 products**.
- **Analysis table:** After cleaning and merging, **49,955 reviews** (one row per review). The reviews cover **2005 to August 2023**.

The two sample files are included in this repository. The original `.jsonl.gz` files are not included because of their size; download them from the source link above if you want to recreate the sample.

## Project Workflow

| Step | What was done |
|---|---|
| 1. Sampling | Read the large files in chunks, kept a random 2% of reviews and the matching products |
| 2. Data understanding | Checked columns, data types, missing values, duplicates and the date range |
| 3. Cleaning | Removed duplicate reviews and reviews with no text, cleaned HTML tags, converted the Unix timestamp to a date, dropped columns with no use, filled missing store names with "Unknown" |
| 4. Missing prices | About 89% of prices were missing. They were filled with the median, and a `price_was_missing` flag was kept so that price analysis uses only real prices |
| 5. Merging | Many-to-one merge of reviews and products on `parent_asin` (49,955 rows before and after, so no review was lost) |
| 6. Feature engineering | `review_year`, `word_count`, `rating_category` (1–2 Low, 3 Medium, 4–5 High) and `product_type` (created from keywords in the product title) |
| 7. Outlier handling | IQR method with capping (no rows removed): price limit 52.54 USD (679 rows capped) and helpful votes limit 6 (723 rows capped). Original columns are kept |
| 8. EDA | Univariate, bivariate and multivariate analysis, time series, groupby, pivot tables and correlation |
| 9. Interactive charts | Plotly bubble chart, treemap, line chart and bar charts with hover details |
| 10. Insights | Key insights, recommendations, limitations and conclusion |

## Key Findings

- **Ratings are mostly positive:** 57% of reviews are 5 stars and 71% are High (4–5 stars).
- **Average rating has slipped slightly:** it peaked at about 4.16 in 2015 and fell to about 3.75 in 2022.
- **Review activity peaked in 2019** (8,301 reviews in a year).
- **Product type matters a little:** Bags & Wallets has the best average rating (4.21), while Outerwear (3.74) and Swimwear (3.77) have the lowest.
- **Most product types were rated lower in recent years**, while Bags & Wallets stayed high.
- **Price has almost no relationship with ratings:** the correlation between price and product average rating is only 0.086, and the average rating changes only slightly across price bands (4.02 to 4.37).
- **Longer reviews tend to get more helpful votes** (correlation 0.33), but only about 20% of reviews get any helpful vote.
- **Reviews come from many different customers:** 99.3% of users wrote only one review (partly because the data is a 2% sample).

## Recommendations

- Review the listings (size guides, descriptions) of the lowest-rated product types: Outerwear, Swimwear, Bottoms and Dress.
- Promote product types with high ratings, such as Bags & Wallets, Eyewear and Accessories.
- Do not assume cheaper products are rated lower, because price shows almost no relationship with ratings.
- Keep monitoring the average rating, since it has declined since 2015.
- Highlight detailed, helpful reviews to help new customers.
- Improve the price information in the catalogue, because about 89% of product prices are missing.

## Limitations

- The analysis uses a 2% random sample of the full Amazon Fashion data.
- About 89% of product prices were missing and were filled with the median, so price analysis uses only the real prices.
- `product_type` is created from keywords in the product title. About 9.5% of reviews are "Other", and a few products may be in the wrong group.
- `rating_category` is based on star ratings only. The review text was not analysed (no sentiment analysis).
- 2023 is a partial year (up to August).
- Helpful votes and prices above the IQR limit were capped.
- Correlation does not show cause and effect.

## Repository Structure

```
├── Amazon_Fashion_Review_Analysis.ipynb   # Main notebook (full analysis)
├── reviews_sample.csv                     # 2% sample of the reviews (raw data used)
├── metadata_sample.csv                    # Matching products (raw data used)
├── fashion_reviews_cleaned.csv            # Cleaned and merged table
├── README.md                              # Project overview
└── SRS.md                                 # Software requirements specification
```

## How to Run

1. Install Python 3.12 or newer and the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
   ```
2. Keep `reviews_sample.csv` and `metadata_sample.csv` in the same folder as the notebook.
3. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook Amazon_Fashion_Review_Analysis.ipynb
   ```
4. Choose **Kernel → Restart & Run All**. The sampling step is skipped automatically because the sample files already exist.

To recreate the sample from the original data, place `Amazon_Fashion.jsonl.gz` and `meta_Amazon_Fashion.jsonl.gz` in the same folder and delete the two sample CSV files before running.

## Data Source

Amazon Reviews 2023, McAuley Lab, UCSD: https://amazon-reviews-2023.github.io/

## Future Work

Analyse the review text (for example sentiment or topic analysis) to find the reasons behind low ratings.
