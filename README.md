# Task 1: Iris Dataset Analysis

## Goal
Conduct an exploratory analysis of the Iris dataset using popular Python libraries such as pandas, matplotlib, and seaborn.

## Dataset Details
- **Source:** Retrieved via `seaborn.load_dataset('iris')`
- **Attributes:** Sepal Length, Sepal Width, Petal Length, Petal Width, and Species

## Steps Taken
- Loaded the dataset using the seaborn library
- Explored the structure using `.head()`, `.info()`, and `.describe()` methods
- Visualized patterns and distributions through:
  - Scatter plots comparing sepal and petal features
  - Histograms for each variable
  - Box plots to examine data spread and spot outliers

## Observations
- **Clean Data:** No null or missing entries were found
- **Feature Patterns:** Petal-related features showed strong clustering by species in scatter plots
- **Outliers:** Some extreme values appeared, particularly in the `sepal_width` feature, as seen in box plots

## Tools & Libraries Utilized
- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## Summary
This exercise provided practical experience in performing Exploratory Data Analysis (EDA), allowing deeper insights into the dataset through visual and statistical examination.
