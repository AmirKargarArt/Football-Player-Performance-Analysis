
# ⚽ Football Player Performance Analysis

### End-to-End Data Analytics | Machine Learning | Business Intelligence

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

## Project Overview

This end-to-end football analytics project investigates the relationship between individual player performance, match context, and player ratings through data quality assessment, exploratory data analysis, statistical analysis, machine learning, and interactive business intelligence dashboards.

Developed as the final capstone project of my Data Analysis Bootcamp, this project demonstrates a structured analytical workflow that transforms raw data into meaningful insights and actionable recommendations.

![Dashboard Overview](images/dashboard-01.png)

---

## Project Objectives

- Assess data quality and identify inconsistencies.
- Understand the key factors associated with player ratings.
- Evaluate individual performance within different match contexts.
- Develop and compare machine learning regression models.
- Identify model limitations through error analysis.
- Communicate analytical findings through interactive Power BI dashboards.

## Dataset Overview

| Metric | Value |
|---|---:|
| Total Records | 173,587 |
| Total Columns | 63 |
| Average Player Rating | 6.78 |
| Power BI Dashboard Pages | 6 |
| Machine Learning Models | 2 + Baseline |

The dataset contains football player performance statistics, match information, team-level indicators, and player ratings.

For additional information, see the [Dataset Documentation](data/README.md).

---

## Analytical Workflow

1. Data Understanding
2. Data Quality Assessment
3. Missing Value Analysis
4. Data Validation
5. Safe Data Cleaning
6. Exploratory Data Analysis (EDA)
7. Statistical Analysis
8. Machine Learning
9. Model Evaluation and Diagnostics
10. Data Visualization and Recommendations

## Data Quality & Validation

Data reliability was treated as a fundamental requirement throughout the analytical process.

The project investigates:

- Missing values
- Duplicate records
- Outliers
- Logical inconsistencies
- Invalid or inconsistent identifiers
- Data integrity issues

The original dataset was preserved, and suspicious observations were not automatically removed without analytical justification.

---

## Key Analytical Insights

### Match Outcome

Average player ratings varied across match outcomes.

| Match Result | Average Rating |
|---|---:|
| Win | 7.18 |
| Draw | 6.80 |
| Loss | 6.38 |

The difference between winning and losing teams suggests a meaningful association between team performance and individual player ratings.

### Home vs. Away Performance

Home players achieved an average rating of 6.85, compared with 6.71 for away players.

The observed difference was relatively small in practical terms.

### Player Role

Goalkeepers and outfield players had similar average ratings, but goalkeeper ratings showed greater variability.

This highlights the importance of position-specific performance evaluation.

### Performance Indicators

Goals, goal difference, touches, chances created, and playing time were positively associated with player ratings.

These relationships should be interpreted as associations rather than evidence of causation.

---

## Machine Learning

The machine learning component focuses on post-match player rating estimation using regression techniques.

### Models

- Dummy Regressor — Baseline
- Ridge Regression
- Histogram-Based Gradient Boosting Regressor

A temporal training, validation, and testing strategy was used to evaluate model performance.

Histogram-Based Gradient Boosting was selected as the final model based on validation performance.

### Final Test Results

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 0.188 |
| Root Mean Squared Error (RMSE) | 0.295 |
| R² Score | 0.861 |

The model explains approximately 86.1% of the variance in player ratings on the test set.

### Model Diagnostics

Model performance was further investigated through:

- Actual vs. Predicted Analysis
- Residual Distribution
- Residual Analysis
- Position-Based Error Analysis
- Permutation Feature Importance

The evaluation identified higher prediction errors for goalkeepers and players with extreme ratings.

---

## Power BI Dashboard

The project includes six interactive Power BI report pages designed to communicate analytical findings and support football performance evaluation.

### Dashboard 01

![Dashboard 01](images/dashboard-01.png)

### Dashboard 02

![Dashboard 02](images/dashboard-02.png)

### Dashboard 03

![Dashboard 03](images/dashboard-03.png)

### Dashboard 04

![Dashboard 04](images/dashboard-04.png)

### Dashboard 05

![Dashboard 05](images/dashboard-05.png)

### Dashboard 06

![Dashboard 06](images/dashboard-06.png)

[Download the Power BI Report](power-bi/AmirKargar_Football_Project.pbix)

---

## Tools & Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Statistical Analysis | SciPy |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Business Intelligence | Power BI |
| Development Environment | Jupyter Notebook |
| Version Control | GitHub |

## Repository Structure

    Football-Player-Performance-Analysis/
    ├── data/
    │   └── README.md
    ├── images/
    │   └── Dashboard preview images
    ├── notebooks/
    │   └── AmirKargar_Football_Project.ipynb
    ├── power-bi/
    │   └── AmirKargar_Football_Project.pbix
    ├── requirements.txt
    ├── .gitignore
    └── README.md

---

## Getting Started

Clone the repository:

    git clone https://github.com/AmirKargarArt/Football-Player-Performance-Analysis.git

Navigate to the project directory:

    cd Football-Player-Performance-Analysis

Install the required dependencies:

    pip install -r requirements.txt

Launch Jupyter Notebook:

    jupyter notebook

Open the analytical notebook:

[Football Analysis Notebook](notebooks/AmirKargar_Football_Project.ipynb)

To reproduce the full analysis, place the original dataset, `football_player_rating_dataset.csv`, inside the `data` directory.

The original CSV is not currently included in this repository.

---

## Limitations

- Prediction errors are higher for goalkeepers.
- Extreme player ratings are more difficult to estimate accurately.
- Some missing values cannot be interpreted without additional source documentation.
- The model is designed for post-match rating estimation, not pre-match forecasting.
- Full reproducibility requires access to the original dataset.

## Recommendations

- Develop position-specific evaluation models.
- Evaluate goalkeeper performance separately.
- Investigate data quality issues with the original data provider.
- Improve model performance for extreme player ratings.
- Combine individual performance indicators with match context when evaluating players.

---

## Conclusion

This project demonstrates how data quality assessment, statistical reasoning, machine learning, and business intelligence can be combined into a comprehensive analytical workflow.

The findings suggest that football player ratings are associated with both individual performance and broader match context.

The project emphasizes not only predictive performance but also data reliability, model interpretability, analytical limitations, and effective communication of results.

---

## Author

**Amir Kargar**

Data Analyst | Python | SQL | Excel | Power BI | Machine Learning

Passionate about data quality, analytical problem-solving, business intelligence, and data-driven decision-making.

[GitHub Profile](https://github.com/AmirKargarArt)
