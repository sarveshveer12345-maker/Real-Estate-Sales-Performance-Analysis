
# Real Estate Sales Performance Analysis | Tableau

An interactive Business Intelligence project developed using Tableau to analyse real estate sales performance, inventory availability, booking trends and payment collections across five residential projects in Bengaluru.

The project transforms structured operational data into interactive dashboards and business insights to support sales performance monitoring, inventory analysis and financial reporting.

![Real Estate Sales Data Source Preview](Real_Estate_Sales_Data_Source_Preview.png)

---

## Project Overview

**Project Name:** Real Estate Sales Performance Analysis

**Domain:** Real Estate | Business Intelligence | Data Analytics

**Tools:** Tableau Desktop, Microsoft Excel

**Project Type:** Interactive Dashboard Development and Business Performance Analysis

**Projects Analysed:** 5 Residential Projects

**Dataset:** 6 Related Tables

**Reporting Period:** Lead, site-visit and booking activity: 2025. Payment transactions: 25 February 2025 to 22 May 2026. Refund transactions: 15 May to 15 December 2025.

---

### Business Objective

To develop an interactive analytical solution that evaluates real estate sales and operational performance by analysing lead generation, site visits, bookings, inventory availability, payment collections and refunds.

The project aims to identify performance trends, compare project-level results, monitor key business metrics and provide actionable insights to support business decision-making.

---

## Project Files

| File | Description |
|---|---|
| `Real_Estate_Sales_Data_Source.xlsx` | Excel workbook containing six structured source tables |
| `Real_Estate_Sales_Market_Performance_Analysis.twbx` | Packaged Tableau workbook containing three interactive dashboards and supporting worksheets |
| `Inventory_Project_Analysis_Dashboard.png` | Inventory and project analysis dashboard preview |
| `Payment_Collection_Analysis_Dashboard.png` | Payment and collection analysis dashboard preview |
| `Sales_Performance_Analysis_Dashboard.png` | Sales performance analysis dashboard preview |
| `Real_Estate_Sales_Data_Source_Preview.png` | Preview of the six-table Excel data source |

---

## Tools & Technologies

- **Tableau Desktop:** Interactive dashboard development and data visualisation.
- **Microsoft Excel:** Data preparation, source table management and data validation.
- **Tableau Calculated Fields:** KPI development and business metric calculations.
- **Tableau Relationships:** Connecting multiple logical tables.
- **Dashboard Filters:** Interactive project-level analysis.
- **Dashboard Actions:** Chart-to-chart filtering and interactive dashboard exploration.
- **Data Quality Checks:** Identifying inconsistencies and reporting limitations.

---

## Dataset Structure

The analysis uses six related tables containing simulated operational records for five residential apartment projects.

| Table | Description |
|---|---|
| `Project_Master` | Project details, identifiers and locations |
| `Inventory` | Unit details, configuration, area, pricing and availability status |
| `Leads` | Customer lead records, dates and lead status |
| `Site_Visits` | Site visit records linked to leads and projects |
| `Bookings` | Booking records, booking dates, status and booking values |
| `Payments` | Payment transactions, dates, amounts and payment status |

### Dataset Summary

| Metric | Value |
|---|---:|
| Residential Projects | 5 |
| Total Inventory | 250 |
| Total Leads | 1,000 |
| Total Site Visits | 620 |
| Total Bookings | 105 |
| Confirmed Bookings | 90 |
| Cancelled Bookings | 15 |
| Payment Transactions | 288 |

**Reporting Period:** Lead, site-visit and booking activity covers 2025. Payment records extend from 25 February 2025 to 22 May 2026, while refund records are dated between 15 May and 15 December 2025.

### Projects Analysed

1. Greenview Heights – Hoskote
2. Lakefront Residency – Whitefield
3. Oakwood Enclave – Sarjapur
4. Sunrise Meadows – Electronic City
5. Maple Square – Thanisandra

**Data Model:** The six logical tables are connected using Tableau relationships:

- `Project_Master` → `Inventory`
- `Project_Master` → `Leads`
- `Project_Master` → `Bookings`
- `Leads` → `Site_Visits`
- `Bookings` → `Payments`

The relational structure preserves the individual table-level detail and supports analysis across different operational processes.

---

## Dashboard Analysis

The project contains three interactive Tableau dashboards designed to evaluate different aspects of real estate business performance.

### 1. Sales Performance Analysis Dashboard

