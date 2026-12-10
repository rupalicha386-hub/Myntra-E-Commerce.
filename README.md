# Myntra-E-Commerce.



# 🛍️ Myntra E-Commerce Sales & Product Analytics Dashboard

<div align="center">

# 📊 POWER BI PROJECT

**SALES OVERVIEW | PRODUCT ANALYSIS**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-purple)
![Status](https://img.shields.io/badge/Project-Completed-success)

</div>

---

## 🌟 Project Overview

This project is an interactive Myntra E-Commerce Dashboard developed using Microsoft Power BI.

It analyses sales performance, orders, brand revenue, product categories, customer segments and product inventory through interactive slicers, KPI cards, charts and tables.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard creation |
| Power Query | Data transformation |
| Data Modelling | Data relationships |
| DAX | Measures and calculations |
| Data Visualization | Charts and reports |

---

# 💜 PAGE 1 — SALES OVERVIEW

## 🎛️ Interactive Slicers

| Slicer | Field | Purpose |
|---|---|---|
| Brand Name | Brand_Name | Filter brands |
| Category | Category | Filter product categories |
| City Tier | City_Tier | Filter city tiers |

## 💳 KPI Cards

| Card | Calculation |
|---|---|
| Order_ID Card | PBIX configuration: Min aggregation; visual label: Count of Order_ID |
| Total Revenue | Sum of Net_Revenue |

## 📊 Sales Overview — Chart Layout

```mermaid
flowchart TB
    A["💜 SALES OVERVIEW DASHBOARD"]:::heading

    subgraph FILTERS["🎛️ INTERACTIVE FILTERS"]
      direction LR
      B["Brand Name"]:::purple
      C["Category"]:::blue
      D["City Tier"]:::pink
    end

    subgraph KPIS["💳 KPI CARDS"]
      direction LR
      E["📦 Order_ID Card"]:::orange
      F["💰 Total Revenue"]:::green
    end

    subgraph CHARTS["📊 SALES CHARTS"]
      direction LR
      G["📊 Brand-wise Orders<br/>Column Chart"]:::blue
      H["📊 Category-wise Orders<br/>Column Chart"]:::purple
      I["🍩 City-Tier Orders<br/>Donut Chart"]:::pink
      J["🍩 Gender-wise Revenue<br/>Donut Chart"]:::green
    end

    A --> FILTERS
    FILTERS --> KPIS
    KPIS --> CHARTS

    classDef heading fill:#312E81,color:#FFFFFF,stroke:#312E81,stroke-width:2px
    classDef purple fill:#EDE9FE,color:#4C1D95,stroke:#8B5CF6
    classDef blue fill:#DBEAFE,color:#1E40AF,stroke:#3B82F6
    classDef pink fill:#FCE7F3,color:#9D174D,stroke:#EC4899
    classDef orange fill:#FFEDD5,color:#9A3412,stroke:#F97316
    classDef green fill:#DCFCE7,color:#166534,stroke:#22C55E
```

## 📈 Chart Details

| Chart | Chart Type | Axis / Legend | Values |
|---|---|---|---|
| Brand-wise Orders | Column Chart | Brand_Name | Count of Order_ID |
| Category-wise Orders | Column Chart | Category | Count of Order_ID |
| City-Tier Analysis | Donut Chart | City_Tier | Count of Order_ID |
| Gender-wise Revenue | Donut Chart | Gender | Sum of Net_Revenue |

---

# 💙 PAGE 2 — PRODUCT ANALYSIS

## 🎛️ Interactive Slicer

| Slicer | Field | Purpose |
|---|---|---|
| City Tier | City_Tier | Filter product analysis |

## 💳 KPI Cards

| Card | Measure |
|---|---|
| Total Orders | Total Orders |
| Total Products | Total Products |

## 📊 Product Analysis — Chart Layout

```mermaid
flowchart TB
    A["💙 PRODUCT ANALYSIS DASHBOARD"]:::heading

    subgraph FILTER["🎛️ FILTER"]
      B["City Tier"]:::purple
    end

    subgraph KPI["💳 KPI CARDS"]
      direction LR
      C["📦 Total Orders"]:::orange
      D["🛍️ Total Products"]:::green
    end

    subgraph CHARTS["📊 PRODUCT CHARTS"]
      direction LR
      E["🍩 SKU Count<br/>Donut Chart"]:::pink
      F["📊 Brand Revenue<br/>Clustered Bar Chart"]:::blue
      G["📊 Size-wise Stock<br/>Column Chart"]:::purple
      H["🥧 Gender-wise Inventory<br/>Pie Chart"]:::orange
      I["📊 Season-wise Size<br/>Clustered Column Chart"]:::green
      J["🍩 Order Status<br/>Donut Chart"]:::pink
    end

    K["📋 Product Revenue Table"]:::table

    A --> FILTER
    FILTER --> KPI
    KPI --> CHARTS
    CHARTS --> K

    classDef heading fill:#1E3A8A,color:#FFFFFF,stroke:#1E3A8A,stroke-width:2px
    classDef purple fill:#EDE9FE,color:#4C1D95,stroke:#8B5CF6
    classDef blue fill:#DBEAFE,color:#1E40AF,stroke:#3B82F6
    classDef pink fill:#FCE7F3,color:#9D174D,stroke:#EC4899
    classDef orange fill:#FFEDD5,color:#9A3412,stroke:#F97316
    classDef green fill:#DCFCE7,color:#166534,stroke:#22C55E
    classDef table fill:#CCFBF1,color:#115E59,stroke:#14B8A6,stroke-width:2px
```

## 📈 Chart Details

| Chart | Chart Type | Axis / Legend | Values |
|---|---|---|---|
| Product SKU Analysis | Donut Chart | — | Count of SKU |
| Brand Performance | Clustered Bar Chart | Brand_Name | Sum of Net_Revenue |
| Size-wise Inventory | Column Chart | Size | Sum of Stock Quantity |
| Gender-wise Inventory | Pie Chart | Gender | Sum of Stock Quantity |
| Season-wise Size Analysis | Clustered Column Chart | Season | L, M, S, XL, XS |
| Order Status Analysis | Donut Chart | Order_Status | Count of Order_ID |

## 📋 Product Revenue Table

| Column | Description |
|---|---|
| Product_Name | Product name |
| Sum of Net_Revenue | Revenue by product |

---

# 🎯 Project Objectives

1. Analyse e-commerce sales and order performance.
2. Compare brand-wise revenue and orders.
3. Understand product category distribution.
4. Analyse gender-wise revenue and inventory.
5. Monitor size-wise product inventory.
6. Compare seasonal inventory patterns.
7. Analyse order status distribution.
8. Create interactive reports using Power BI slicers.

# 🏁 Conclusion

The Myntra E-Commerce Sales & Product Analytics Dashboard provides a structured view of business performance through two interactive report pages.

It combines KPI cards, slicers, charts and a product revenue table to make business data easier to understand and analyse.

---

<div align="center">

## 💜 THANK YOU

**Myntra E-Commerce Power BI Project**

*Data Analysis | Business Intelligence | Data Visualization*

</div>
