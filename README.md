# Student Performance Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MapulaMokoma/student-performance-analysis/blob/main/StudentsPerformanceAnalysis.ipynb)

## Project Overview

This project explores Student Examination Performance using Python and Exploratory Data Analysis (EDA). The analysis investigates patterns across mathematics, reading, and writing scores and examines how academic outcomes vary by test preparation, gender, parental education level, race/ethnicity, and lunch type.

It demonstrates an end-to-end data analysis workflow—from data inspection and feature engineering to segmented group comparisons, visualization, correlation analysis, and observational interpretation.

## Objectives

- Inspect dataset structure, data types, and missing values.
- Engineer composite performance metrics (`total_score` and `average_score`).
- Compare average exam performance across demographic, socioeconomic, and preparation subgroups.
- Visualize score distributions, group differences, and subject relationships.
- Quantify correlations across mathematics, reading, and writing scores.

## Tools & Technologies

- **Language:** Python
- **Data Manipulation:** Pandas
- **Data Visualization:** Matplotlib, Seaborn
- **Environment & Version Control:** Google Colab / Jupyter Notebook, Git, GitHub

## Dataset

The dataset (`StudentsPerformance.csv`) contains **1,000 student records** with the following variables:

- **Demographic & Background:** `gender`, `race/ethnicity`, `parental level of education`
- **Socioeconomic & Preparation:** `lunch`, `test preparation course`
- **Exam Scores:** `math score`, `reading score`, `writing score`

**Engineered Features:**
- `total_score` — sum of mathematics, reading, and writing scores
- `average_score` — mean score across all three subjects

## Analytical Workflow

1. Data loading, structure inspection, and descriptive statistics
2. Missing-value and data-type verification
3. Feature engineering (`total_score` and `average_score`)
4. Segmented group comparisons using `groupby()` aggregations
5. Visual exploration using bar charts, scatter plots, and a correlation heatmap
6. Synthesis of key patterns and observational limitations

## Key Findings

### Test Preparation
Students who completed the test preparation course achieved an average score of **72.7**, compared with **65.0** among students who did not (**+7.6 points**).

### Gender
Female students recorded an overall average score of **69.6**, compared with **65.8** for male students (**+3.7 points**).

### Parental Education
Average performance increased alongside parental education levels, with students whose parents held a master's degree averaging **73.6** compared with **63.1** for students whose parents completed high school (**+10.5 points**).

### Race/Ethnicity
Average scores varied across groups, with Group E recording the highest average at **72.8** and Group A recording the lowest at **63.0**. These differences are descriptive and should not be interpreted as evidence that race/ethnicity causes differences in academic performance.

### Lunch Type
Students receiving a standard lunch recorded an average score of **70.8**, compared with **62.2** among students receiving free or reduced lunch (**+8.6 points**).

### Correlation Analysis

| Subject Pair | Correlation (*r*) |
| :--- | :---: |
| **Reading & Writing** | **0.95** |
| **Mathematics & Reading** | **0.82** |
| **Mathematics & Writing** | **0.80** |

The strongest relationship was observed between **reading and writing scores** (*r* = 0.95), indicating that strong performance in one literacy area closely aligns with the other.

## Key Takeaways & Limitations

- Academic performance in this dataset is strongly associated with test preparation, socioeconomic indicators (such as lunch type), and parental education level.
- Because the dataset is **observational**, these findings reflect statistical associations rather than direct cause-and-effect relationships.

## How to Run the Project

1. **Run directly in your browser:** Click the **Open In Colab** badge at the top of this page.
2. **Run locally:**

```bash
git clone https://github.com/MapulaMokoma/student-performance-analysis.git
cd student-performance-analysis
pip install pandas matplotlib seaborn jupyter
jupyter notebook StudentsPerformanceAnalysis.ipynb
```

## Author

**Mapula Mokoma** - Data Science Portfolio Project

