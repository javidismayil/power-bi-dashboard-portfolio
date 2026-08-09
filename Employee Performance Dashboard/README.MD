# Employee Loan Sales Performance Dashboard

## 📊 Project Overview

This project is a Power BI dashboard developed during my professional experience in the banking sector.

The dashboard was designed to monitor and analyze employees' loan sales performance and provide management with a centralized view of key sales KPIs.

In the original production environment, the dashboard was deployed through **Power BI Report Server** within the bank's internal infrastructure. Authorized employees could access the report through the bank's local network based on their access permissions.

The production dashboard was connected to the bank's internal **Data Warehouse (DWH)** and provided up-to-date information for performance monitoring and management reporting.

---

## 🎯 Business Objective

The main objective of the dashboard was to provide management and authorized business users with an efficient way to monitor employee loan sales performance.

The dashboard supported:

- Employee-level loan sales performance monitoring
- KPI tracking and performance evaluation
- Comparison of employees based on sales results
- Identification of top-performing and underperforming employees
- Analysis of loan sales trends
- Interactive filtering and performance exploration
- Data-driven management and performance decisions

---

## 🏗️ Original Production Architecture

The original solution operated within the bank's internal infrastructure.

The reporting workflow can be summarized as:

**Bank Data Sources → Data Warehouse (DWH) → SQL Data Preparation → Power BI → Power BI Report Server → Authorized Internal Users**

The dashboard was connected to the bank's internally developed Data Warehouse, where banking data was prepared and structured for analytical and reporting purposes.

Power BI was used as the reporting and visualization layer, while **Power BI Report Server** was used to publish and distribute the dashboard securely within the bank's local environment.

Access to the production report was restricted to authorized users within the organization.

---

## 🔄 Data & Reporting Workflow

In the original production environment:

1. Banking data was collected and stored within the internal Data Warehouse.
2. SQL queries were used to extract and prepare the required analytical datasets.
3. The prepared data was consumed by Power BI.
4. Business logic, KPIs, and analytical measures were implemented within the reporting layer.
5. The dashboard was published to Power BI Report Server.
6. Authorized users could access the report through the bank's internal network.

This architecture allowed business users to monitor updated loan sales performance through a centralized reporting environment.

---

## 📈 Key Analytical Areas

The dashboard focuses on:

- Employee Loan Sales Performance
- Employee Performance Comparison
- Performance Ranking
- Target / Performance Monitoring
- Management Reporting
- Interactive Business Analysis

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

---

## 🔐 Data Privacy & Portfolio Version

> **Important:** This repository does not contain real customer, employee, or confidential banking data.

The original dashboard was developed for use within the bank's internal infrastructure and worked with internal Data Warehouse sources.

For confidentiality and data privacy purposes, the portfolio version has been modified before publication.

The following changes were made:

- Real banking data was completely removed.
- Customer and employee information was removed or replaced.
- Names, identifiers, labels, and sensitive business information were anonymized or replaced with synthetic values.
- Original database connections were removed.
- All production SQL queries were removed.
- Direct connections to the bank's Data Warehouse were removed.
- CSV files containing synthetic/demo data are used instead of the original SQL-based data sources.

Therefore, the data and results presented in this repository are intended **only for portfolio and demonstration purposes** and do not represent actual bank records, employees, customers, or business results.

---

## 🧩 Portfolio Architecture

To make the project publicly shareable while preserving the analytical structure, the portfolio version uses a simplified architecture:

**Synthetic CSV Data → Power Query → Power BI Data Model → DAX / KPIs → Dashboard**

This allows the dashboard design, analytical logic, data modeling approach, and reporting capabilities to be demonstrated without exposing confidential banking infrastructure or data.

---

## 💼 Business Context

This project represents a real-world banking analytics and business intelligence use case that I worked on during my professional experience.

Unlike a tutorial or sample dashboard, the original solution was designed for an actual business reporting requirement and was deployed within a controlled enterprise environment.

The public portfolio version preserves the project's analytical concept and dashboard structure while ensuring that confidential data, SQL logic, database connections, and internal infrastructure details are not exposed.

---

## 📸 Dashboard Preview

Add dashboard screenshots here.

![Dashboard Preview](images/dashboard-preview.png)

---

## 📌 Disclaimer

This repository is a sanitized portfolio representation of a professional banking analytics project.

It does not contain proprietary source code, production SQL queries, credentials, internal database structures, confidential banking data, or personally identifiable information.

All publicly available data in this repository is synthetic or anonymized and is provided solely to demonstrate Power BI, data modeling, KPI development, and business intelligence capabilities.
