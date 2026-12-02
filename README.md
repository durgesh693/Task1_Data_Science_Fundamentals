
# Sample Superstore Data Analysis

A Python-based Data Science project focused on inspecting, cleaning, exploring, and statistically analyzing retail sales data using the Sample Superstore dataset.

## Project Overview

This project demonstrates the fundamental stages of a Data Science workflow through a retail sales dataset. It uses Python and its data analysis libraries to understand sales patterns, examine data quality, calculate statistical measures, and organize analytical results.

This project was developed as part of the **Yuva Intern – Data Science Fundamentals Assessment**.

## Objectives

- Understand the Data Science lifecycle and its industry applications.
- Inspect and clean a retail sales dataset.
- Perform Exploratory Data Analysis (EDA).
- Apply descriptive statistical techniques.
- Understand Python data types and data structures.
- Practice conditions, loops, functions, and file handling.
- Follow basic Data Science project organization and documentation practices.

## Dataset

- **Dataset:** Sample Superstore
- **Source:** Kaggle
- **Records:** 9,800
- **Columns:** 18

The dataset contains information about:

- Orders and order dates
- Shipping dates and shipping modes
- Customer details and segments
- Product categories and sub-categories
- Cities, states, and regions
- Sales values

## Project Structure

```text
Superstore-Data-Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│       ├── superstore_cleaned.csv
│       └── category_sales_summary.csv
│
├── notebooks/
│   ├── 01_data_inspection_and_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_statistical_analysis.ipynb
│   └── 04_python_fundamentals_and_data_types.ipynb
│
├── src/
│   └── __init__.py
│
├── outputs/
│   └── figures/
│
├── reports/
│
├── README.md
└── requirements.txt
```

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis |
| VS Code | Development environment |
| Git and GitHub | Version control |

## Project Workflow

### Notebook 01 – Data Inspection and Cleaning

- Loaded the original CSV dataset.
- Inspected dataset shape, columns, and data types.
- Checked missing values and duplicate records.
- Handled date columns.
- Exported the cleaned dataset.

**Output:** `superstore_cleaned.csv`

### Notebook 02 – Exploratory Data Analysis

- Explored the dataset using Pandas.
- Examined sales patterns across product categories and geographical regions.
- Used data summaries and visualizations to understand the dataset.

### Notebook 03 – Statistical Analysis

- Calculated mean, median, mode, variance, and standard deviation.
- Examined sales distribution using histograms and boxplots.
- Applied the Interquartile Range (IQR) method to identify potential outliers.
- Analyzed the relationship between sales and shipping duration.

### Notebook 04 – Python Fundamentals and Data Types

- Practiced variables and built-in data types.
- Worked with lists, tuples, dictionaries, and sets.
- Implemented conditional statements and loops.
- Created reusable Python functions.
- Practiced CSV reading and writing operations.

**Output:** `category_sales_summary.csv`

## Key Findings

The following results were obtained from the cleaned dataset containing 9,800 records.

| Metric | Result |
|---|---:|
| Total Records | 9,800 |
| Total Columns | 18 |
| Average Sales | 230.77 |
| Median Sales | 54.49 |
| Standard Deviation | 626.65 |
| Sales Skewness | 12.98 |
| Potential Outliers | 1,145 |
| Potential Outlier Percentage | 11.68% |
| Average Shipping Duration | 3.96 days |

### Category-wise Sales

| Category | Total Sales |
|---|---:|
| Technology | 827,455.87 |
| Furniture | 728,658.58 |
| Office Supplies | 705,422.33 |

### Observations

- Technology recorded the highest total sales among the three categories.
- The sales distribution is highly right-skewed.
- The IQR method identified 1,145 potential outliers.
- Potential outliers were not automatically removed because they may represent genuine high-value transactions.
- The correlation between sales and shipping duration was approximately -0.0057, indicating almost no linear relationship.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Superstore-Data-Analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Add the Dataset

Download the Sample Superstore dataset from Kaggle and place the original CSV file inside:

```text
data/raw/
```

Use the filename:

```text
Sample - Superstore.csv
```

### 7. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks in numerical order, starting with Notebook 01.

## Requirements

The project uses the following Python libraries:

```text
pandas
numpy
matplotlib
jupyter
notebook
```

## Limitations and Future Improvements

- Build an interactive sales dashboard using Power BI or Streamlit.
- Perform customer segmentation and sales forecasting as separate analytical extensions.
- Improve automated data validation and reporting.
- Explore machine learning techniques for future predictive analysis.
- Validate all exploratory analysis outputs against the final cleaned dataset before publication.

## Conclusion

This project provided practical experience with the fundamental Data Science workflow, including data inspection, cleaning, exploratory analysis, statistical techniques, Python programming, and file handling.

It demonstrates how Python and statistical analysis can transform raw retail data into structured information and meaningful business insights.

## Author

** durgesh maurya**

- GitHub: YOUR_GITHUB_PROFILE_URL
- Project: Sample Superstore Data Analysis

---

*Developed as part of the Yuva Intern – Data Science Fundamentals Assessment.*
