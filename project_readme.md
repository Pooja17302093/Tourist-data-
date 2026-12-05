# Tourist Flow Forecasting – Data Analysis Using Python

## 📌 Project Overview

Tourism plays a vital role in local economies through visitor spending, accommodation demand, transport activity, employment, and business revenue. Understanding tourist movement and demand patterns helps tourism stakeholders plan resources, improve visitor experiences, and prepare for periods of high or low demand.

This project explores a dataset containing information about tourist destinations and visitor flows. Using Python, I aim to understand the available tourism indicators, explore visitor arrival patterns, and identify relationships across destination types, seasonal categories, spending habits, online interest, and recorded tourist-flow levels.

The goal is to turn raw tourism data into meaningful insights that can help destination managers, planners, and researchers better understand visitor demand and the limitations of the dataset.

## 🎯 Project Objectives

The main objectives of this project are:

* Inspect the structure, fields, data types, and quality of the tourist-flow dataset.

* Analyze total visitor arrivals and compare domestic and international visitor counts.

* Explore tourist-flow patterns across destination types and seasonal categories.

* Examine monthly and quarterly patterns using the available calendar fields.

* Investigate the relationship between destination attractiveness, transport accessibility, accommodation capacity, and visitor arrivals.

* Analyze average stay duration, visitor density, repeat-visitor rate, and visitor satisfaction.

* Explore visitor spending across accommodation, food, transport, and local activities.

* Examine tourism-related economic indicators (local business activity, employment, local revenue, and economic activity score).

* Investigate whether online interest and booking activity are associated with visitor arrivals or tourist-flow levels.

* Evaluate the distribution and definition of the `Tourist_Flow_Level` target before considering predictive modelling.

* Present findings through clear visualizations and summaries.

## 📂 Dataset Information

* **Dataset Name:** Tourist Flow Forecasting Dataset

