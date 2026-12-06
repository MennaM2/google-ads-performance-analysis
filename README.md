# Google Ads Performance Analysis

End-to-end analysis of four *Data Analytics Course* Google Ads campaigns (November 2024): data cleaning and metric calculation in Python, and a professional Excel dashboard built with PivotTables, formulas and charts.

![Dashboard overview](C:\Users\MenntAllah\Desktop\google-ads-performance-analysis\images)

## Project Overview

The goal of this project is to clean a raw Google Ads dataset, calculate the key performance metrics, and present the results in a clear dashboard that a marketing team can use to compare campaigns.

**What I did**
- Cleaned and standardized a raw Google Ads dataset (2,597 ad records, 23 columns)
- Fixed data types, inconsistent categories and missing values
- Recalculated CTR, CPC, CPL, CPA, ROI, AOV and ROAS from the cleaned base columns
- Built an Excel dashboard with KPI cards, a funnel view, a campaign comparison table and charts
- Documented findings and metric definitions inside the workbook (Project Guide sheet)

## Dashboard

### Campaign comparison
![Campaign comparison](images/dashboard-2.png)

### Conversion breakdown and insights
![Conversion breakdown](images/dashboard-3.png)

## Key Findings

- Total revenue was **$794,206** against **$558,779** in spend: **ROAS 1.42x** and **ROI 42.13%**
- **Basics** is the most profitable course (highest ROI, almost the lowest cost per click)
- **Visualizations** is the weakest course (highest cost per conversion, fewest conversions, lowest ROI)
- Conversions are evenly distributed across keywords and devices

## Key Metrics

| Metric | Formula |
|---|---|
| CTR | Clicks / Impressions x 100 |
| CPC | Cost / Clicks |
| CPL | Cost / Leads |
| CPA | Cost / Conversions |
| ROI | (Revenue - Cost) / Cost |
| ROAS | Revenue / Cost |
| AOV | Revenue / Conversions |

## Tools

- **Python** (pandas) for data cleaning and preparation
- **Excel** for PivotTables, slicers, formulas, charts and dashboard design

## Repository Structure

```
├── data/
│   └── Google_Ads_DatasetCleaned.csv
├── notebooks/
│   └── Google_Ads_Performance_English.ipynb
├── dashboard/
│   └── Google_Ads_Dashboard_Excel_Improved.xlsx
├── images/
│   ├── dashboard-1.png
│   ├── dashboard-2.png
│   └── dashboard-3.png
└── README.md
```

## How to Use

1. Open `dashboard/Google_Ads_Dashboard_Excel_Improved.xlsx` in Excel (2013 or later).
2. Use the **Dataset** and **Guide** buttons in the dashboard header to navigate.
3. The **Project Guide** sheet explains the workbook structure, metric definitions and data preparation steps.
4. To reproduce the cleaning, run `notebooks/Google_Ads_Performance_English.ipynb` (update the file path in the first cells to point to your copy of the raw CSV).

## Note

The dataset appears to be synthetic (generated), and the differences between values are very small, so the analysis does not place emphasis on them. The project demonstrates the analysis and dashboard workflow.
