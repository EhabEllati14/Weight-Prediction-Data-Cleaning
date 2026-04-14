# Weight Prediction - Data Cleaning and Analysis

A data cleaning and exploratory analysis project based on real-world gym progress data spanning approximately 170 days, built as part of a Data Science and Machine Learning course at Birzeit University.

## About

This project takes a noisy gym progress dataset and walks through a full data cleaning pipeline before answering four analytical questions about fitness trends. The focus is on handling real data quality issues (missing values, wrong data types, duplicates, outliers) and then using visualizations to draw insights from the cleaned data.

## Dataset

The dataset contains 176 daily records with 6 columns: date, body weight, calorie intake, protein intake, workout duration, and step count. During cleaning, 4 duplicate rows were removed, 8 missing weight values were imputed using forward/backward fill averaging, an extreme outlier (658 kg) was corrected, and two columns (Day, Workout Duration) had their data types fixed.

## Key Questions Explored

1. Is the person's weight decreasing over time? Weight stayed mostly stable between 66-74 kg with no clear downward trend.
2. Which weekdays show the most weight change? Wednesday had the highest average loss (-1.49 kg), Thursday the highest gain (+1.19 kg).
3. Is the workout routine consistent across the week? No, duration varies significantly day to day, with no fixed schedule.
4. Do longer workouts lead to more weight loss? No clear correlation was found between workout duration and daily weight change.

## Tools

- Python
- Pandas, NumPy
- Matplotlib, Seaborn

## Author

Ehab Ellati
