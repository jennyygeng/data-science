# Medicare Provider Availability & ACA Marketplace Affordability 🏥📊

An end-to-end healthcare data science project examining the relationship between Medicare provider availability and Affordable Care Act (ACA) Marketplace insurance affordability.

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
* **Key Findings:** Identified a moderate negative association between provider availability and average insurance deductibles (r = -0.404), while other insurance affordability measures exhibited very weak linear relationships.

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

**Note:** Due to the size of the original datasets, raw CSV files are not included in this repository. The notebook retains the API extraction functions and saved analytical outputs. Full data extraction is disabled by default to avoid lengthy downloads.
