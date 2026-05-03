# Regional Electricity Demand Imbalance & Peak Stress Analysis (2019–2023)

## Overview

This project analyzes regional electricity demand patterns across India from 2019 to 2023 to evaluate structural imbalance, peak stress behavior, and extreme load escalation.

Using a percentile-based threshold methodology and volatility indicators, the study identifies high-stress demand hours and compares regional exposure trends over time.

The workflow integrates Python-based analytical modeling with Power BI dashboard visualization to deliver both statistical rigor and executive-level insights.

## Objectives

Evaluate regional electricity demand growth trends

Measure demand imbalance and peak-to-average stress patterns

Quantify volatility and instability across regions

Detect extreme load hours using a 99th percentile baseline threshold (≤ 2021)

Compare structural escalation between 2020 and 2023

Identify regions with concentrated peak stress exposure

## Methodology

### 1.Data Preparation

Hourly regional electricity demand data processed using Python (Pandas).

Datetime standardization and region normalization performed.

Data validation and cleaning completed prior to modeling.

### 2.Feature Engineering

Annual average load

Annual peak load

Peak-to-average ratio

Volatility indicators

Regional stress metrics

### 3.Extreme Event Modeling

Region-specific 99th percentile threshold computed using baseline data (≤ 2021).

Extreme hours defined as demand exceeding baseline threshold.

Annual extreme hour counts calculated per region.

### 4.Comparative Stress Analysis

Structural comparison between 2020 and 2023.

Regional exposure ranking based on 2023 extreme hours.

Imbalance and escalation patterns evaluated.

### 5.Visualization Layer

Power BI dashboard presents:

Trend escalation (2019–2023)

Current exposure snapshot (2023)

Acceleration comparison (2020 vs 2023)

Regional imbalance indicators

## Key Insights

Extreme load hours increased significantly post-2020 across most regions.

Western and Northern regions demonstrate the highest peak stress exposure in 2023.

Structural acceleration between 2020 and 2023 suggests rising grid pressure.

Peak-to-average ratios and volatility metrics confirm growing demand instability.

Regional escalation patterns are uneven, indicating differentiated infrastructure stress.

### Dashboard Visualizations

![Demand Trend & Growth](outputs/page1.png) 

![Structural Stress Profile](outputs/page2.png) 

![Extreme Load Escalation](outputs/page3.png)



## Tools & Technologies

Python (Pandas, NumPy)
Jupyter Notebook (VS Code)
Power BI    
GitHub

## Repository Structure


```text
Regional-Electricity-Demand-Imbalance/
│
├── data/         
│   ├── raw/                  
│   └── processed/           
│
├── notebooks/
│  └── regional stress analysis.ipynb
│
├── dashboard/              
│   └── regional peak stress dashboard.pbix
├── outputs/                
│   └── dashboard screenshot.png
│
└── README.md                
```

## Limitations

Analysis limited to a 5-year dataset (2019–2023).

No integration of weather or climate variables.

Extreme threshold based on fixed percentile assumption.

Results reflect structural demand behavior, not causal drivers.

## Project Outcome

This project demonstrates end-to-end analytical capability:

Raw data ingestion and cleaning

Feature engineering and statistical modeling

Percentile-based extreme detection

Regional comparative stress analysis

Business-ready dashboard development

It reflects applied analytical reasoning, structured modeling, and visualization-driven communication of complex demand behavior patterns.

## Author

**Saami Anware** 