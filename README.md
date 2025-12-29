# Exploratory Data Analysis (EDA) on Book Sales Data with Python

This document outlines the workflow for conducting a comprehensive EDA on a book sales dataset using Python's data science ecosystem.

## 1. Environment Setup and Data Loading
The project begins by setting up the necessary tools for manipulation and visualization.
*   **Import Libraries:** Load the essential libraries: **Pandas** for data structures, and **Matplotlib** and **Seaborn** for creating charts.
*   **Load Dataset:** Read the CSV file (e.g., `books_data_clean.csv`) into a DataFrame using `pd.read_csv`.
*   **Initial Review:** Use `.head()` to inspect the first five rows to understand the available columns, such as book names, ratings, and sales figures.

## 2. Initial Data Inspection
Before cleaning, it is vital to understand the statistical landscape of the data.
*   **Numerical Summary:** Use the `.describe()` method to see counts, means, and ranges. This helps identify **outliers or errors**, such as a negative value in a "publishing year" column.
*   **Unique Values:** Check for the number of unique entries in each column using `.nunique()` to understand data diversity.

## 3. Data Cleaning and Preprocessing
Cleaning ensures that subsequent analysis is based on accurate, high-quality data.
*   **Filtering Errors:** Remove unrealistic data points, such as filtering the publishing year to include only values greater than 90.
*   **Handling Missing Values:**
    *   Check for null entries using `.isna().sum()`.
    *   **Selective Dropping:** Rather than deleting all rows with missing data (which might lose valuable sales info), only drop rows where critical info like the **book name** is missing using the `subset` parameter.
*   **Duplicate Check:** Ensure no redundant data exists by checking for duplicated rows.

## 4. Univariate Analysis (Individual Variables)
This stage focuses on the distribution and frequency of single features.
*   **Histograms:** Visualize the distribution of the publishing years to see which eras are most represented.
*   **Bar Charts:** Use `.value_counts()` and `.plot(kind='bar')` to identify the most common genres in the dataset.
*   **Pie Charts:** Use a pie chart to show the language distribution of books, employing the `autopct` parameter to display **percentage labels** (e.g., showing English accounts for 71% of the data).

## 5. Bivariate and Multivariate Analysis
This stage explores the relationships between different variables.
*   **Aggregations (Group By):** Group the data by **Author or Publisher** to calculate metrics like average ratings or total revenue. Results are often **sorted in descending order** to find the top performers.
*   **Boxplots:** Use Seaborn to create boxplots that show the distribution of ratings or units sold across different genres or author ratings, highlighting the spread and potential outliers.
*   **Scatter Plots:** Examine correlations, such as how **sale price impacts units sold** (noting that lower prices often correlate with higher sales) or the relationship between average ratings and total rating counts.

## 6. Trend and Advanced Visualization
The final phase looks at high-level performance and changes over time.
*   **Top 10 Analysis:** Filter and sort data to visualize the top 10 authors by gross sales, making the information more digestible than a full dataset view.
*   **Line Charts:** Use a line chart with **markers** to plot the total units sold over time by grouping data by the publishing year.

***

**Analogy for EDA:**
Performing EDA is like **being a detective at a crime scene.** First, you secure the area and note the obvious (Loading and Initial Inspection). Then, you dust for fingerprints and discard irrelevant clues (Data Cleaning). Once the evidence is clean, you start looking for patterns—perhaps seeing which witnesses saw what (Univariate Analysis) and how those stories connect (Bivariate Analysis) until you can finally map out the timeline of exactly what happened (Trend Analysis).

## Environment

- [Speed up your data science workflow with uv](https://medium.com/@kctchathuranga/speed-up-your-data-science-workflow-with-uv-a-modern-python-package-manager-6264c86209d7)

## Resources

- [Python Data Analysis Portfolio Project - Book Sales EDA](https://youtu.be/rAI4ITRMkTY?list=PLTsu3dft3CWhLHbHTTzvG3Vx8XDWemG17)
- [Python Data Analysis Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)
- [Python Data Analysis Handbook GitHub](https://github.com/jakevdp/PythonDataScienceHandbook)
