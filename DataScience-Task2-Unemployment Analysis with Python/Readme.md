# Unemployment Analysis in India with Python

## 📌 Project Overview

Unemployment is an important economic indicator that provides insights into a country's labour market and economic conditions. This project uses Python and Exploratory Data Analysis (EDA) to investigate historical unemployment patterns across Indian states and regions, examine monthly trends, and compare unemployment rates before and during the initial COVID-19 period.

The analysis focuses on regional differences, time-series trends, correlations between labour-market indicators, and changes in average unemployment rates across two periods. Data visualizations are used to communicate the findings clearly and support data-driven interpretation.

## 🎯 Project Objectives

- Analyze unemployment rates across Indian states and regions.
- Identify monthly and regional unemployment trends.
- Compare unemployment rates across selected states.
- Identify the 10 regions with the highest average unemployment rates.
- Examine correlations between unemployment rates, estimated employment counts, and labour participation rates.
- Compare average unemployment rates before March 2020 with rates from March 2020 onward.
- Communicate findings through charts, statistical summaries, and written observations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and computation |
| Pandas | Data loading, cleaning, grouping, and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization and correlation heatmaps |
| Jupyter Notebook | Interactive analysis and documentation |

## 📂 Project Structure

```text
Unemployment-Analysis/
│
├── Screenshots
├── Readme.md
├── Unemployment_Analysis.ipynb
└── Unemployment_Rate_upto_11_2020.csv
```

## 📊 Dataset Description

The project uses the **Unemployment in India** dataset, sourced from Kaggle. The dataset contains historical unemployment and labour-market observations for Indian regions, including rural and urban areas.

### Dataset columns

| Column | Description |
|---|---|
| `Region` | Name of the state or region |
| `Date` | Date of the recorded observation |
| `Frequency` | Reporting frequency, such as monthly |
| `Estimated Unemployment Rate (%)` | Estimated unemployment rate expressed as a percentage |
| `Estimated Employed` | Estimated number of employed people |
| `Estimated Labour Participation Rate (%)` | Estimated labour force participation rate expressed as a percentage |
| `Area` | Classification of the observation, such as Rural or Urban |

The dataset should be inspected before analysis to verify its dimensions, data types, date range, and missing values.

**Important distinction:** `Estimated Employed` represents a count of employed people, not an employment-rate percentage.

## 🔄 Project Workflow

### 1. Data Loading and Inspection

The CSV dataset was loaded into a Pandas DataFrame. Initial inspection included:

- Checking the number of rows and columns.
- Inspecting column names and data types.
- Viewing sample records.
- Counting missing values.
- Checking duplicate records.

### 2. Data Cleaning and Preprocessing

The following data preparation steps were used to prepare the dataset for analysis:

- Inspected missing values across all columns.
- Checked whether missing records were completely empty before deciding how to handle them.
- Converted the `Date` column from string format to datetime format.
- Investigated invalid date values represented by `NaT`.
- Verified numerical columns and checked data quality before calculating summary statistics.

Date conversion was important because it enabled chronological sorting, date-based filtering, and time-series analysis.

### 3. Exploratory Data Analysis (EDA)

Exploratory analysis was used to understand the dataset and identify meaningful patterns.

The analysis focused on:

- Calculating average unemployment rates by region.
- Comparing regions with higher average unemployment rates.
- Examining monthly unemployment trends.
- Comparing unemployment rates across Andhra Pradesh, Tamil Nadu, and Uttar Pradesh.
- Investigating correlations between numerical labour-market indicators.
- Calculating average unemployment rates for the pre-COVID and COVID-onward periods.

### 4. Data Visualization

Matplotlib and Seaborn were used to create visualizations that make the findings easier to interpret.

**Line chart — Unemployment trends in three Indian states**

Compared unemployment rates over time in Andhra Pradesh, Tamil Nadu, and Uttar Pradesh to identify peaks, fluctuations, and regional differences.

**Bar chart — Top 10 regions by average unemployment rate**

Used regional average unemployment rates to compare the regions with the highest observed averages in the dataset.

**Correlation heatmap — Labour-market indicators**

Visualized pairwise correlations between:

- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)

The heatmap helps identify linear relationships between these numerical variables.

### 5. COVID-19 Period Comparison

The dataset was divided into two periods using 1 March 2020 as the cutoff:

- **Pre-COVID period:** Observations dated before 1 March 2020.
- **COVID-onward period:** Observations dated on or after 1 March 2020.

The arithmetic mean of the estimated unemployment rate was calculated for each period. The difference between the two means was then used to summarize the change in the observed average unemployment rate.