**Objective:** Analyse lead generation, site visit activity, booking performance and sales conversion across projects.

**Key Performance Indicators**

| KPI | Value |
|---|---:|
| Total Leads | 1,000 |
| Total Site Visits | 620 |
| Total Bookings | 105 |
| Confirmed Bookings | 90 |
| Lead-to-Confirmed-Booking Reporting Ratio | 9.00% |

**Visualisations**

- Monthly Leads Trend
- Monthly Site Visits Trend
- Project-wise Sales Performance
- Booking Status Distribution
- Monthly Confirmed Bookings

**Business Analysis**

- Monthly lead generation and site visit trends.
- Project-level booking performance comparison.
- Confirmed and cancelled booking distribution.
- Monthly confirmed booking activity.
- Lead-to-confirmed-booking reporting ratio. 

![Sales Performance Analysis Dashboard](Sales_Performance_Analysis_Dashboard.png)

---

### 2. Inventory & Project Analysis Dashboard

**Objective:** Evaluate inventory availability, apartment configuration and project-wise unit distribution.

**Key Performance Indicators**

| KPI | Value |
|---|---:|
| Total Inventory | 250 |
| Available Units | 160 |
| Booked Units | 90 |
| Availability Rate | 64.00% |

**Visualisations**

- Inventory Availability by Project
- Average Unit Size by Configuration
- Unit Mix by Configuration
- Overall Inventory Status

**Business Analysis**

- Available versus booked inventory across projects.
- Distribution of 1BHK, 2BHK and 3BHK configurations.
- Average apartment size by configuration.
- Project-level inventory availability comparison.

![Inventory & Project Analysis Dashboard](Inventory_Project_Analysis_Dashboard.png)

---

### 3. Payment & Collection Analysis Dashboard

**Objective:** Analyse payment collections, outstanding balances, gross collection performance and refund activity.

**Key Performance Indicators**

| KPI | Value |
|---|---:|
| Confirmed Booking Value | ₹71.21 Cr |
| Gross Payment Received | ₹31.07 Cr |
| Net Payment Collections | ₹30.73 Cr |
| Outstanding Balance | ₹40.14 Cr |

**Visualisations**

- Project-wise Payment Collections
- Monthly Payment Collections
- Outstanding Balance by Project
- Gross Payment Collection Rate by Project
- Refund Analysis by Project
- Monthly Refund Trend

**Business Analysis**

- Project-level payment collection comparison.
- Monthly payment transaction trends.
- Outstanding balance distribution across projects.
- Gross collection rate comparison.
- Project-wise and monthly refund analysis.

![Payment & Collection Analysis Dashboard](Payment_Collection_Analysis_Dashboard.png)

---

## Key Business Insights

### Sales Performance

- 1,000 leads generated 620 recorded site visits.
- 105 bookings were recorded, comprising 90 confirmed and 15 cancelled bookings.
- Overall booking confirmation rate: **85.71%**.
- Overall cancellation rate: **14.29%**.
- Lead-to-confirmed-booking reporting ratio: **9.00%**.

### Project-wise Performance

| Project | Confirmed Bookings | Lead-to-Confirmed-Booking Reporting Ratio | Gross Collection Rate |
|---|---:|---:|---:|
| Oakwood Enclave | 25 | 13.37% | 51.15% |
| Greenview Heights | 13 | 6.05% | 33.35% |
| Lakefront Residency | 16 | 8.84% | 45.23% |
| Sunrise Meadows | 15 | 6.98% | 43.12% |
| Maple Square | 21 | 10.40% | 39.39% |

- Oakwood Enclave recorded the highest confirmed bookings and strongest lead-to-booking reporting ratio.
- Greenview Heights recorded the lowest lead-to-booking reporting ratio and gross collection rate.
- Lakefront Residency recorded the lowest booking confirmation rate at 76.19% and the highest cancellation rate at 23.81%.
- Sunrise Meadows recorded the highest site visit count with 148 visits.
- Maple Square recorded the highest outstanding balance at approximately ₹10.86 Cr.

### Inventory Performance

- Total inventory: 250 units.
- Available inventory: 160 units.
- Booked inventory: 90 units.
- Overall availability rate: 64.00%.
- Each residential project contains 50 inventory units.
- Oakwood Enclave has 25 available and 25 booked units.

### Financial Performance

