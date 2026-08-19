# Citi Bike Mobility Data Engineering

This notebook explores Citi Bike trip data using Apache Spark for data cleaning, feature engineering, analysis, and machine learning.

## Project Goal

The project analyzes Citi Bike rides to:

- clean and validate the dataset
- create useful trip features such as distance, speed, age, and time categories
- flag noisy or suspicious records
- answer business questions with Spark SQL
- train machine learning models to predict rider gender

## Notebook Contents

1. Data Cleaning & Engineering
   - Spark session setup
   - schema inspection and initial profiling
   - missing values and anomaly detection
   - removal of unnecessary columns
   - derived features like rider age, trip duration, distance, speed, and time period
   - noisy ride flags for suspicious records

2. Analytical Queries
   - round trip analysis
   - station popularity analysis
   - hourly demand and rush-hour patterns
   - age-group and seasonal behavior
   - ride patterns by user type and gender
   - weekend vs weekday behavior

3. Spark ML Task


