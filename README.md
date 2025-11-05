# Meta-Ad-Performance-DashBoard
# Meta Data Power BI Project

This repository contains the **Meta Data Power BI Project**, a comprehensive analytical dashboard built using Power BI. The `.pbix` file — **Meta data Power bi project.pbix** — contains data modeling, KPI calculations, and interactive visualizations designed to uncover key business insights.

---

## 📘 Project Overview

The project focuses on transforming raw metadata into meaningful insights using Power BI. It involves cleaning, transforming, and visualizing data to highlight business KPIs such as **Revenue**, **Profit Margin**, **Sales Growth**, and **Customer Performance**.

### Objectives:

* Analyze key metrics and business performance indicators.
* Design a visually appealing and interactive Power BI dashboard.
* Enable data-driven decision-making through KPI-based insights.
* Implement filters, slicers, and drill-down features for detailed exploration.

---

## 📊 Key Performance Indicators (KPIs)

The Power BI file tracks and visualizes multiple KPIs to monitor business performance efficiently. Below are the main KPIs included:

### 1. **Total Sales**

* Formula: `SUM(Sales Amount)`
* Represents overall revenue generated from transactions.

### 2. **Total Profit**

* Formula: `SUM(Profit)`
* Shows total profit after deducting costs.

### 3. **Profit Margin (%)**

* Formula: `(SUM(Profit) / SUM(Sales Amount)) * 100`
* Measures profitability percentage across all transactions.

### 4. **Total Quantity Sold**

* Formula: `SUM(Quantity)`
* Tracks total units sold across categories.

### 5. **Average Order Value (AOV)**

* Formula: `SUM(Sales Amount) / DISTINCTCOUNT(Order ID)`
* Represents the average transaction size.

### 6. **Category-wise Sales**

* Visualizes contribution of each product category to overall revenue.

### 7. **Monthly / Yearly Sales Trend**

* Displays performance trend over time to identify seasonality or growth patterns.

### 8. **Top Performing Products**

* Identifies products contributing the highest to revenue and profit.

### 9. **Customer Contribution**

* Highlights top customers and their impact on sales volume and profitability.

---

## 🧠 Dashboard Creation Process

1. **Data Import**

   * Imported dataset from Excel/CSV into Power BI using the `Get Data` feature.

2. **Data Cleaning & Transformation (Power Query)**

   * Removed duplicates and null values.
   * Renamed inconsistent column names.
   * Derived new columns such as *Profit Margin* and *AOV*.

3. **Data Modeling**

   * Established relationships between tables (e.g., Sales ↔ Customers ↔ Products).
   * Defined calculated measures and DAX formulas for KPIs.

4. **Visualization Design**

   * Created KPI cards for quick overview.
   * Used clustered bar charts, line charts, and donut charts.
   * Implemented slicers for Date, Category, and Product filtering.
   * Enabled drill-downs and interactive tooltips.

5. **Formatting & Layout**

   * Applied consistent theme colors and fonts.
   * Organized visuals into logical sections.
   * Added title, legends, and filters pane for better usability.

6. **Testing & Validation**

   * Verified calculations and cross-filter behavior.
   * Checked dashboard responsiveness and filter interactivity.
🏁Conclusion

The Meta Data Power BI Project effectively demonstrates how raw business data can be transformed into meaningful insights through powerful visualizations and KPI-driven analysis. By integrating data cleaning, modeling, and interactive dashboards, the project provides a complete end-to-end business intelligence solution. It enhances decision-making efficiency, supports performance tracking, and sets a solid foundation for future data-driven improvements.
