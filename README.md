# zomato-restaurant-data-analysis
Exploratory Data Analysis of Zomato restaurant data using Python, Pandas, NumPy, Matplotlib, and Seaborn to uncover insights into restaurant ratings, cuisines, locations, pricing, and customer preferences.


# 🍽️ Zomato Restaurant Data Analysis

## 📌 Project Overview

This project explores Zomato restaurant data through **Exploratory Data Analysis (EDA)** using Python. The goal is to understand restaurant ratings, pricing patterns, cuisine preferences, restaurant locations, and customer ordering behavior.

The analysis includes data inspection, cleaning, feature engineering, statistical summaries, and visualizations to identify patterns and extract meaningful business insights.

## 🎯 Objectives

- Analyze the distribution of restaurant ratings.
- Explore restaurant locations and popular restaurant types.
- Identify the most common cuisines.
- Examine online ordering and table booking availability.
- Analyze restaurant pricing and cost categories.
- Identify highly rated restaurants using a minimum vote threshold.
- Explore correlations between ratings, votes, and cost for two.
- Summarize key findings through visualizations.

## 🛠️ Technologies Used

- **Python** — Core programming language
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **Jupyter Notebook / Google Colab** — Interactive analysis

## 📂 Project Structure

```text
zomato-restaurant-data-analysis/
│
├── Zomato_Analysis.ipynb
└── README.md
```

## 🔍 Project Workflow

### 1. Data Loading and Exploration
- Loaded the Zomato dataset into a Pandas DataFrame.
- Examined the first and last records.
- Reviewed dataset structure, data types, and statistical summaries.
- Investigated missing values and duplicate records.

### 2. Data Cleaning
- Converted the restaurant rating column into a numeric format.
- Removed the unnecessary index column.
- Inspected data quality and column types.

### 3. Feature Engineering
Created two additional features to simplify analysis:

- **Rating Category:** Excellent, Very Good, Good, Average, and Poor.
- **Cost Category:** Budget, Moderate, Premium, and Luxury.

### 4. Exploratory Data Analysis
Analyzed restaurant data across several dimensions:

- Rating distributions and rating categories.
- Online ordering and table booking availability.
- Restaurant distribution by location.
- Restaurant types and average ratings.
- Popular cuisines and cuisine ratings.
- Cost-for-two distribution and cost categories.
- Top-rated restaurants with a minimum of 100 votes.
- Correlations among ratings, votes, and cost for two.

### 5. Data Visualization
Used Matplotlib and Seaborn to create histograms, box plots, bar charts, pie charts, and a correlation heatmap.

A combined summary dashboard was also created to bring multiple analytical views together.

## 📊 Key Findings

According to the notebook's final summary:

| Metric | Finding |
|---|---:|
| Restaurant records | 15,127 |
| Average restaurant rating | 3.71 |
| Average cost for two | ₹515 |
| Online ordering adoption | 75.8% |
| Table booking adoption | 12.2% |

Additional findings documented in the notebook:

- Quick Bites is the most common restaurant type.
- South Bangalore is identified as a major restaurant hub.
- Byg Brewski Brewing Company is highlighted among the highest-rated and most-voted restaurants.
- Moderate pricing represents the largest cost category.

*These figures reflect the notebook's reported results and have not been independently revalidated.*

## 💡 Business Insights

- Restaurant ratings can be compared across restaurant types, locations, and service options.
- Online ordering and table booking patterns help describe how restaurants offer their services.
- Cost categories make it easier to compare budget-friendly and premium dining options.
- Cuisine and location analysis can help identify areas of restaurant concentration and popular food choices.
- Correlation analysis helps investigate relationships among ratings, votes, and cost.

These are exploratory observations; they do not, by themselves, establish causation.

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/zomato-restaurant-data-analysis.git
   ```

2. Navigate to the project folder:

   ```bash
   cd zomato-restaurant-data-analysis
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Open the notebook:

   ```bash
   jupyter notebook Zomato_Analysis.ipynb
   ```

5. Run the cells sequentially.

**Note:** The notebook loads the dataset from a GitHub-hosted CSV URL. Ensure you have an internet connection, or update the data-loading cell if you use a local dataset.

## 📚 What I Learned

- Data inspection and quality assessment using Pandas.
- Data type conversion and data cleaning.
- Feature engineering using custom functions.
- Grouping, aggregation, and statistical analysis.
- Data visualization using Matplotlib and Seaborn.
- Exploratory analysis and communicating business insights.

## 👨‍💻 Author

**Abdul Rafiq Khan**

This project is part of my data analytics learning journey, focused on developing practical skills in Python, data analysis, and visualization.
