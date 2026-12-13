# Student-Performance-Exploratory-Data-Analysis
Exploratory Data Analysis (EDA) on the Student Performance dataset using Python, Pandas, Matplotlib, and Seaborn to analyze student grades, study habits, absences, and relationships between features through statistical analysis and visualizations.
# Student Performance – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Student Performance dataset using Python.

The main objective is to understand the dataset through statistical analysis and data visualizations. The analysis explores student grades, study time, absences, and relationships between different features to identify patterns, trends, and unusual observations.

## Dataset

- **Dataset Name:** Student Performance Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset ID:** 320
- **Dataset Link:** https://archive.ics.uci.edu/dataset/320/student+performance

The dataset contains information about students, including demographic details, family background, study habits, absences, and academic grades.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Google Colab

## Tasks Performed

### 1. Data Loading and Exploration
- Imported the required Python libraries.
- Loaded the Student Performance dataset.
- Displayed the first and last five rows.
- Checked dataset shape, column names, and data types.

### 2. Data Quality Checks
- Checked missing values.
- Identified duplicate records.
- Examined the dataset structure.
- Applied basic data cleaning operations.

### 3. Statistical Analysis
- Generated descriptive statistics.
- Calculated mean, median, mode, and standard deviation.
- Analyzed minimum and maximum values.
- Examined student grade distributions.

### 4. Data Visualization
- Created histograms to understand grade distributions.
- Used boxplots to identify potential outliers.
- Created pairplots to examine relationships between numerical features.
- Generated a correlation matrix and heatmap.

### 5. Pattern and Relationship Analysis
- Analyzed the relationship between first-period grades and final grades.
- Examined the relationship between study time and final grades.
- Explored the relationship between student absences and academic performance.
- Identified unusual observations using the IQR method.

### 6. Key Findings
- Examined how earlier grades relate to final grades.
- Compared average final grades across study-time categories.
- Investigated whether absences are associated with final grades.
- Used statistical summaries and visualizations to understand student performance patterns.

## Project Structure

```text
Student-Performance-Exploratory-Data-Analysis/
│
├── eda_analysis(1).ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries if necessary.
4. Run the notebook cells sequentially.
5. Explore the statistical results and visualizations.

Install the required libraries:

```python
!pip install pandas numpy matplotlib seaborn plotly ucimlrepo
```

## Learning Outcomes

- Learned how to perform Exploratory Data Analysis.
- Gained experience working with real-world datasets.
- Understood descriptive statistics.
- Learned to create histograms, boxplots, pairplots, and correlation heatmaps.
- Practiced identifying patterns, relationships, and anomalies in data.
- Improved Python data analysis and visualization skills.

## Conclusion

This project helped me understand how Exploratory Data Analysis is used to explore and interpret data before building machine learning models. Statistical analysis and visualizations provided useful insights into student academic performance and the relationships between different features.

---

**Project Type:** Data Analysis / Exploratory Data Analysis  
**Language:** Python