## 📈 Key Findings and Results

### Pre-COVID vs. COVID-Onward Comparison

| Metric | Result |
|---|---:|
| Pre-COVID average unemployment rate | 9.51% |
| COVID-onward average unemployment rate | 17.77% |
| Difference in averages | +8.26 percentage points |
| Relative increase compared with the pre-COVID average | Approximately 86.9% |

### Key Observations

**1. Increase in the Average Unemployment Rate**

The average unemployment rate increased from 9.51% before March 2020 to 17.77% from March 2020 onward in the analyzed dataset.

**2. Regional Differences in Unemployment**

The state-level time-series chart showed different unemployment patterns across Andhra Pradesh, Tamil Nadu, and Uttar Pradesh. The magnitude and timing of unemployment peaks varied by state.

**3. Sharp Increase Around May 2020**

The line chart showed a substantial rise in unemployment around May 2020 in all three selected states. Tamil Nadu recorded the highest observed peak among them, at approximately 49%.

**4. Weak Correlations Between Labour Indicators**

The correlation heatmap showed the following relationships:

| Variables | Correlation |
|---|---:|
| Unemployment rate and estimated employed count | -0.22 |
| Unemployment rate and labour participation rate | 0.00 |
| Estimated employed count and labour participation rate | 0.01 |

These results indicate weak or negligible linear relationships between the selected indicators in the overall dataset. They do not establish causal relationships.

**5. Value of Time-Series Analysis**

Examining observations over time revealed sharp changes that would not be as apparent from an overall average alone.

### Overall Interpretation

The analysis indicates that the average unemployment rate was substantially higher in the COVID-onward period than in the pre-COVID period. The state-level chart also highlighted differences in regional trends and a sharp increase around May 2020.

These findings describe patterns in the historical dataset and should not be interpreted as proof that COVID-19 alone caused the observed changes.

## 🧮 Statistical Calculation

The average unemployment rate is calculated using the arithmetic mean:

\[
\text{Average Unemployment Rate}
=
\frac{\sum \text{Observed Unemployment Rates}}
{\text{Number of Observations}}
\]

The difference between the two period averages is:

\[
\text{Difference} = 17.77\%-9.51\%
\]

\[
\boxed{\text{Difference}=8.26\text{ percentage points}}
\]

The relative increase compared with the pre-COVID average is:

\[
\frac{17.77-9.51}{9.51}\times100
\approx86.9\%
\]

An increase of 8.26 percentage points is therefore equivalent to an approximately 86.9% increase relative to the original average. These are two different ways of expressing the change.

## 💼 Business and Economic Relevance

Unemployment analysis can help researchers and analysts:

- Understand changes in labour-market conditions.
- Compare unemployment patterns across regions.
- Identify periods of unusually high unemployment.
- Explore relationships between employment and labour participation indicators.
- Communicate economic trends through clear visualizations.
- Support further economic research and policy evaluation.

This project demonstrates how historical data analysis can be used to identify patterns, compare groups, and communicate quantitative findings.

## ⚠️ Limitations

- **Historical coverage:** The dataset ends in November 2020 and does not capture the full post-pandemic recovery.
- **Descriptive analysis:** The before-and-after comparison identifies differences in averages but does not establish that COVID-19 caused those differences.
- **Regional variation:** Aggregating observations can hide differences between individual states and rural or urban areas.
- **Correlation limitations:** Correlation measures linear association and does not establish causation.
- **Employment measurement:** The dataset contains an estimated employed count rather than a separate employment-rate percentage.
- **Data quality:** Missing values, invalid dates, and other data-quality issues must be handled carefully to avoid misleading results.

## 🚀 Future Improvements

- Develop an interactive dashboard using Power BI or Plotly.
- Add filters for region, date, and rural/urban classification.
- Compare state-specific unemployment rates before and during the pandemic.
- Investigate outliers and changes in unemployment distributions.
- Incorporate more recent, reliable labour-market data.
- Explore time-series forecasting using suitable historical data and validation methods.
- Investigate additional economic indicators to better understand regional differences.

## 📚 Skills Demonstrated

- Python Programming
- Pandas and NumPy
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Data Visualization
- Time-Series Analysis
- Correlation Analysis
- Grouping and Aggregation
- Comparative Analysis
- Data Interpretation
- Analytical Thinking

## 👨‍💻 Author

**P. Srinivas**

B.Tech in Electronics and Communication Engineering (2026)

Interested in Data Analytics, Data Science, Python, and Machine Learning.

---

⭐ If you find this project useful, consider starring the repository on GitHub.
