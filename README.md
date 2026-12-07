# End-to-End FMCG Sales & Operations Analytics

## 📌 Project Overview
An end-to-end retail data analytics project analyzing sales performance, order fulfillment, inventory health, and regional operations across an FMCG distribution network.

## 🧰 Tech Stack
- **Database & Querying:** MySQL, MySQL Workbench (`fmcg_db`)
- **BI & Visualization:** Power BI Desktop, Tableau, Microsoft Excel
- **Techniques:** Relational Schema Modeling, ETL Data Cleaning, SQL QA Validation, DAX Measures, Interactive Slicers

## 🗂️ Data Architecture (9 Relational Tables)
- **Fact & Operational Tables:** `Sales_Transactions`, `Deliveries`, `Inventory`
- **Dimension & Master Tables:** `Customer_Master`, `Products_Master`, `Store_Master`, `Supplier_Management`, `Sales_Reps`, `Promotions`

## 🔄 Workflow
1. **Database Modeling & Ingestion:** Designed normalized tables in MySQL (`01_schema_ddl.sql`) and loaded raw CSV datasets (`02_load_data.sql`) while resolving formatting and whitespace anomalies.
2. **Data Quality & QA Validation:** Authored SQL validation checks (`05_validation_summary.sql`) to audit row counts, referential integrity, null values, and revenue calculations.
3. **KPI Computation:** Built SQL aggregation queries (`06_kpi_queries.sql`) to benchmark Net Sales, Order Volume, Delivery SLA status, and Category contribution.
4. **Executive Dashboarding:** Connected Power BI, Tableau, and Excel to build interactive dashboards with dynamic slicers, KPI cards, and regional/category breakdowns.

## 📸 Dashboard Previews
### Power BI Executive Dashboard
![Power BI Dashboard](screenshots/powerbi_dashboard.png)

### Tableau Executive Dashboard
![Tableau Dashboard](screenshots/tableau_dashboard.png)

### Excel Sales Dashboard
![Excel Dashboard](screenshots/excel_dashboard.png)
