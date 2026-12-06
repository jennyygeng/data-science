# Medicare Provider Availability & ACA Marketplace Affordability 🏥📊

An end-to-end healthcare data science project examining the relationship between Medicare provider availability and Affordable Care Act (ACA) Marketplace insurance affordability.

Completed as an individual final project for DSCI 510 at the University of Southern California (Fall 2026).

## 📌 Project Overview

Healthcare affordability and provider accessibility are important aspects of patient care. This project integrates over 5.2 million raw records from federal healthcare APIs with U.S. Census population estimates to analyze 1,111 standard Silver insurance plans across 29 U.S. states.

The analysis investigates whether greater provider availability is associated with:
* Lower average monthly insurance premiums.
* Lower out-of-pocket maximums (MOOP) and deductibles.
* Less geographic variation in insurance premiums.

## 🔬 Technical Methodology

* **API Data Acquisition:** Retrieved millions of records from the CMS Medicare Provider Enrollment API and Healthcare.gov Public Use Files (PUFs) using Python, API pagination, and exception handling.
* **Data Engineering:** Developed a reusable extraction and cleaning pipeline with retry mechanisms, schema validation, incremental CSV writing, and local data caching.
* **Data Integration:** Cleaned, aggregated, and merged multiple healthcare datasets using Pandas to construct a unified state-level DataFrame.
* **Feature Engineering:** Incorporated 2025 U.S. Census population estimates to calculate Medicare-enrolled providers per 100,000 residents.
* **Statistical Analysis:** Implemented Pearson correlation, simple linear regression, and geographic premium dispersion calculations using NumPy.
* **Interactive Dashboard:** Developed a Healthcare Marketplace Explorer using ipywidgets and Matplotlib, allowing users to compare insurance costs and provider availability across states.

## 📈 Key Findings

Provider availability exhibited its strongest observed relationship with average insurance deductibles.

| Insurance Outcome | Pearson r | R² |
|---|---:|---:|
| Monthly Premium | -0.029 | 0.001 |
| Out-of-Pocket Maximum | -0.048 | 0.002 |
| Deductible | -0.404 | 0.163 |
| Geographic Premium Variation | -0.104 | 0.011 |

States with 100 additional Medicare-enrolled NPIs per 100,000 residents had predicted average deductibles approximately $160.49 lower according to the fitted regression line.

The remaining insurance outcomes demonstrated very weak linear associations, suggesting that provider availability alone provides limited insight into differences in insurance affordability.

These findings represent descriptive associations rather than causal relationships.

## 🛠️ Tech Stack

* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Acquisition:** REST APIs, Requests, JSON
* **Statistical Modeling:** Pearson Correlation, Linear Regression
* **Data Visualization & UI:** Matplotlib, ipywidgets
* **Environment:** Google Colab / Jupyter Notebook

## 📂 Repository Contents

* **`final-project.ipynb`**: The complete Python notebook containing API extraction, data cleaning, integration, statistical analysis, visualizations, and the interactive explorer.
* **`final-project-report.pdf`**: The final technical report detailing the methodology, research findings, development challenges, and limitations.

## 📊 Data Sources

* [CMS Medicare Provider Enrollment](https://data.cms.gov/)
* [Healthcare.gov Rate PUF (2026)](https://data.healthcare.gov/dataset/477ffb11-db39-44ae-9f96-40d9db2ba79f)
* [Healthcare.gov Plan Attributes PUF (2026)](https://data.healthcare.gov/dataset/ca253298-c4ef-4a77-9c44-0de0bbe91941)
* [U.S. Census Bureau Population Estimates (2025)](https://www.census.gov/data/datasets/time-series/demo/popest/2020s-state-total.html)

**Note:** Due to the size of the original datasets, raw CSV files are not included in this repository. The notebook includes API extraction functions for retrieving the source data. Full extraction is disabled by default to prevent lengthy downloads during execution. The saved notebook outputs document the original analysis.
