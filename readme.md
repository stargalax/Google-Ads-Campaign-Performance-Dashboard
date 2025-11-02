# 📊 Google Ads Performance Dashboard (Power BI)

A Power BI dashboard for visualizing and tracking Google Ads campaign performance using key metrics such as clicks, conversions, cost, and revenue.

---

##  Features

- Interactive Power BI dashboard with key marketing KPIs
- Dynamic visuals for ad performance trends
- Calculated DAX measures for accurate reporting
- KPI cards for quick insights:
  - **Total Clicks**
  - **Total Conversions**
  - **Total Cost**
  - **Total Revenue**
- Optional comparison vs. targets or previous periods

---

##  Data Model

**Table:** `GoogleAds`

| Column Name     | Description                        |
|-----------------|------------------------------------|
| `Date`          | Date of the ad impression          |
| `Campaign`      | Campaign name                      |
| `Clicks`        | Number of ad clicks                |
| `Conversions`   | Number of completed conversions    |
| `Cost`          | Ad spend (in your currency)        |
| `Sale_Amount`   | Revenue generated from conversions |

---

## DAX Measures (KPIs)

```DAX
Total Clicks = SUM('GoogleAds'[Clicks])

Total Conversions = SUM('GoogleAds'[Conversions])

Total Cost = SUM('GoogleAds'[Cost])

Total Revenue = SUM('GoogleAds'[Sale_Amount])

---
```
## Visuals

| KPI                   | Visualization Type         | Description                           |
| --------------------- | -------------------------- | ------------------------------------- |
| Total Clicks          | **Card**                   | Shows total clicks from all campaigns |
| Total Conversions     | **Card**                   | Shows total conversions               |
| Total Cost            | **Card (Currency Format)** | Displays total spend                  |
| Total Revenue         | **Card (Currency Format)** | Displays total revenue generated      |
| Performance Over Time | **Line/Area Chart**        | Clicks, conversions, and cost trends  |
| ROI Analysis          | **Bar Chart or Gauge**     | Optional metric to track efficiency   |
<img width="1303" height="706" alt="image" src="https://github.com/user-attachments/assets/77330afe-a67f-4674-bc84-9e86441d6673" />

Data: https://www.kaggle.com/datasets/nayakganesh007/google-ads-sales-dataset
