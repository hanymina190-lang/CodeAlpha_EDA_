# 📊 Exploratory Data Analysis (EDA) – CodeAlpha Internship

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a dataset containing 1,000 books collected from Books to Scrape.

The main objective is to explore the dataset, understand patterns, analyze book prices and ratings, detect outliers, and investigate the relationship between price and rating.

## 🛠️ Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## 📂 Project Structure

```text
CodeAlpha_EDA/
│
├── CodeAlpha_EDA.ipynb
├── CodeAlpha_Books_Dataset.csv
├── README.md
│
├── rating_distribution.png
├── price_distribution.png
├── price_vs_rating.png
└── price_outliers.png
```

## 🔍 Analysis Performed

### 1. Data Understanding
- Dataset structure and dimensions.
- Data types and statistical summary.
- Missing values and duplicate records.

### 2. Statistical Analysis
- Rating distribution and percentages.
- Top 10 most expensive books.
- Top 10 cheapest books.
- Average price by rating.
- Book availability analysis.

### 3. Data Visualization
- Book rating distribution.
- Book price distribution.
- Price vs. rating comparison.
- Outlier detection using boxplots.

### 4. Outlier Detection

The Interquartile Range (IQR) method was used to identify potential outliers in book prices.

**Result:** No outliers were detected.

### 5. Hypothesis Testing

Spearman correlation was used to investigate the relationship between book prices and ratings.

- Spearman Correlation: 0.0292
- P-value: 0.3560
- Significance Level: 0.05

**Conclusion:** There is insufficient statistical evidence of a significant monotonic relationship between book price and rating.

## 📈 Key Findings

| Metric | Result |
|---|---|
| Total Books | 1,000 |
| Number of Features | 4 |
| Missing Values | 0 |
| Average Price | £35.07 |
| Average Rating | 2.92 / 5 |
| Most Common Rating | 1 Star |
| Highest Price | £59.99 |
| Lowest Price | £10.00 |
| Detected Outliers | 0 |
| Spearman Correlation | 0.0292 |
| P-value | 0.3560 |

## 📊 Visualizations

### Rating Distribution
![Rating Distribution](rating_distribution.png)

### Price Distribution
![Price Distribution](price_distribution.png)

### Price vs Rating
![Price vs Rating](price_vs_rating.png)

### Outlier Detection
![Price Outliers](price_outliers.png)

## 💡 Overall Conclusion

The analysis showed that book prices and ratings have a very weak positive correlation, with no statistically significant monotonic relationship.

The project provided practical experience in data cleaning, exploratory analysis, statistical testing, outlier detection, and data visualization using Python.

## 👨‍💻 Internship