- Confirmed booking value: ₹71.21 Cr.
- Gross payment received: ₹31.07 Cr.
- Total refunds: ₹33.81 lakh.
- Net payment collections: ₹30.73 Cr.
- Outstanding balance: ₹40.14 Cr.
- Gross payment collection rate: 43.63%.
- Outstanding balance rate: 56.37%.

### Refund Analysis

- Lakefront Residency recorded the highest refund amount at approximately ₹12.11 lakh.
- Maple Square recorded approximately ₹6.87 lakh in refunds.
- Total recorded refund transactions amounted to ₹33.81 lakh.

---

## Business Recommendations

Based on the analysis, the following areas require further attention:

1. **Lead Conversion Improvement:** Review lead qualification and follow-up processes for projects with lower lead-to-booking ratios.

2. **Booking Cancellation Monitoring:** Investigate cancellation patterns and identify potential reasons for booking drop-offs.

3. **Inventory Planning:** Monitor available inventory by project and configuration to support sales planning.

4. **Collection Performance:** Review projects with lower gross collection rates and higher outstanding balances.

5. **Refund Monitoring:** Investigate refund transactions and improve reconciliation with original receipts.

6. **Data Quality Improvement:** Strengthen consistency between lead, booking and payment records to improve reporting accuracy.

---

## Data Quality Checks & Limitations

Data quality validation was considered throughout the analysis. Identified limitations are disclosed rather than assuming that all records are fully verified.

### Lead–Project Mismatch

- 83 booking records contain mismatches between the lead's `Project_ID` and the booking's `Project_ID`.
- The current lead check verifies whether the `Lead_ID` exists.
- It does not independently validate whether the lead and booking belong to the same project.
- The reasons for these mismatches have not been verified.

### Refund Matching

- 15 refunded transactions do not have verified matching original Received token transactions.
- Original receipt records have not been independently verified.
- Refund analysis represents recorded refund amounts, not confirmed refund-to-receipt matches.

### Payment Reconciliation

- Payment amount reconciliation remains unverified.
- Payment records should not be interpreted as fully reconciled financial statements.

### Outstanding Balance

- Calculated as confirmed booking value less gross payment received.
- Verified payment due dates are unavailable.
- Outstanding balances cannot therefore be classified as overdue amounts.

### Lead Attribution

- Lead-to-confirmed-booking performance is expressed as a project-level reporting ratio.
- Due to the 83 lead-project mismatches, it should not be interpreted as verified individual customer conversion attribution.

**Data Disclaimer:** All operational project, customer, inventory, booking and payment records are simulated for educational and portfolio purposes. Project names and Bengaluru locality references are used for analytical demonstration and do not represent verified transactions of actual developers.

---

## How to Explore the Project

1. Download `Real_Estate_Sales_Market_Performance_Analysis.twbx`.
2. Open the packaged workbook using Tableau Desktop.
3. Explore the three dashboards: Sales Performance, Inventory & Project Analysis, and Payment & Collection Analysis.
4. Use the Project Name filters to compare individual projects.
5. Select chart elements to explore related metrics through interactive dashboard actions.
6. Review the Excel data-source workbook to understand the six-table data structure.

---

## Repository Structure

```text
Real-Estate-Sales-Performance-Analysis/
│
├── README.md
├── Real_Estate_Sales_Data_Source.xlsx
├── Real_Estate_Sales_Market_Performance_Analysis.twbx
├── Inventory_Project_Analysis_Dashboard.png
├── Payment_Collection_Analysis_Dashboard.png
├── Sales_Performance_Analysis_Dashboard.png
└── Real_Estate_Sales_Data_Source_Preview.png
```

---

## Conclusion

This project demonstrates practical application of Tableau for real estate business intelligence and performance reporting.

It covers the complete analytical workflow across sales performance, inventory management and payment collections through structured data modelling, calculated fields, KPI development, interactive filters and dashboard visualisations.

The project also highlights the importance of data validation, transparent metric definitions and business-focused interpretation when developing analytical solutions.

---

## Related Project

**Excel Project – Real Estate Sales & Market Intelligence MIS**

[View Real Estate Sales & Market Intelligence MIS on GitHub](https://github.com/sarveshveer12345-maker/Real-Estate-Sales-Market-Intelligence-MIS)

The related Excel project focuses on MIS reporting, Excel-based analysis, data validation, operational reporting and real estate market intelligence.

---

**Author:** Sarvesh Vernekar

**Skills Demonstrated:** Tableau | Data Modelling | Data Analysis | Dashboard Development | KPI Reporting | Business Intelligence | Data Validation
