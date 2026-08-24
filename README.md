# COVID-19 Case Analysis — Power BI Dashboard

## 📊 Project Overview

This project analyzes the global spread of COVID-19, mortality trends, country-level case growth, case fatality rates, pandemic waves, and short-term case trends.

The analysis uses publicly available time-series data from the **Johns Hopkins University COVID-19 dataset / Our World in Data compilation**, covering **231 countries/regions** and daily observations from **22 January 2020 to 9 March 2023**.

The project combines Python-based data analysis with a Power BI-style business dashboard to turn a large public-health dataset into clear and actionable insights.

## 🎯 Objectives

The main objectives of this project are to:

- Understand global COVID-19 case and death trends.
- Identify major pandemic waves and their peak periods.
- Compare cumulative cases across countries.
- Analyze global and country-level Case Fatality Rate (CFR).
- Study differences in mortality across highly affected countries.
- Evaluate recent case trends.
- Build a short-term 14-day case forecast.
- Present findings through a Power BI dashboard.

## 📌 Key Dashboard Metrics

The dashboard presents:

- Total confirmed cases
- Total deaths
- Global Case Fatality Rate
- Peak 7-day average cases
- Global daily cases and deaths
- Top countries by cumulative cases
- Country-level Cases / Deaths / CFR
- Global CFR trend
- 14-day global case forecast

## 🔎 Key Findings

### Global Pandemic Waves

The analysis identified **four distinct global waves**. The largest wave occurred on **24 January 2022**, reaching approximately **3.44 million daily new cases based on the 7-day average**. This wave was associated with the Omicron period and produced much higher case volumes than earlier waves.

### Country-Level Analysis

The United States recorded the highest cumulative confirmed cases among the countries analyzed. India, France, Germany, Brazil, and Japan were also among the countries with the largest cumulative case counts.

The timing of major waves varied considerably between countries. India's data, for example, shows a sharp Delta-related surge during April–May 2021.

### Mortality Analysis

Global CFR declined substantially over the observation period. The report shows the global CFR reaching a high of approximately **7.7% in late April 2020** and declining toward approximately **1% by 2023**.

Among the top 10 countries by confirmed cases, CFR ranged from **0.11% in South Korea** to **1.89% in Brazil**, demonstrating substantial variation across countries.

### Short-Term Forecast

A **log-linear regression model** was applied to the most recent 42 days of the 7-day-average case curve to estimate the next 14 days. The trend at the end of the observation period indicated declining global daily cases, with the model suggesting a decline of approximately **1–2% per day** if the recent trend continued.

## 🛠️ Tools & Technologies

- Python
- Pandas
- Time-Series Analysis
- Data Visualization
- Power BI
- DAX
- REST API / CSV Data
- Statistical Trend Analysis
- Log-Linear Regression
- Dashboard Design

## 📐 Power BI & DAX

The Power BI model includes measures for:

- Total Cases
- Total Deaths
- Cumulative Cases
- Cumulative Deaths
- Case Fatality Rate
- Latest Global Cases
- Latest Global Deaths
- Latest Global CFR
- 7-Day Average Cases
- 7-Day Average Deaths
- Country Ranking
- Top 10 Country Flag
- Country CFR
- Peak 7-Day Average Cases
- Peak Date
- Recent 14-Day Average Cases
- Previous 14-Day Average Cases
- 14-Day Trend %

The DAX implementation also includes a dedicated DateTable for time-based analysis.

## 📂 Project Files

```text
COVID-19-Case-Analysis/
│
├── COVID19_Case_Analysis.ipynb
├── COVID19_Case_Analysis_Report.docx
├── COVID19_PowerBI_Dashboard.png
├── COVID19_PowerBI_DAX.txt
├── top10_countries_summary.csv
└── README.md
```

## 📊 Dashboard Structure

### Page 1 — Executive Overview

Includes:

- Global KPI cards
- Global daily cases and deaths trend
- Top countries by cumulative cases
- Cases, deaths, and CFR comparison
- Date and country filters

### Page 2 — Country Analysis

Includes:

- Cumulative case trends
- 7-day average case trends
- Country CFR comparison
- Country ranking and KPI matrix

### Page 3 — Mortality & Forecast

Includes:

- Global CFR trend
- Recent case trend
- 14-day trend indicator
- Short-term forecast

## ⚠️ Limitations

The dataset stopped receiving daily updates in March 2023 and contains some late-period reporting irregularities. CFR should be treated as a proxy rather than a direct measure of true mortality risk because testing coverage and reporting practices varied across countries and over time.

The 14-day forecast is a short-term trend model and does not account for unexpected changes such as new variants or policy changes.

## 🚀 Future Improvements

Possible next steps include:

- Adding vaccination-rate analysis.
- Comparing cases and deaths on a per-capita basis.
- Incorporating demographic factors.
- Testing ARIMA and Prophet against the log-linear baseline.
- Adding interactive country-level drilldowns.
- Expanding the dashboard with additional epidemiological indicators.

## 📚 Data Source

Johns Hopkins University COVID-19 dataset, compiled and published through **Our World in Data**.

The project uses the data and methodology described in the accompanying analysis report.

## 👤 Author

**K. Narendra**

B.Tech — Artificial Intelligence & Data Science

**Skills:** Data Analytics | Python | SQL | Power BI | DAX | Data Visualization | Business Intelligence | Time-Series Analysis

## ⭐ Project Outcome

This project demonstrates how a large public-health dataset can be transformed into meaningful visual insights using Python, DAX, and Power BI. It combines exploratory analysis, time-series techniques, country comparisons, mortality analysis, forecasting, and dashboard storytelling to support data-driven understanding of COVID-19 trends.
