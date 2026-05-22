Employee Performance Analysis using Python
Project Overview

This project is developed in Google Colab using Python for analyzing employee performance data.
The project applies concepts of statistics, probability, distributions, and vector mathematics on an employee dataset.

The analysis helps understand:

Employee salary trends
Performance score distribution
Promotion probability
Statistical measures
Relationship between projects and working hours
Technologies Used
Python
Google Colab
Pandas
NumPy
Matplotlib
SciPy
Dataset Information

Dataset File: employee_performance.csv

Columns Used
Employee_ID
Department
Age
Salary
Projects_Completed
Working_Hours
Performance_Score
Promotion_Status
Libraries Imported
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import scipy.stats as stats
from scipy.stats import skew, kurtosis
Project Tasks Performed
1. Data Loading

The CSV dataset is loaded using pandas.

df = pd.read_csv('/content/employee_performance.csv')
2. Mean, Median and Mode

Calculated salary statistics:

Mean Salary
Median Salary
Mode Salary
Output
Mean Salary: 61600
Median Salary: 58000
Mode Salary: 39000
3. Variance and Standard Deviation

Calculated variance and standard deviation for completed projects.

Output
Variance: 21.73
Standard Deviation: 4.66
4. Conditional Probability

Calculated probability of employee promotion.

Formula
P(A∣B)=
P(B)
P(A∩B)
	​

Output
Probability of Promotion = 0.5
5. Contingency Table

Created contingency table between:

Department
Promotion Status

Using:

pd.crosstab()
6. Performance Score Distribution

Histogram created using matplotlib to analyze performance score distribution.

Visualization Includes
Histogram
Normal Distribution Curve
7. Skewness and Kurtosis

Measured salary distribution shape.

Output
Skewness: 0.53
Kurtosis: -0.86

Interpretation:

Positive skewness indicates few high salary earners.
Negative kurtosis indicates flatter distribution.
8. Q-Q Plot

Q-Q Plot was generated to check whether project completion data follows normal distribution.

9. Vector Operations

Performed vector mathematics using:

Dot Product
Vector Norm
Angle Between Vectors
Output
Dot Product: 132
Angle Between Vectors: 21.12°
Key Insights
Employees with higher performance scores have better promotion chances.
Salary distribution shows positive skewness because of higher salary earners.
Performance scores approximately follow normal distribution.
Employees completing more projects are more likely to get promotions.
Vector operations can help analyze employee work patterns mathematically.
Theory Concepts Covered
Mean, Median, Mode
Range and Variance
Normal Distribution
Poisson Distribution
Skewness
Conditional Probability
Independent & Mutually Exclusive Events
Bayes Theorem
PCA (Principal Component Analysis)
Conclusion

This project demonstrates practical implementation of mathematics and statistics concepts using Python.
It provides useful insights into employee performance, salary analysis, and promotion prediction using data analysis techniques.

How to Run the Project
Open Google Colab
Upload the dataset file
Run all code cells
View outputs and graphs
Author

Yagna Patel
