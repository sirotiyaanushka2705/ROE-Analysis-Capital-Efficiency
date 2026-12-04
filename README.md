# ITC Limited – ROE Analysis & Capital Efficiency Dashboard

A financial analysis project examining Return on Equity (ROE), capital efficiency, profitability, and business-segment performance at **ITC Limited**. The project uses financial analysis and a Power BI dashboard to explore the drivers behind changes in ROE and their potential implications for shareholders and capital allocation.

> **Project type:** Equity Research / Financial Analysis / Business Intelligence  
> **Dashboard:** Microsoft Power BI  
> **Study period shown in the dashboard:** FY2021–FY2025  
> **Dashboard data label:** FY2024–25

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Scope of Analysis](#scope-of-analysis)
- [Tools and Techniques](#tools-and-techniques)
- [Methodology and Workflow](#methodology-and-workflow)
- [Financial Concepts](#financial-concepts)
- [Dashboard Walkthrough](#dashboard-walkthrough)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Data Sources and Limitations](#data-sources-and-limitations)
- [Repository Structure](#repository-structure)
- [How to View the Dashboard](#how-to-view-the-dashboard)
- [Future Enhancements](#future-enhancements)
- [Project Contributors](#project-contributors)

---

## Project Overview

Return on Equity measures how effectively a company generates profit using shareholders' equity. A change in ROE can reflect changes in profitability, asset utilization, or financial leverage.

This project studies ITC Limited, a diversified Indian company with businesses across FMCG, hotels, paperboards and packaging, and agriculture-related activities. It examines the company's ROE trend and investigates how differences in profitability and capital requirements across business segments may affect consolidated capital efficiency.

The analysis combines:

- Historical financial-ratio analysis
- DuPont Analysis
- Business-segment comparison
- Capital-allocation analysis
- Power BI data visualization
- Interpretation of possible implications for investors and management

The central theme is that strong performance in a high-return business can be diluted at the consolidated level when other businesses require substantial capital but generate comparatively lower returns.

## Business Problem

The project investigates the concern that ITC's ROE has moderated after increasing over the earlier years in the study period.

The key research question is:

**How does a declining ROE reflect possible inefficiencies in capital allocation and profitability, and what impact can it have on ITC's financial performance and investor perception?**

The report focuses particularly on the contrast between the strong profitability of the core cigarettes business and the comparatively lower returns and capital intensity associated with businesses such as Hotels and Paperboards & Packaging.

## Project Objectives

1. Understand the meaning and importance of Return on Equity.
2. Analyze ITC's ROE trend over the selected financial years.
3. Identify financial and business factors that may influence ROE.
4. Apply DuPont Analysis to break ROE into its main drivers.
5. Compare the performance and contribution of ITC's business segments.
6. Examine the relationship between ROE, share price, investor returns, and market valuation.
7. Develop recommendations to improve capital efficiency and long-term value creation.

## Scope of Analysis

The project covers:

- **FMCG:** Cigarettes and non-cigarette FMCG
- **Hotels**
- **Paperboards & Packaging**
- **Agri Business**

The analysis considers profitability, asset utilization, financial leverage, segment contributions, and capital allocation. The dashboard presents selected financial indicators and visual comparisons for FY2021–FY2025.

---

## Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visual analysis |
| Financial statements and annual reports | Source material for company financial information |
| Financial ratio analysis | Evaluate profitability and capital efficiency |
| DuPont Analysis | Decompose ROE into its underlying drivers |
| Segment analysis | Compare business-segment contributions |
| Data visualization | Communicate trends, comparisons, and findings |

The supplied project report identifies Power BI as the visualization tool. It does not document a separate programming language, database, or code-based data pipeline.

## Methodology and Workflow

The project follows a seven-stage workflow.

### 1. Data Collection

The report identifies the following secondary sources:

- ITC annual reports
- Financial statements
- Industry reports

### 2. Data Preparation

- Collect and organize the relevant financial information.
- Clean and structure the data for analysis.
- Prepare comparable figures across the selected financial years and business segments.

### 3. Financial Analysis

Analyze the financial indicators used in the dashboard, including:

- Return on Equity (ROE)
- Net Profit Margin
- Asset Turnover
- Financial Leverage
- Return on Capital Employed (ROCE)
- Return on Invested Capital (ROIC)
- Debt-to-Equity

### 4. DuPont Analysis

Break ROE into profitability, efficiency, and leverage components to understand the drivers of the company's return on shareholders' equity.

### 5. Visualization

Present the selected indicators and analysis in a Power BI dashboard using KPI cards, line charts, comparison charts, a waterfall-style breakdown, and a donut chart.

### 6. Insight Generation

- Identify the direction of ROE over time.
- Compare the performance of business segments.
- Examine the contribution of profitability and asset utilization.
- Consider how capital allocation may influence consolidated returns.

### 7. Recommendations

Translate the findings into strategic suggestions related to operating efficiency, investment discipline, and capital allocation.

---

## Financial Concepts

### Return on Equity (ROE)

ROE measures the profit generated in relation to shareholders' equity.

\[
ROE = \frac{\text{Net Income}}{\text{Average Shareholders' Equity}} \times 100
\]

A higher ROE can indicate more effective use of equity, although it should be interpreted alongside profitability, leverage, and business risk.

### DuPont Analysis

The project uses the three-factor DuPont framework:

\[
ROE = \text{Net Profit Margin} \times \text{Asset Turnover} \times \text{Equity Multiplier}
\]

Where:

- **Net Profit Margin** = Net Income / Revenue
- **Asset Turnover** = Revenue / Average Total Assets
- **Equity Multiplier** = Average Total Assets / Average Shareholders' Equity

The three components help distinguish whether ROE is being driven by profitability, asset-use efficiency, or financial leverage.

### Other Ratios Displayed

- **ROCE:** Indicates how effectively capital employed is used to generate operating returns.
- **ROIC:** Evaluates returns generated on invested capital.
- **Debt-to-Equity:** Compares debt financing with shareholders' equity.
- **Net Profit Margin:** Shows the share of revenue remaining as net profit.
- **Asset Turnover:** Measures revenue generated relative to the asset base.

*Note: The exact calculation conventions (for example, average versus closing balances and the treatment of exceptional items) should be checked against the underlying workbook or data model before reproducing the reported ratios.*

---

## Dashboard Walkthrough

The dashboard is titled **“ITC Limited – ROE Analysis & Capital Efficiency Dashboard.”** It includes financial-year and business-segment filters, KPI cards, analytical charts, an insight summary, and an impact panel.

If you add the dashboard screenshot to the repository, save it as `assets/itc-roe-dashboard.png` so the preview below renders on GitHub.

![ITC Limited ROE Analysis and Capital Efficiency Dashboard](assets/itc-roe-dashboard.png)

### Filters and KPI Cards

The dashboard provides filters for:

- Financial Year
- Business Segment

The FY2024–25 KPI cards show:

| Indicator | Dashboard value |
|---|---:|
| ROE | 27.90% |
| ROCE | 31.90% |
| ROIC | 35.40% |
| Net Profit Margin | 25.10% |
| Asset Turnover | 0.54x |
| Debt / Equity | 0.01x |

The cards also display comparisons with FY2023–24. These are dashboard-reported figures and should be interpreted using the definitions and source data in the project workbook.

### 1. ROE Trend

A line chart tracks ROE across five financial years:

| Financial year | ROE |
|---|---:|
| FY21 | 21.96% |
| FY22 | 25.89% |
| FY23 | 30.07% |
| FY24 | 28.36% |
| FY25 | 27.90% |

The chart shows ROE increasing through FY23, followed by moderation in FY24 and FY25.

### 2. ROE vs. ROCE vs. ROIC

A comparative line chart displays the movement of three return measures across FY21–FY25. It helps compare returns to equity with returns measured against capital employed and invested capital.

### 3. DuPont Analysis – ROE Breakdown

The FY25 visual presents the three-factor DuPont components:

- Net Profit Margin: 25.10%
- Asset Turnover: 0.54x
- Financial Leverage: 1.96x
- Displayed ROE: 27.90%

The purpose of this visual is to show how profitability, asset utilization, and leverage relate to ROE. Confirm the underlying calculations and rounding in the source workbook before using these displayed component values to independently reproduce ROE.

### 4. Segment Contribution

The dashboard compares revenue contribution and profit contribution for FY25.

| Business segment | Revenue contribution | Profit contribution |
|---|---:|---:|
| Cigarettes | 67% | 86% |
| FMCG | 17% | 8% |
| Hotels | 5% | 2% |
| Paperboards & Packaging | 8% | 3% |
| Agri Business | 3% | 1% |

The visual highlights the substantial profit contribution from cigarettes compared with the other displayed segments. Segment labels and percentages are reproduced from the dashboard.

### 5. Capital Allocation

A donut chart shows the dashboard's FY25 capital-allocation distribution:

| Business segment | Capital allocation |
|---|---:|
| Cigarettes | 49% |
| FMCG | 20% |
| Hotels | 10% |
| Paperboards & Packaging | 12% |
| Agri Business | 9% |

This view is intended to compare the distribution of capital across business segments. The precise definition of “capital employed” and the allocation methodology should be confirmed from the source data.

### 6. ROE vs. Share Price

A dual-series trend chart compares ROE with the share-price series shown in the dashboard.

| Financial year | ROE | Share price shown |
|---|---:|---:|
| FY21 | 21.96% | 208 |
| FY22 | 25.89% | 251 |
| FY23 | 30.07% | 440 |
| FY24 | 28.36% | 432 |
| FY25 | 27.90% | 413 |

The chart provides a visual comparison of the two trends. It does not, by itself, establish that changes in ROE caused changes in the share price.

### 7. Key Takeaways and Impact Panel

The dashboard summarizes potential implications for:

- Share price and valuation
- Investor returns
- Financing and capital costs
- Company reinvestment and growth
- Market position
- Employees and business operations

These are analytical interpretations presented in the project dashboard, rather than proof of a direct causal relationship.

---

## Key Findings

Based on the project report and the supplied dashboard:

1. **ROE increased through FY23 and then moderated.** The dashboard reports a peak of 30.07% in FY23 and 27.90% in FY25.
2. **The cigarettes business is a major profit contributor.** The FY25 dashboard shows 67% revenue contribution and 86% profit contribution for this segment.
3. **Other segments contribute a smaller share of displayed profit.** Hotels, Paperboards & Packaging, and Agri Business have lower profit contributions in the dashboard comparison.
4. **Profitability and asset utilization are important ROE drivers.** The report identifies lower margins and inefficient asset utilization in capital-intensive, lower-return segments as important contributors to pressure on consolidated ROE.
5. **Leverage is described as a comparatively minor driver.** The report's interpretation places greater emphasis on net profit margin and asset turnover.
6. **Capital allocation matters to long-term shareholder value.** The report recommends evaluating investment decisions based on the returns generated by each business.

## Recommendations

The project report proposes the following strategic directions:

- Improve operating efficiency in underperforming business segments.
- Explore asset-light operating models in the hotel business.
- Accelerate the growth and profitability of non-cigarette FMCG products.
- Apply stricter evaluation criteria to capital investment decisions.
- Improve utilization of existing assets.
- Balance long-term diversification with disciplined capital management.

These are recommendations arising from the project's analysis, not a statement that ITC has adopted or implemented them.

## Data Sources and Limitations

### Sources identified in the project report

- ITC annual reports
- Financial statements
- Industry reports

The dashboard footer additionally names Moneycontrol and Screener.in as sources.

### Limitations

- The analysis is based on secondary data.
- It does not capture real-time financial fluctuations.
- Forecasting is conceptual rather than predictive.
- The dashboard reflects the data and definitions used when the project was prepared.
- The report does not provide a complete data dictionary, detailed transformation log, or source-code listing.

For reproducibility, the repository should include the underlying dataset or workbook, source-period references, metric definitions, and any Power BI measures used to calculate the displayed indicators.

---

## Repository Structure

The following is a **suggested** structure for publishing the project. Adjust the names to match the files you actually upload.

```text
itc-roe-capital-efficiency/
│
├── README.md
│
├── assets/
│   └── itc-roe-dashboard.png
│
├── dashboard/
│   └── itc_roe_dashboard.pbix
│
├── data/
│   └── README.md
│
├── report/
│   └── Project Report.docx
│
└── sources/
    └── README.md
```

Only add files and folders that are actually part of your repository. The `.pbix`, dataset, and source-code files were not included with the materials used to prepare this README.


## Future Enhancements

The project report identifies several possible extensions:

- Integrate more granular segment-level financial data.
- Add deeper cost-structure and operating-efficiency analysis.
- Benchmark ITC against relevant industry peers.
- Introduce scenario analysis for alternative capital-allocation decisions.
- Connect the dashboard to regularly updated financial data sources.
- Explore machine-learning methods for forecasting ROE, with suitable historical data and validation.
- Add automated refresh and monitoring for key financial indicators.

These are proposed future enhancements; they are not described as completed project features.

---

## Disclaimer

This repository documents an academic financial-analysis project. The observations and recommendations are for educational and analytical purposes only and should not be treated as investment advice. Financial figures and conclusions should be checked against the original company disclosures and the project's underlying data before being used for investment decisions.
