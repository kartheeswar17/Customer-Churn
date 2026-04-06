Customer Churn Analysis
Project Overview
This project simulates a bank customer dataset to analyze factors influencing customer churn. It uses a rule-based logic to determine churn based on customer attributes like credit score, balance, and activity levels.

Key Features
Synthetic Data Generation: Creates 100,000 records with features like Age, Balance, Credit Score, and Salary.

Feature Engineering:

Maps categorical variables (Gender, Active Member) to numeric values.

Groups ages into logical bins (e.g., 18-30, 31-45).

Churn Logic: Churn is assigned based on a weighted score of risk factors (low balance, poor credit, low tenure, inactivity, and low product usage).

Data Analysis: Provides descriptive statistics, crosstabs for demographic churn rates, and correlation matrices.

Visualizations Included
Churn Distribution: Bar chart showing the ratio of retained vs. lost customers.

Membership Status: Pie chart illustrating active vs. inactive customer percentages.

Demographics: Histogram of age distribution across the dataset.

Relationships: Scatter plots and box plots for Credit Score and Balance.

Heatmap: A Seaborn correlation heatmap to identify strong links between variables.
