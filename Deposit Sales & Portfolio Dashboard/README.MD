# Deposit Sales & Portfolio Performance Dashboard

## 📊 Project Overview

This project is a Power BI dashboard developed during my professional experience in the banking sector.

The dashboard was designed to monitor and analyze the bank's deposit sales and deposit portfolio performance through a centralized reporting environment.

In the original production environment, the dashboard was deployed through **Power BI Report Server** within the bank's internal infrastructure. Authorized employees could access the report through the bank's local network based on their access permissions.

The dashboard was connected to the bank's internal **Data Warehouse (DWH)**, allowing updated deposit data to flow into the reporting layer and reflect the bank's current deposit performance.

The main purpose of the dashboard was to provide business teams and management with a clear view of deposit sales activity, portfolio development, product performance, and key deposit-related KPIs.

---

## 🎯 Business Objective

The main objective of this dashboard was to provide management and authorized business users with an efficient way to monitor deposit performance across different dimensions.

The dashboard supported:

- Monitoring total deposit sales amount
- Monitoring the number of new deposit sales
- Tracking total deposit portfolio amount
- Tracking the number of active deposit portfolios
- Analyzing monthly deposit sales trends
- Analyzing deposit portfolio growth over time
- Comparing performance across branches
- Evaluating deposit products and customer segments
- Analyzing deposits by currency
- Monitoring deposit term and interest-rate ranges
- Supporting data-driven deposit management decisions

---

## 📈 Key Performance Indicators

The dashboard includes several core deposit KPIs:

- **Deposit Sales Count**
- **Deposit Sales Amount**
- **Deposit Portfolio Count**
- **Deposit Portfolio Amount**

These KPIs provide a high-level view of both newly generated deposit business and the existing deposit portfolio.

---

## 📊 Analytical Views

The dashboard includes monthly trend analyses for:

- Deposit sales amount
- Deposit sales count
- Deposit portfolio amount
- Deposit portfolio count

These views allow users to identify changes in deposit activity over time and monitor portfolio development.

---

## 🎛️ Interactive Filters

Users can analyze deposit performance using multiple business dimensions, including:

- Date
- Branch
- Deposit product type
- Customer type
- Currency
- Deposit term
- Interest rate

These filters allow business users to move from a high-level management view to more detailed segment-level analysis.

---

## 🏗️ Original Production Architecture

The original solution operated within the bank's internal infrastructure.

The reporting workflow can be summarized as:

**Bank Data Sources → Data Warehouse (DWH) → SQL Data Preparation → Power BI → Power BI Report Server → Authorized Internal Users**

The bank's internal Data Warehouse served as the primary analytical data source.

Deposit-related data was extracted and prepared using SQL-based workflows and then consumed by Power BI for analytical modeling, KPI calculation, and visualization.

The completed dashboard was published through **Power BI Report Server**, allowing authorized business users and management to access the report securely within the bank's local environment.

---

## 🔄 Data & Reporting Workflow

In the original production environment:

1. Deposit-related data was collected from internal banking systems.
2. The data was integrated into the bank's Data Warehouse.
3. SQL queries were used to prepare analytical datasets required for deposit reporting.
4. The prepared data was loaded into the Power BI reporting layer.
5. Business KPIs, filters, and analytical views were implemented in Power BI.
6. The report was published to Power BI Report Server.
7. Authorized users accessed the dashboard through the bank's internal network.
8. Updated DWH data was reflected in the reporting environment through the configured data refresh process.

This architecture allowed the dashboard to provide an up-to-date view of the bank's deposit sales and portfolio performance.

---

## 💼 Business Use Cases

The dashboard could be used to answer questions such as:

- How much deposit volume has been generated during the selected period?
- How many new deposits were opened?
- How is the total deposit portfolio changing over time?
- Which branches are contributing most to deposit performance?
- Which deposit products have the highest volume?
- How does performance differ across customer segments?
- Which currencies represent the largest share of the deposit portfolio?
- How do deposit term and interest-rate ranges affect portfolio composition?
- Is the deposit portfolio growing or declining over time?

---

## 🛠️ Tools & Technologies

- Power BI
- Power BI Report Server
- DAX
- Power Query
- SQL
- Data Warehouse (DWH)
- Data Modeling
- ETL / Data Preparation
- KPI Development
- Data Visualization
- Banking Analytics
- Deposit Analytics

---

## 🔐 Data Privacy & Portfolio Version

> **Important:** This repository does not contain real customer data, confidential banking data, production SQL code, or internal database connections.

The original dashboard was developed for use within the bank's internal infrastructure and was connected to the internal Data Warehouse.

Before publishing the project as part of this portfolio, the production version was sanitized to protect confidential information.

The following changes were made:

- Real banking data was removed.
- Customer information and identifiers were removed or anonymized.
- Internal branch, product, and business identifiers were replaced where necessary.
- Production database connections were removed.
- All original SQL queries were removed.
- Direct connections to the bank's Data Warehouse were removed.
- Confidential internal infrastructure details were excluded.
- CSV files containing synthetic/demo data are used instead of the original SQL-based data sources.

Therefore, all data presented in this repository is synthetic or anonymized and is intended solely for demonstration and portfolio purposes.

The displayed values do not represent actual bank performance or real customer information.

---

## 🧩 Portfolio Architecture

To make the project publicly shareable while preserving the analytical structure, the portfolio version uses the following simplified architecture:

**Synthetic CSV Data → Power Query → Power BI Data Model → DAX Measures → Dashboard**

This approach preserves the reporting logic, analytical concept, KPI structure, and dashboard design without exposing confidential banking data or internal systems.

---

## 💡 Project Value

This project demonstrates experience with a real-world banking Business Intelligence use case rather than a tutorial-based dashboard.

The original solution combined:

- Enterprise banking data
- Data Warehouse integration
- SQL-based analytical data preparation
- Power BI data modeling
- DAX-based KPI development
- Interactive business reporting
- Power BI Report Server deployment
- Internal access-controlled reporting

The portfolio version demonstrates the same analytical and reporting approach while maintaining full confidentiality.

---

## 📸 Dashboard Preview

![Deposit Sales & Portfolio Dashboard](images/deposit-dashboard.png)

---

## 📌 Disclaimer

This repository is a sanitized portfolio representation of a professional banking analytics project.

It does not contain proprietary source code, production SQL queries, credentials, real customer information, confidential banking data, or internal database connections.

All publicly available data is synthetic or anonymized and is provided only to demonstrate Power BI, data modeling, KPI development, reporting architecture, and banking analytics capabilities.