* **Source:** [Kaggle – Tourist Flow and Economic Impact Dataset](https://www.kaggle.com/datasets/datcolabssnet/tourist-flow-and-economic-impact-dataset)

* **File Format:** CSV

* **Number of Records:** 7,000

* **Number of Columns:** 29

### Dataset Columns

| Column | Description | 
| ----- | ----- | 
| `Destination_Type` | Destination category (Urban, Coastal, Heritage, Pilgrimage, Mountain, Wildlife, Cultural, Island, Adventure, Wellness) | 
| `Destination_Attractiveness` | Recorded destination-attractiveness indicator | 
| `Transport_Accessibility` | Recorded transport-accessibility indicator | 
| `Accommodation_Capacity` | Accommodation-capacity measure | 
| `Event_Activity_Index` | Indicator of event-related activity | 
| `Month` | Calendar month | 
| `Quarter` | Calendar quarter | 
| `Season` | Seasonal category (3 categories) | 
| `Visitor_Arrivals` | Total recorded visitor arrivals | 
| `Domestic_Arrivals` | Recorded domestic visitor arrivals | 
| `International_Arrivals` | Recorded international visitor arrivals | 
| `Daily_Visitor_Movement` | Recorded daily visitor-movement measure | 
| `Average_Stay_Days` | Average visitor stay duration | 
| `Repeat_Visitor_Rate` | Recorded repeat-visitor rate | 
| `Visitor_Density` | Visitor-density measure | 
| `Average_Daily_Spending` | Average daily visitor-spending measure | 
| `Accommodation_Spending` | Spending on accommodation | 
| `Food_Spending` | Spending on food | 
| `Transport_Spending` | Spending on transport | 
| `Local_Activity_Spending` | Spending on local activities | 
| `Total_Visitor_Expenditure` | Recorded total visitor expenditure | 
| `Local_Business_Activity` | Local business activity indicator | 
| `Tourism_Employment_Index` | Tourism employment indicator | 
| `Local_Revenue_Index` | Local revenue indicator | 
| `Economic_Activity_Score` | Overall economic activity measure | 
| `Visitor_Satisfaction` | Recorded visitor-satisfaction measure | 
| `Online_Interest_Index` | Online-interest indicator | 
| `Booking_Activity_Index` | Booking-activity indicator | 
| `Tourist_Flow_Level` | Categorical target label (`Low`, `Moderate`, `High`, `Very_High`) | 

*Note: Field units, index scales, rate conventions, and calculation methods should be confirmed from original documentation before interpreting exact values.*

## 🛠️ Tools and Technologies

This project is being developed using Python and its data analysis libraries.

* **Python** – Main programming language

* **Pandas** – Data loading, cleaning, and manipulation

* **NumPy** – Numerical operations

* **Matplotlib** – Data visualization

* **Seaborn** – Statistical visualizations

* **Jupyter Notebook** – Analysis and documentation

## 🔍 Project Workflow

I will follow a structured data analysis process to understand the dataset and extract useful insights.

### 1. Data Understanding

* Load the dataset into Python using Pandas.

* Examine the number of rows (7,000) and columns (29).

* Check column names, data types, and sample records.

* Confirm the unit of observation and definitions of arrivals, spending, and indices.

### 2. Data Quality Assessment & Initial Inspection

Performed an initial examination of the dataset to understand its structure and identify potential issues:

| Inspection Item | Initial Result | 
| ----- | ----- | 
| Rows | 7,000 | 
| Columns | 29 | 
| Missing Values | 0 | 
| Exact Duplicate Rows | 0 | 
| Destination Types | 10 | 
| Seasonal Categories | 3 | 
| Tourist-Flow Categories | 4 | 

**Initial Target Distribution :**

* **High:** 4,833 records

* **Moderate:** 1,247 records

* **Very_High:** 910 records

* **Low:** 10 records

**Key Quality Observations:**

* No missing values or exact duplicates were detected.

* The target variable is heavily imbalanced ( has only 10 records).

* Logical consistency checks are needed between `Visitor_Arrivals` and `Domestic_Arrivals + International_Arrivals`, as well as spending subcategories vs. `Total_Visitor_Expenditure`.

### 3. Data Cleaning and Preprocessing Steps

* **Logical Consistency Validation:** Verify that arrival sums and expenditure totals match their individual components.

* **Outlier & Anomaly Detection:** Check for implausible values or extreme outliers across numeric indices, rates, and spending columns.

* **Text & Category Standardization:** Strip whitespace and verify consistent naming across `Destination_Type`, `Season`, and `Tourist_Flow_Level`.

* **Data Type Standardization:** Ensure calendar fields, counts, and continuous indices are stored in appropriate numeric or categorical formats.

* **Target Leakage Check:** Verify whether `Tourist_Flow_Level` was derived directly from `Visitor_Arrivals` before selecting features for predictive modelling.

### 4. Exploratory Data Analysis (EDA)

Planned analytical approaches to uncover patterns in tourist demand:

#### Univariate Analysis

* Distribution of total, domestic, and international visitor arrivals.

* Breakdown of records across the 10 destination types and 3 seasonal categories.

* Distribution of spending categories, stay duration, satisfaction, and economic scores.

#### Bivariate Analysis

| No. | Analysis | Objective | 
| ----- | ----- | ----- | 
| 1 | Destination Type vs. Visitor Arrivals | Compare demand across destination categories (e.g., Urban vs. Coastal). | 
| 2 | Season / Month / Quarter vs. Arrivals | Identify peak and off-peak calendar demand patterns. | 
| 3 | Infrastructure vs. Visitor Arrivals | Examine how attractiveness, accessibility, and capacity relate to arrivals. | 
| 4 | Digital Indicators vs. Tourist Flow | Check if online interest and booking activity align with higher arrivals. | 
| 5 | Spending vs. Economic Indicators | Explore how visitor expenditure relates to local business and employment scores. | 

#### Multivariate Analysis

* **Correlation Heatmaps (Pearson & Spearman):** Identify relationships among arrivals, spending, economic scores, and digital indices.

* **Destination Type × Season × Arrivals:** Analyze how seasonal demand shifts depending on the type of destination.

* **Satisfaction vs. Density & Stay Duration:** Evaluate how visitor crowding impacts satisfaction and repeat-visitor rates.

### 5. Data Visualization

Create clear visualizations to communicate findings:

* Distribution of `Tourist_Flow_Level` categories.

* Average and total visitor arrivals by `Destination_Type`.

* Monthly and seasonal trends in domestic vs. international arrivals.

* Breakdown of visitor spending across accommodation, food, transport, and activities.

* Correlation heatmaps of economic, digital, and arrival indicators.

* Scatter/regression plots comparing online interest, booking activity, and arrivals.

### 6. Insights, Modelling & Recommendations

* Summarize key patterns in visitor arrivals, spending, and destination performance.

* Evaluate whether classification modelling is appropriate given the target definition and severe class imbalance (using metrics beyond accuracy, such as F1-score or precision-recall).

* Translate analytical findings into practical suggestions for tourism capacity and resource planning.

## 📊 Expected Outcome

By the end of this project, I aim to develop a comprehensive understanding of the tourism indicators represented in the dataset. The analysis will highlight seasonal demand patterns, destination performance, visitor spending behavior, and the relationship between digital engagement and physical visitor flows, all documented through clear visualizations and reproducible notebooks.

## ⚠️ Dataset Limitations

A few important limitations should be considered while interpreting the data:

* **No Year Column:** Month and quarter fields alone do not establish a chronological multi-year time series; monthly comparisons may combine multiple cycles.

* **No Unique Destination ID:** `Destination_Type` represents a broad category rather than individual named cities or landmarks.

* **Severe Class Imbalance:** The `Low` category in `Tourist_Flow_Level` contains only 10 records, posing challenges for classification models.

* **Potential Target Leakage:** If `Tourist_Flow_Level` was calculated directly from `Visitor_Arrivals`, using arrivals to predict the label would create leakage.

* **Unspecified Units & Source:** Exact currency units, index scales, and data-generation methods were not supplied with the CSV.

* **Correlation vs. Causation:** Observed relationships between indicators and arrivals should not be interpreted as direct cause-and-effect.

## 📁 Project Structure

```
Tourist-Flow-Forecasting/
│
├── Dataset/
│   └── Tourist_Flow_Forecasting_Dataset.csv
│
├── Notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Data_Quality_Assessment.ipynb
│   ├── 03_Data_Cleaning.ipynb
│   ├── 04_Exploratory_Data_Analysis.ipynb
│   ├── 05_Data_Visualization.ipynb
│   └── 06_Insights_and_Recommendations.ipynb
│
├── Visualizations/
│
├── README.md
└── requirements.txt

```

## 🚀 Project Status

**Status:** Phase 1 Complete (Project Overview & Initial Dataset Inspection)

This project is being developed step by step, starting with understanding the dataset and assessing its quality (7,000 rows, 29 columns, 0 missing values), followed by data validation, exploratory analysis, visualization, and insight generation.

This project is part of my continuous learning journey in Python and Data Analytics, focused on developing practical analytical skills and turning raw data into meaningful business insights.