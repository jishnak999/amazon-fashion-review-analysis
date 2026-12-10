# Software Requirements Specification (SRS)

**Project:** Amazon E-commerce Product Performance and Customer Review Analysis
**Domain:** E-commerce – Product Performance and Customer Reviews
**Author:** Jishna K
**Date:** December 2026

---

## 1. Introduction

### 1.1 Purpose
This document describes the requirements of a data analytics project that analyses Amazon Fashion product reviews. It states what the analysis must do, which data it uses, and how its results are judged complete.

### 1.2 Scope
The project loads a sample of the Amazon Reviews 2023 Fashion data, cleans and merges the review and product tables, creates new features, handles outliers, explores the data with static and interactive charts, and reports insights and recommendations. All work is done in Python in a single Jupyter notebook. Sentiment analysis of the review text and prediction models are **out of scope**.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| EDA | Exploratory data analysis |
| IQR | Interquartile range (Q3 − Q1), used to find outliers |
| Capping | Replacing values above a limit with the limit, without removing rows |
| `parent_asin` | Product ID shared by the reviews and products files |
| Univariate / bivariate / multivariate | Analysis of one / two / three or more columns |

### 1.4 References
- Amazon Reviews 2023 dataset, McAuley Lab, UCSD: https://amazon-reviews-2023.github.io/

---

## 2. Overall Description

### 2.1 Product Perspective
The project is a stand-alone analysis notebook. It is not part of a larger system. Its output is a set of charts, tables and written insights, and a cleaned data file.

### 2.2 Problem Statement
Which products, product types and stores perform well or badly according to customer ratings, and which factors (price, review length, helpful votes, time) are related to those ratings?

### 2.3 Objectives
1. Understand the overall customer rating pattern and how it changes over time.
2. Find which product types, price bands and stores perform best and worst.
3. Check whether price, review length and helpful votes relate to ratings.
4. Find which products and stores have the highest and lowest ratings.
5. Give clear, data-backed recommendations.

### 2.4 Users
- **Analyst / reviewer**: reads the notebook to check the method and results.
- **Business stakeholder** (for example a marketplace category manager): uses the insights and recommendations.

### 2.5 Constraints
- The original files are too large for a standard PC, so a 2% random sample is used.
- The analysis uses Python only. Kaggle data is not used.
- The whole analysis is in one notebook that can run from top to bottom.

### 2.6 Assumptions and Dependencies
- The sample is random, so it reflects the overall pattern of the full data.
- Python 3.12 or newer is installed with pandas, NumPy, Matplotlib, Seaborn, Plotly and Jupyter.
- The sample CSV files are in the same folder as the notebook.

---

## 3. Data Requirements

### 3.1 Input Data

| File | Rows used | Description |
|---|---|---|
| `reviews_sample.csv` | 50,019 | Review rating, text, user, helpful votes, verified purchase, timestamp and product ID |
| `metadata_sample.csv` | 41,318 | Product title, store, price, average rating, number of ratings and product ID |

The original raw files are `Amazon_Fashion.jsonl.gz` (reviews) and `meta_Amazon_Fashion.jsonl.gz` (products).

### 3.2 Output Data
`fashion_reviews_cleaned.csv`: the cleaned and merged table with one row per review (49,955 rows), including the new feature columns.

### 3.3 Data Quality Issues to Handle

| Issue | Required handling |
|---|---|
| About 89% of product prices missing | Fill with the median, keep a `price_was_missing` flag, and use only real prices for price analysis |
| Duplicate reviews | Remove |
| Reviews with missing or blank text | Remove |
| Timestamp stored as a Unix number | Convert to a readable date |
| Empty lists, dictionaries and strings in product columns | Treat as missing values |
| Columns with no useful information | Drop |
| Missing store names and titles | Fill with "Unknown" and "Unknown product" |
| Very high prices and helpful votes | Cap using the IQR method, keep the original columns |

---

## 4. Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The notebook reads the review and product files in chunks and creates a repeatable 2% random sample. It skips this step when the sample files already exist. |
| FR-2 | The notebook shows the shape, data types, missing values, duplicates, date range and join match of both tables before cleaning. |
| FR-3 | The notebook cleans the reviews and products tables as listed in section 3.3. |
| FR-4 | The notebook merges the two tables on `parent_asin` with a many-to-one check and confirms that no review is lost. |
| FR-5 | The notebook creates the columns `review_year`, `word_count`, `rating_category` and `product_type`. |
| FR-6 | The notebook shows outlier charts (box plots) before handling, applies IQR capping to price and helpful votes, and shows the result after capping. |
| FR-7 | The notebook includes univariate analysis (for example rating, rating category, review length, price and product type). |
| FR-8 | The notebook includes bivariate analysis (for example average rating per year, reviews over time, price against rating). |
| FR-9 | The notebook includes multivariate analysis with a correlation heatmap, pivot tables and group-by summaries. |
| FR-10 | The notebook includes at least 10 visualisations of different types, including a time series. |
| FR-11 | The notebook includes interactive Plotly charts. |
| FR-12 | The notebook compares price bands, stores and individual products. |
| FR-13 | The notebook writes an observation under each chart in simple words. |
| FR-14 | The notebook gives at least five key insights, recommendations, limitations and a conclusion. |
| FR-15 | The notebook saves the cleaned table as `fashion_reviews_cleaned.csv`. |

---

## 5. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-1 **Reproducibility** | The random sample uses a fixed seed (`random_state=42`). The notebook runs from top to bottom (Restart & Run All) without errors. |
| NFR-2 **Performance** | The analysis runs on a standard PC by working on a sample and reading the large files in chunks. |
| NFR-3 **Readability** | Code is simple and commented. Each section has a short Markdown explanation. |
| NFR-4 **Data safety** | Original columns are kept when values are capped or filled. No data is permanently changed. |
| NFR-5 **Consistency** | Charts made with Matplotlib and Seaborn share one style (Seaborn white grid), and all charts have clear titles and axis labels. Figure sizes are chosen for each chart so it is easy to read. |
| NFR-6 **Accuracy** | Numbers written in the observations match the notebook output. |

---

## 6. External Interfaces

### 6.1 Software Interfaces
Python libraries: pandas, NumPy (data handling), Matplotlib and Seaborn (static charts), Plotly (interactive charts), `re` and `os` (standard library).

### 6.2 User Interface
Jupyter Notebook, where the user runs the cells in order and reads charts, tables and Markdown text.

---

## 7. Acceptance Criteria

| Area | Criterion |
|---|---|
| Problem and dataset | Problem statement, objectives, data source and description are given |
| Cleaning | All issues in section 3.3 are handled and explained |
| EDA | At least 10 visualisations covering univariate, bivariate and multivariate analysis, time series, group-by, pivot tables and correlation, with outlier charts shown before handling |
| Interactive charts | At least one interactive Plotly chart is included |
| Insights | At least five insights, written in the author's own words |
| Delivery | One notebook that runs from top to bottom, plus the raw data files and the cleaned data file |

---

## 8. Deliverables

1. `Amazon_Fashion_Review_Analysis.ipynb`: the full analysis
2. `reviews_sample.csv` and `metadata_sample.csv`: raw data used
3. `fashion_reviews_cleaned.csv`: cleaned and merged data
4. `README.md` and `SRS.md`: project documentation
