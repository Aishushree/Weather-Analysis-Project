# Weather Exploratory Data Analysis
Project Overview: 
This project explores an hourly weather time-series dataset using a Pandas DataFrame. The notebook examines weather conditions alongside temperature, dew point temperature, relative humidity, wind speed, visibility, and atmospheric pressure.

Objectives: 
- Inspect the dataset structure, columns, data types, and value distributions.
- Identify unique wind-speed values and count selected weather conditions.
- Check for missing values and standardize the weather-condition column name.
- Calculate descriptive statistics and compare measurements across weather conditions.
- Filter records using weather, wind-speed, humidity, and visibility criteria.

Tools: 
- Python
- Pandas
- Visual Studio

Dataset:
The notebook loads Weather Data.csv. It contains 8,784 hourly records and 8 columns, covering timestamps from January 1, 2012 through December 31, 2012.

Columns:
- Date/Time
- Temp_C
- Dew Point Temp_C
- Rel Hum_%
- Wind Speed_km/h
- Visibility_km
- Press_kPa
- Weather (renamed in the analysis to Weather Condition)

Data Cleaning and Preparation:
- Checked null values across all columns; the notebook reports zero null values in each column.
- Renamed Weather to Weather Condition.
- Inspected column data types, unique values, counts, and category frequencies.

EDA Questions:
1. What are the unique wind-speed values?
2. How many records have weather exactly Clear?
3. How many records have wind speed exactly 4 km/h?
4. Are there null values?
5. Can Weather be renamed to Weather Condition?
6. What is the mean visibility?
7. What is the standard deviation of pressure?
8. What is the variance of relative humidity?
9. Which records have weather exactly Snow?
10. Which records have wind speed above 24 and visibility equal to 25?
11. What are the mean numeric measurements for each weather condition?
12. What are the minimum and maximum numeric measurements for each weather condition?
13. Which records have weather exactly Fog?
14. Which records have weather exactly Clear or visibility above 40?
15. Which records have weather exactly Clear and relative humidity above 50, or visibility above 40?

Key Findings:
- The dataset has 8,784 records, 8 columns, and 50 distinct weather labels.
- The notebook found 34 distinct wind-speed values.
- The four most frequent weather labels are Mainly Clear (2,106), Mostly Cloudy (2,069), Cloudy (1,728), and Clear (1,326).
- Exactly Clear occurs 1,326 times; exactly Snow occurs 390 times; exactly Fog occurs 150 times.
- Records whose weather label contains Snow total 583.
- Wind speed is exactly 4 km/h in 474 records.
- Mean visibility is 27.664 km (approximately).
- Pressure standard deviation is 0.844 kPa (approximately).
- Relative-humidity variance is 286.249 (approximately).
- The notebook's filters return 3,324 records for wind speed above 24 with visibility equal to 25; 3,027 records for Clear or visibility above 40; and 2,921 records for (Clear and relative humidity above 50) or visibility above 40.
  
Conclusion:
The notebook provides a structured descriptive exploration of the 2012 hourly weather dataset. It verifies that no null values are reported, standardizes the weather-condition column name, summarizes weather-category frequencies and selected statistics, and demonstrates condition-based filtering. The analysis is descriptive and does not establish causal relationships or make forecasts.

# Author:
# Shreeraam Sivaraman
