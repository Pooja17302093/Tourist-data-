# Software Requirements Specification (SRS)
## Tourist Flow Forecasting – Data Analysis System

---

### 1. Introduction

#### 1.1 Purpose
This document defines the functional and non-functional requirements for the **Tourist Flow Forecasting Data Analysis Project**. The system analyzes a 7,000-record tourism dataset using Python to uncover visitor arrival trends, seasonal demand, spending patterns, and factors influencing tourist-flow levels.

#### 1.2 Scope
The project covers data loading, validation, cleaning, exploratory data analysis (EDA), visualization, and optional predictive classification of `Tourist_Flow_Level`. It is designed as an analytical workflow executed in Jupyter Notebooks.

---

### 2. System Users
* **Data Analysts / Students:** Execute notebooks, validate data, and generate insights.
* **Tourism Planners / Stakeholders:** Review generated charts, summaries, and recommendations for resource and capacity planning.

---

### 3. Functional Requirements

* **FR-1: Data Ingestion**
  * The system must load the CSV dataset (`7,000 rows × 29 columns`) into a Pandas DataFrame without data loss.

* **FR-2: Data Quality & Validation**
  * Check for missing values, duplicate records, and invalid categories.
  * Validate logical consistency (e.g., `Domestic_Arrivals + International_Arrivals` vs. `Visitor_Arrivals`, and spending subcategories vs. `Total_Visitor_Expenditure`).
  * Check for target leakage between `Visitor_Arrivals` and `Tourist_Flow_Level`.

* **FR-3: Data Preprocessing**
  * Standardize text formatting (strip whitespace) across categorical columns (`Destination_Type`, `Season`, `Tourist_Flow_Level`).
  * Ensure all numeric, rate, and index columns use appropriate data types.

* **FR-4: Exploratory Data Analysis (EDA)**
  * **Univariate:** Generate summary statistics and distributions for arrivals, spending, satisfaction, and target classes.
  * **Bivariate:** Compare arrivals and flow levels across destination types, seasons/months, digital indicators, and infrastructure metrics.
  * **Multivariate:** Compute Pearson and Spearman correlation matrices across numeric indicators.

* **FR-5: Data Visualization**
  * Generate clear charts (bar charts, line trends, heatmaps, scatter plots) saved in the `Visualizations/` directory.

* **FR-6: Predictive Modelling (Optional/Conditional)**
  * If target leakage is ruled out, train a classification model for `Tourist_Flow_Level` using class-imbalance handling (since `Low` has only 10 records) and evaluate using F1-score and precision-recall.

---

### 4. Non-Functional Requirements

* **NFR-1: Reproducibility**
  * All analysis steps must be documented sequentially across modular Jupyter Notebooks (`01` through `06`) with a `requirements.txt` file.
* **NFR-2: Performance**
  * All data processing and visualization scripts must execute within standard local hardware limits (< 30 seconds per notebook for 7,000 rows).
* **NFR-3: Usability & Readability**
  * Code must follow clean Python conventions with Markdown explanations and clearly labeled chart axes/titles.
* **NFR-4: Data Integrity & Transparency**
  * Dataset limitations (absence of a `Year` column, lack of unique destination IDs, and class imbalance) must be explicitly documented alongside results.

---

### 5. Technical Stack & Constraints

* **Language:** Python 3.x
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn` (if modelling is applied)
* **Environment:** Jupyter Notebook / GitHub
* **Key Constraint:** Because no `Year` field is present, the system must treat calendar fields (`Month`, `Quarter`, `Season`) as cross-sectional/cyclical patterns rather than a continuous multi-year time series.