# UPI Ecosystem Intelligence & Performance Analytics

**An end-to-end Business Intelligence project analysing India's UPI application ecosystem using Python and Power BI.**

## Project Overview

This project analyses NPCI's monthly UPI application-wise statistics from **January 2025 to October 2026** to understand ecosystem growth, application performance, market share and competitive concentration.

## Objectives

- Analyse monthly UPI transaction volume and value.
- Identify top-performing UPI applications.
- Compare PSP, TPAP and PPI categories.
- Evaluate application market share.
- Measure market concentration using CR3, CR5 and HHI.
- Develop an interactive Power BI dashboard.

## Tech Stack

`Python` `Pandas` `NumPy` `Power BI` `DAX`

## Project Workflow

1. Data collection from NPCI.
2. Data ingestion and cleaning using Python.
3. Exploratory Data Analysis (EDA).
4. Data modelling and DAX development.
5. Interactive dashboard development.
6. Business insights and performance analysis.

## Interactive Power BI Dashboard

Explore the interactive dashboard through Power BI Service:

**[View UPI Ecosystem Analytics Dashboard](https://app.powerbi.com/view?r=eyJrIjoiOThkZDc0MmMtNjc2ZC00YjdjLWJkN2QtYTFmMmQ1ZDE1MzllIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)**


## Dashboard Preview

### 1. UPI at a Glance
![UPI Overview](screenshots/Ecosystem%20Level.png)

### 2. Application Analysis
![Application Analysis](screenshots/Application%20Level.png)

## Key Metrics

- Total Transaction Volume and Value
- Average Ticket Size (ATS)
- MoM and YoY Growth
- Application Market Share
- CR3 and CR5
- Herfindahl-Hirschman Index (HHI)

## Data Source

**National Payments Corporation of India (NPCI)**  
https://www.npci.org.in/

Reporting period: January 2025 – October 2026 (22 months).

## Methodology Notes

- Total Volume = CI + B2C + B2B.
- Total Value = CI + B2C + B2B.
- On-us and NPCI Total fields are excluded.
- Application categories use a project-defined classification heuristic.
- Others is treated as an aggregate category, not an individual application.

## Repository Structure

```text
UPI-Ecosystem-Intelligence-Analytics/
├── notebooks/
├── powerbi/
├── screenshots/
├── README.md
```

## Future Scope

- Automated monthly data ingestion.
- Geographical and bank-wise analysis.
- Application growth forecasting.
- Advanced performance benchmarking.

---
