<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0B1F3A&height=200&section=header&text=Myntra%20Sales%20Analytics&fontSize=46&fontColor=ffffff&desc=Interactive%20Power%20BI%20Dashboard&descSize=20&descAlignY=68" alt="Myntra Sales Analytics banner"/>
</p>

<h1 align="center">Myntra Sales Analytics Dashboard</h1>



<table align="center">
  <tr>
    <td align="center" width="260"><b>Home</b><br/><sub>Myntra Sales Overview &amp; navigation</sub></td>
    <td align="center" width="260"><b>Sales Overview</b><br/><sub>Orders, Net Revenue, City Tier, Category, Brand</sub></td>
    <td align="center" width="260"><b>Product Analysis</b><br/><sub>Products, Sizes, Revenue, Order Status</sub></td>
  </tr>
</table>

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Project Objectives](#2-project-objectives)
3. [Business Problem Statement](#3-business-problem-statement)
4. [Business Questions Answered](#4-business-questions-answered)
5. [Dashboard Preview](#5-dashboard-preview)
6. [Dashboard Pages Explained](#6-dashboard-pages-explained)
7. [Data Cleaning and Transformation](#7-data-cleaning-and-transformation)
8. [Data Model and Table Relationships](#8-data-model-and-table-relationships)
9. [Tools and Technologies Used](#9-tools-and-technologies-used)
10. [KPI Explanation](#10-kpi-explanation)
11. [Data Visualization Techniques](#11-data-visualization-techniques)
12. [Skills Demonstrated](#12-skills-demonstrated)
13. [Future Improvements](#13-future-improvements)
14. [Conclusion](#14-conclusion)

---

## 1. Project Overview

**Myntra Sales Analytics Dashboard** is a retail / e-commerce analytics project built with **Microsoft Power BI**. It turns Myntra order and
product data into an interactive dashboard covering sales, orders, product distribution, revenue, customer purchasing
patterns, brand performance, inventory and order status.

| | |
|---|---|
| **Project type** | Retail / E-commerce Data Analytics |
| **Main tool** | Microsoft Power BI |
| **Dashboard pages** | Home, Sales Overview, Product Analysis |
| **Source tables** | 8 (orders by season, orders master, product and web catalogues, size inventory, top products by revenue) |

---

## 2. Project Objectives

- Consolidate Myntra order and product data into one analytical model.
- Track headline KPIs: **Total Orders** and **Net Revenue**.
- Compare demand across **City Tiers**, **Categories** and **Brands**.
- Understand the product mix, **size-level unit demand** and revenue contribution by brand.
- Monitor **order status** to see how orders are progressing or failing.
- Provide slicers so any stakeholder can drill into a brand, category or city tier.

---

## 3. Business Problem Statement

An e-commerce fashion retailer generates a high volume of orders across seasons, brands, categories and cities.
Without a consolidated view, it is hard to see **which brands and categories drive revenue, where demand comes from,
which sizes sell, and how many orders complete or fail**. This project provides a single interactive dashboard that
answers those questions so merchandising, inventory and marketing decisions can be based on evidence.

---

## 4. Business Questions Answered

1. How many orders were placed and how much **net revenue** was generated?
2. Which **City Tiers** contribute the most orders?
3. Which **categories** receive the most orders?
4. Which **brands** sell the highest quantity?
5. How are products distributed across the catalogue, and how many products are there?
6. Which **sizes** have the highest unit demand?
7. Which brands and City Tiers generate the most **net revenue**?
8. What is the split of **order statuses**?
9. What do the individual product records look like (detailed product table)?

---

## 5. Dashboard Preview
### Home Page
<img width="2720" height="1530" alt="Gemini_Generated_Image_u48xngu48xngu48x" src="https://github.com/user-attachments/assets/45da056b-c7d9-480d-8112-61823f6db53f" />


### Page 1 - Sales Overview
<img width="2720" height="1530" alt="Gemini_Generated_Image_u48xngu48xngu48x (1)" src="https://github.com/user-attachments/assets/eab539ab-a29b-46c5-82aa-662d0e3be423" />


### Page 2 - Product Analysis
<img width="2720" height="1530" alt="Gemini_Generated_Image_u48xngu48xngu48x (2)" src="https://github.com/user-attachments/assets/5b30be3f-3fcf-4547-8b81-b4e6e437fe82" />

---

## 6. Dashboard Pages Explained

### Home Page - Myntra Sales Overview
The landing page introduces the project with Myntra branding, the dashboard title and navigation to the analytical pages.
It gives stakeholders an orientation before they move into the detail.

### Page 1 - Sales Overview
| Component | What it communicates | How it supports decisions |
|---|---|---|
| **Total Orders (KPI)** | Overall order volume for the current filter selection | Baseline for performance tracking and for judging any filtered segment |
| **Net Revenue (KPI)** | Revenue generated for the current filter selection | Shows commercial value, not just volume |
| **Total Orders by City Tier** | How orders are split across city tiers | Guides regional marketing, logistics and assortment planning |
| **Total Orders by Category** | Which product categories attract the most orders | Guides category investment and promotion focus |
| **Quantity by Brand Name** | Units sold per brand | Identifies high-volume brands for stocking and partnership decisions |
| **Brand and Category slicers** | Lets the user filter the whole page | Enables self-service analysis of one brand or category |
| **City Tier filter** | Restricts the page to selected city tiers | Compares tier behaviour without building new reports |

### Page 2 - Product Analysis
| Component | What it communicates | How it supports decisions |
|---|---|---|
| **Product Distribution** | How products are spread across the catalogue | Reveals assortment concentration or gaps |
| **Total Products (KPI)** | Number of products in the current selection | Sizes the assortment being analysed |
| **Units by Size** | Unit demand per size | Supports size-curve planning and inventory allocation |
| **Net Revenue by Brand** | Revenue contribution of each brand | Prioritises brands by value rather than volume |
| **Net Revenue by City Tier** | Revenue split by city tier | Shows where money, not only orders, is coming from |
| **Order Status Distribution** | Share of orders in each status | Highlights fulfilment issues such as cancellations or returns |
| **Detailed Product Table** | Row-level product information | Lets analysts validate the charts and look up specific products |

---

## 7. Data Cleaning and Transformation
> [!IMPORTANT]
> **TODO:** No Power Query steps could be read (no .pbix found or it has no queries). Open Power Query Editor > Applied Steps and list the real steps here.

---

## 8. Data Model and Table Relationships
> [!IMPORTANT]
> **TODO:** Relationships could not be read from the repository (they live in the compressed model inside a `.pbix`). Open **Model view** in Power BI and list them here, or save the project as `.pbip` / export with Tabular Editor so this script can read them.

---

## 9. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black) | Data modelling, DAX and dashboard design |
| **Power Query** | Data import and transformation |
| **DAX** | Measures and calculations |
| **CSV / Excel** | Source data formats |
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Script used to generate this documentation |
| ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white) | Version control and portfolio hosting |

---

## 10. KPI Explanation

| KPI | Meaning | Where it appears |
|---|---|---|
| **Total Orders** | Number of orders in the current filter context | Sales Overview |
| **Net Revenue** | Revenue generated in the current filter context | Sales Overview |
| **Total Products** | Number of products in the current filter context | Product Analysis |

All KPIs respond to the slicers and filters on their page. The exact calculation of each KPI is documented in the
DAX section above.

---

## 11. Data Visualization Techniques

- **KPI cards** for headline numbers.
- **Bar / column charts** to compare categories, brands, sizes and city tiers.
- **Distribution visuals** for product mix and order status share.
- **Slicers and filters** for interactive, self-service exploration.
- **Detail table** for row-level validation.
- A consistent **navy, white and light-grey** theme for readability and a professional look.

(See the verified visual types per page under *Dashboard Pages Explained* when a `.pbix` is present.)

---

## 12. Skills Demonstrated
- Data cleaning and transformation with Power Query
- Data modelling (star-schema thinking, relationships)
- Dashboard design and storytelling in Power BI
- KPI definition and business interpretation
- Interactive filtering with slicers
- Retail / e-commerce domain analysis
- Technical documentation and GitHub portfolio presentation
- Python scripting (documentation automation)

---

## 13. Future Improvements

- Add time-series analysis (monthly / seasonal trends) once date fields are confirmed.
- Add return / cancellation rate and average order value measures.
- Add drill-through pages for brand and product detail.
- Automate data refresh (e.g. scheduled refresh in Power BI Service).
- Add forecasting and basket / cohort analysis.

---

## 14. Conclusion

This project shows an end-to-end analytics workflow: raw retail data, cleaned and modelled in Power BI, presented as an
interactive three-page dashboard that answers practical questions about orders, revenue, brands, categories, sizes,
city tiers and order status.

---

## 🎬 Project Demonstration
  <a href="https://drive.google.com/file/d/1Wlh2i_FjHqa0UzdPkZScgaRWS_weLeD-/view?usp=sharing">
    <img src="https://img.shields.io/badge/🎬%20Project%20Video-success?style=for-the-badge">
  </a>
</p>

---
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0B1F3A&height=100&section=footer" alt="footer"/>
</p>
