# Fitness_Activity_Analytics
Fitness activity dataset analysis using Python, focusing on data cleaning, feature engineering, and exploratory data analysis.
# Fitness Activity Data Analysis

## Project Overview

This project performs **data cleaning, transformation, feature engineering, and exploratory data analysis (EDA)** on a fitness activity dataset containing daily user activity metrics such as steps, calories burned, activity minutes, and distance traveled.
The objective is to ensure data quality, identify behavioral patterns, and analyze the relationship between **physical activity and calories burned**.

---

## Dataset

The dataset includes daily fitness tracking information such as:

* Total Steps
* Total Distance
* Tracker Distance
* Calories Burned
* Activity Minutes (Very Active, Fairly Active, Lightly Active, Sedentary)
* Activity Date
* User ID

---

## Project Workflow

### 1. Data Cleaning

* Removed duplicate records
* Checked and handled missing values
* Identified unrealistic values (e.g., zero steps but non-zero calories)
* Filtered impossible calorie values using BMR-based validation
* Removed records where total activity minutes exceeded 24 hours

### 2. Data Transformation

* Converted activity date to datetime format
* Created new time-based features:

  * Month
  * Week
  * Year

### 3. Feature Selection

* Compared **TrackerDistance** with **TotalDistance**
* Dropped redundant columns where values matched significantly

### 4. Exploratory Data Analysis (EDA)

* Outlier detection using boxplots
* Scatter plots and regression analysis to examine:

  * Total Steps vs Calories
  * Activity Minutes vs Calories
  * Distance vs Calories
* Relationship analysis between activity intensity and calorie expenditure

---

## Key Insights

* Even at zero steps, users burn calories due to **Basal Metabolic Rate (BMR)**.
* Calories burned show a strong positive relationship with total steps and active minutes.
* High-activity users appear as statistical outliers but represent realistic behavioral patterns rather than errors.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## How to Run

1. Clone the repository
2. Install required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open the notebook:

   ```bash
   jupyter notebook
   ```
4. Run all cells sequentially to reproduce the analysis

---

## Project Purpose

This project demonstrates **end-to-end data preprocessing and exploratory data analysis** skills, focusing on real-world data quality issues and deriving meaningful insights from fitness tracking datasets.
