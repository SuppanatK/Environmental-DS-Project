# Bangkok Public Parks PM2.5 Analysis (2023–2024)

## 1. Project Title

**Bangkok Public Parks PM2.5 Analysis (2023–2024)**

An Environmental Data Science project analyzing PM2.5 concentrations in public parks across Bangkok, Thailand, using data from 2023 and 2024.

## 2. Environmental Problem

Air pollution, particularly fine particulate matter (PM2.5), is a significant environmental issue in Bangkok.

PM2.5 particles can affect human health and environmental quality. Understanding how PM2.5 concentrations vary across different months and public parks can provide useful insights into seasonal air pollution patterns and spatial differences.

This project aims to analyze PM2.5 levels in Bangkok's public parks, identify temporal trends, and explore differences in air quality between parks and years.

## 3. Dataset Source

The dataset contains PM2.5 measurements collected from public parks in Bangkok, Thailand, during 2023 and 2024.

- Study area: Bangkok, Thailand
- Number of parks: 20
- Study period: January 2023 – December 2024
- Main variable: PM2.5 concentration (µg/m³)

**Data Source:** [Insert dataset source and URL]

## 4. Data Cleaning and Transformation

Data cleaning and preprocessing were performed to prepare the dataset for analysis.

The main procedures included:

- Removing data from 2022 due to data quality issues.
- Checking missing values and incomplete monthly records.
- Organizing PM2.5 measurements by park and month.
- Converting and preparing the dataset into a consistent structure.
- Calculating monthly averages and descriptive statistics.
- Preparing separate datasets for 2023 and 2024 comparisons.

After data cleaning, the final dataset contained 20 public parks and 50 columns.

## 5. Exploratory Data Analysis (EDA)

Exploratory Data Analysis (EDA) was conducted to understand the structure, distribution, and characteristics of the dataset.

The analysis included:

- Examining dataset dimensions and data types.
- Identifying missing values across parks and months.
- Calculating descriptive statistics, including minimum, maximum, and average PM2.5 concentrations.
- Exploring monthly and annual PM2.5 patterns.
- Comparing data completeness between 2023 and 2024.

The analysis showed that 2023 had complete annual data for all 20 parks, while 2024 had incomplete records, with only 5 parks having complete monthly data.

## 6. Data Analysis and Insights Extraction

The project analyzed PM2.5 concentrations from multiple perspectives.

Key findings included:

- The annual average PM2.5 concentration decreased from 23.12 µg/m³ in 2023 to 21.07 µg/m³ in 2024.
- March 2023 recorded the highest monthly average at 35.15 µg/m³.
- January 2024 recorded the highest monthly average at 37.41 µg/m³.
- July 2023 recorded the lowest monthly average at 11.59 µg/m³.
- June 2024 recorded the lowest monthly average at 9.32 µg/m³.
- PM2.5 concentrations generally showed seasonal variation, with higher levels during the beginning of the year.

The analysis also examined differences in PM2.5 concentrations among individual parks and identified variations in data availability.

## 7. Data Visualization

Data visualization was used to communicate the results and identify patterns in PM2.5 concentrations.

The visualizations included:

- Monthly PM2.5 Comparison
- Monthly PM2.5 Trends
- Park Ranking
- PM2.5 Distribution
- Annual and Monthly Statistical Comparisons

These visualizations helped illustrate temporal patterns, differences between parks, and changes in PM2.5 concentrations between 2023 and 2024.

## 8. Basic Machine Learning (Optional)

This project primarily focuses on Environmental Data Analysis and Exploratory Data Analysis.

No machine learning model was implemented in the current analysis.

## 9. Environmental Interpretation

The findings indicate that PM2.5 concentrations in Bangkok's public parks vary throughout the year, suggesting an important seasonal influence on urban air quality.

Higher PM2.5 concentrations were generally observed during the beginning of the year, while lower concentrations appeared during the middle of the year.

Although the annual average decreased in 2024, incomplete data availability must be considered when interpreting year-to-year differences.

The results highlight the importance of continuous air quality monitoring, reliable environmental data collection, and the use of data-driven approaches to understand urban air pollution.

This project demonstrates how Environmental Data Science can support environmental monitoring and provide insights for urban environmental management.

---

**Tools and Technologies**

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

**Project Type:** Environmental Data Science
