# Zuber Ride-Sharing Analysis: #

## Project Overview: ##
Zuber is a new ride-sharing company launching in Chicago.
The goal of this project is to analyze competitor taxi data to:
- Identify passenger preferences
- Understand ride distribution by company and neighborhood
- Evaluate the impact of weather conditions on ride duration

The analysis combines Exploratory Data Analysis (EDA) and Statistical Data Analysis (SDA) using Python.

## Data Description: ##
1) ***project_sql_result_01.csv*** - Taxi co. ride counts over 2 day period
   - **company_name** - name of taxi co.
   - **trips_amount** - no. of rides (Nov. 15, 16, 2017)

2)***project_sql_result_04.csv***
  - **dropoff_location_name** — neighborhood name
  - **average_trips** — average number of drop-offs in November 2017

## EDA: ##
- Imported CSV files
- Reviewed structure, missing values, and data types
- Identified:
  - Top taxi companies by number of rides
  - Top 10 neighborhoods by average drop-offs
- Created visualizations to explore trends

## SDA: ##
**Research Question:**

'Does rainy weather on Saturdays affect the average duration of rides from the Loop to O’Hare?'

**Hypotheses Formulation:**
- Null Hypothesis (H₀):
  The average duration of rides from the Loop to O’Hare does not change on rainy Saturdays.
- Alternative Hypothesis (H₁):
  The average duration of rides from the Loop to O’Hare does change on rainy Saturdays.
- These hypotheses follow standard statistical testing principles:
  - The null hypothesis assumes no effect
  - The alternative hypothesis assumes a significant difference

**Test Used:**
- Two sample independent t-test
- Also Bartlett's test for variance

**Results and Interpretation:**
- p-value was compared to alpha value of 0.05
- If p < a null hypothesis rejected
- If p > a can't reject the null hypothesis

**Conclusion:**
- Based on the test results determine that weather conditions do have a statstically significant impact on ride duration.

## Final Conclusions: ##
This project analyzes taxi ride data in Chicago to identify commuting patterns, passenger preferences, and the impact of external factors on ride behavior. Exploratory data analysis revealed that the Chicago Loop is the most popular drop-off location, reflecting its role as the city’s Central Business District (CBD) with a high concentration of workplaces, commercial activity, and entertainment venues. Ride distribution across taxi companies showed a highly concentrated market, with Flash Cab significantly outperforming competitors—nearly doubling the ride volume of the next closest company—while the remaining top companies exhibited a relatively even distribution of rides.

A statistical analysis was conducted to assess whether rain affects ride duration from the Loop to O’Hare International Airport on Saturdays. Using a two-tailed hypothesis test with a significance level of 0.05, and after confirming equal variances with Bartlett’s test, the results indicated a statistically significant difference in ride duration during rainy conditions. This suggests that weather plays a meaningful role in travel time, likely due to increased traffic congestion and higher demand for taxi services. These findings provide actionable insights for Zuber’s market entry strategy, particularly in forecasting demand, optimizing driver allocation, and refining pricing and ETA models.
