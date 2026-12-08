# Student Performance: Statistical Analysis and Linear Regression

![Student Performance Banner](assets/student_performance_banner.png)

An exploratory data science project investigating relationships between student habits and exam performance using a synthetic student-level dataset.

An exploratory data science project investigating relationships between student habits and exam performance using a synthetic student-level dataset.

## Research question

Which student habits and characteristics are associated with higher exam scores, and by how much?

## Highlights

- **630,000** student observations analyzed.
- **Study hours and exam score:** Pearson correlation of **0.7623**.
- **Simple linear regression:** study-hours slope of approximately **6.11** score points per additional hour; in-sample **R² = 0.5811**.
- **Multiple linear regression:** study hours, class attendance, and sleep duration; in-sample **R² ≈ 0.6845**.
- **Hypothesis tests:** Welch's t-tests, one-way ANOVA, chi-square tests, 95% confidence intervals, and effect sizes.

These findings describe **associations, not causal effects**. The dataset is synthetic and the regression metrics are measured on the fitting data, not a held-out test set.

## Tools

Python, pandas, NumPy, Matplotlib, SciPy, statsmodels (Wilson confidence interval), scikit-learn (`LinearRegression`), and Jupyter Notebook.

## Repository contents

```text
student-performance-analysis/
├── student_performance_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Data

Source: Kaggle, [Predicting Student Test Scores](https://www.kaggle.com/competitions/playground-series-s6e1).

Download the competition's `train.csv` separately and place it in the same directory as the notebook before running it. The data file is not included in this repository. Check the dataset/competition terms before redistributing the original data.

## Run locally

1. Install Python and create a virtual environment (optional but recommended).
2. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
3. Place `train.csv` next to `student_performance_analysis.ipynb`.
4. Open the notebook in VS Code or Jupyter and select **Run All**.

## Analysis outline

1. Data exploration and descriptive statistics
2. Probability and the binomial model
3. Confidence intervals, Welch's t-tests, ANOVA, and chi-square
4. Pearson and Spearman correlations
5. Simple and multiple linear regression using scikit-learn
6. Predicted scores for two example students and model limitations

## Limitations

The sample is synthetic. Associations should not be interpreted as causal; unmeasured factors may affect scores. The models have not been validated on an external dataset, and their in-sample R² values do not guarantee predictive performance on new students.

## Author

Santiago Sánchez
