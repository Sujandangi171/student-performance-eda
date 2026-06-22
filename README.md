# Student Performance EDA

## Overview
This project performs Exploratory Data Analysis (EDA) on a student performance dataset to understand how different factors (gender, parental education, lunch type, and test preparation) affect student scores in math, reading, and writing.

## Dataset
The dataset contains 1000 student records with the following features:
- Gender
- Race/Ethnicity
- Parental level of education
- Lunch type
- Test preparation course status
- Math, Reading, and Writing scores

A new feature `avg_score` is created as the mean of the three subject scores.

## Key Steps
- Data loading and inspection
- Handling column renaming and feature engineering
- Checking missing values and duplicates
- Statistical summary and outlier detection (IQR method)
- Distribution analysis of scores
- Group-based analysis (gender, test prep, lunch, parental education)
- Correlation analysis
- Visualization using Seaborn and Matplotlib

## Key Insights
- Students who completed test preparation scored higher on average.
- Standard lunch group performed better than free/reduced lunch group.
- Parental education level shows a positive trend with student performance.
- Female students scored slightly higher on average than male students.
- Math, reading, and writing scores are strongly correlated.

## Visualizations
The project includes:
- Histograms and KDE plots
- Boxplots and violin plots
- Bar charts (group comparisons)
- Correlation heatmap
- Pairplot of scores
- Scatter plots for score relationships

Saved plots are stored in the `../images/` directory.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Conclusion
This analysis highlights how demographic and academic preparation factors influence student performance and provides useful insights for educational improvements.
