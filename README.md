# Global Airline Operations Analysis Using PostgreSQL and Python

This project provides a comprehensive exploratory data analysis of airline operational data retrieved from a PostgreSQL database. Using SQL, Python, Pandas, Matplotlib, Seaborn, and Plotly, the project extracts, cleans, validates, analyses, and visualises airline operations to identify trends in flight activity, operational performance, passenger demographics, and travel patterns. Designed from an airline management perspective, the analysis demonstrates how operational data can be transformed into actionable insights that support strategic planning, resource allocation, and service enhancement.

## Project at a Glance

| Category | Details |
|----------|---------|
| **Project Type** | Exploratory Data Analysis (EDA) |
| **Domain** | Airline Operations |
| **Data Source** | PostgreSQL Relational Database |
| **Data Extraction** | SQL Queries |
| **Analysis Tools** | Python, Pandas, NumPy |
| **Visualisation** | Matplotlib, Seaborn, Plotly |
| **Key Skills Demonstrated** | SQL, PostgreSQL, Data Cleaning, Exploratory Data Analysis (EDA), Statistical Analysis, Data Visualisation |

## The Problem

Airline operations generate large volumes of data every day, but raw records alone provide little value without analysis. Understanding flight activity, operational performance, passenger demographics, and travel patterns requires transforming database records into meaningful business insights.

This project addresses that challenge by retrieving airline operational data from a PostgreSQL database and applying exploratory data analysis to identify trends that support airline management in monitoring performance, improving operational planning, and making data-driven decisions.

## Data Source

The analysis is based on airline operational data stored in a PostgreSQL relational database. Rather than working with a pre-exported dataset, the project retrieves the required records using SQL queries before loading them into Python for cleaning, transformation, exploratory analysis, and visualisation.

This workflow reflects real-world business analytics, where data is commonly extracted directly from relational databases and prepared for analysis before meaningful insights can be generated.

## Tools Used

| Technology | Application in This Project |
|------------|-----------------------------|
| **PostgreSQL** | Stored and managed airline operational data in a relational database. |
| **SQL** | Retrieved and queried airline records for analysis. |
| **Python** | Implemented the complete data preparation, analysis, and visualisation workflow. |
| **Pandas** | Cleaned, transformed, and analysed the extracted data. |
| **NumPy** | Supported numerical computations and statistical operations. |
| **Matplotlib** | Created publication-quality static visualisations. |
| **Seaborn** | Produced statistical charts for exploratory data analysis. |
| **Plotly Express & Graph Objects** | Developed interactive visualisations for operational and passenger analysis. |
| **Jupyter Notebook** | Documented the analysis in a structured, reproducible workflow. |

## Project Workflow

1. **Connected to PostgreSQL** and queried airline operational data using SQL.

2. **Prepared the dataset** by validating data types and checking for missing and duplicate records.

3. **Explored operational performance** through descriptive statistics and flight status analysis.

4. **Analysed passenger and travel patterns** across demographics, routes, and time periods.

5. **Visualised key findings** using static and interactive charts to support airline management decisions.

## Key Insights

The analysis showed that airline operations were influenced by both temporal and passenger-related factors. Monthly flight distributions revealed fluctuations in traffic volume, while flight status analysis highlighted the proportion of completed, delayed, and cancelled flights as indicators of operational performance. Passenger demographics and country-level distributions provided additional context on customer composition, enabling a broader understanding of travel patterns. Collectively, these insights demonstrate how operational data can be leveraged to support scheduling decisions, performance monitoring, and strategic planning within airline management.

## Repository Structure

```text
airline-operations-analysis/
│
├── README.md
├── airline-operations-analysis.ipynb
├── requirements.txt
└── images/
    ├── monthly-flight-distribution-trends.png
    ├── flight-status-distribution.png
    └── top-10-countries-by-flight-volume.png
```

## Project Preview

### Monthly Flight Distribution Trends

![Monthly Flight Distribution Trends](images/monthly-flight-distribution-trends.png)

### Flight Status Distribution

![Flight Status Distribution](images/flight-status-distribution.png)

### Top 10 Countries by Flight Volume

![Top 10 Countries by Flight Volume](images/top-10-countries-by-flight-volume.png)

## Key Takeaway

> **This project demonstrates a complete analytical workflow—from querying airline operational data in PostgreSQL to transforming it into actionable business intelligence through SQL, Python, exploratory data analysis, and data visualisation. By uncovering trends in flight operations, passenger behaviour, and operational performance, it showcases practical analytical skills while delivering insights that can support airline management and strategic decision-making.**

## Author

**Nneoma Nwachukwu**

Aspiring Data Analyst with hands-on experience in SQL, PostgreSQL, Python, data cleaning, exploratory data analysis, and data visualisation. Passionate about transforming raw data into actionable insights through practical, end-to-end analytics projects.

**GitHub:** https://github.com/nneomanwachukwu
