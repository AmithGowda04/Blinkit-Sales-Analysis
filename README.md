# Blinkit Sales Analysis Dashboard  

### Dashboard 
<img width="1278" height="781" alt="image" src="https://github.com/user-attachments/assets/70b8308d-ec42-4c5c-a8a8-8746e798362a" />



## Problem Statement  
This dashboard enables Blinkit to monitor and analyze its **sales performance, customer satisfaction, and inventory distribution** across outlets. It provides actionable insights on total revenue, average sales per item, customer ratings, and outlet performance, helping management optimize product availability, pricing, and outlet efficiency.

---

## Steps Followed  

- **Step 1:** Loaded sales and inventory data (CSV/Excel files) into **Power BI Desktop**.  
- **Step 2:** Opened **Power Query Editor**, enabled **column distribution, column quality, and column profile** to check data quality.  
- **Step 3:** Handled missing values and corrected inconsistencies in key columns such as `Item Type`, `Outlet Type`, and `Outlet Size`.  
- **Step 4:** Created measures for:  
  - **Total Sales**: `SUM(Sales)`  
  - **Average Sales**: `DIVIDE([Total Sales], [Number of Items])`  
  - **Average Rating**: `AVERAGE(Rating)`  
  - **Number of Items**: `COUNT(Item ID)`  
- **Step 5:** Created a **filter panel (slicers)** for `Outlet Location Type`, `Outlet Size`, and `Item Type`.  
- **Step 6:** Designed cards to highlight KPIs:
  - Total Sales  
  - Average Sales  
  - Number of Items  
  - Average Rating  
- **Step 7:** Built visuals for deeper analysis:
  - **Total Sales by Fat Content** – Donut chart.  
  - **Sales by Item Type** – Horizontal bar chart for comparing item categories.  
  - **Fat Content by Outlet** – Stacked bar to compare regular vs. low-fat performance.  
  - **Outlet Establishment Year vs. Total Sales** – Line chart to analyze growth trends.  
  - **Sales by Outlet Size** – Donut chart to visualize performance by outlet size.  
  - **Sales by Outlet Location** – Horizontal bar chart showing Tier 1, Tier 2, and Tier 3 contributions.  
  - **Metrics by Outlet Type** – Table with all KPIs for each outlet type.  
- **Step 8:** Applied a **clean, yellow-green themed layout** with consistent typography and iconography to match Blinkit branding.  
- **Step 9:** Published the dashboard to **Power BI Service** for sharing and collaboration.  

---

## Snapshot of Dashboard  

<img width="1278" height="781" alt="image" src="https://github.com/user-attachments/assets/00b12207-6e53-4025-871c-a8677c982302" />


---

## Insights  

### **1. Key KPIs**
- **Total Sales:** $1.20M  
- **Average Sales per Item:** $141  
- **Number of Items Sold:** 8,523  
- **Average Rating:** 3.9  

---

### **2. Total Sales by Fat Content**
- Regular items generate **~65% of sales ($776.32K)**.  
- Low-fat items contribute **~35% of sales ($425.36K)**.  

---

### **3. Sales by Item Type**
- **Top-performing categories:**  
  1. Fruits & Vegetables – ~$0.18M  
  2. Snack Foods – ~$0.18M  
  3. Household Goods – ~$0.14M  
- **Low-performing categories:** Seafood, Breakfast, and Starchy Foods.  

---

### **4. Outlet Establishment Year**
- Steady growth observed until **2018 peak at ~$205K**.  
- Slight decline post-2018, stabilizing at ~$131K by 2022.  

---

### **5. Sales by Outlet Size**
- **Medium Outlets:** ~$507.9K (~42%)  
- **Small Outlets:** ~$444.7K (~37%)  
- **High Outlets:** ~$248.9K (~21%)  

---

### **6. Sales by Outlet Location**
- **Tier 3 Locations:** ~$472.1K (~39%)  
- **Tier 2 Locations:** ~$393.1K (~33%)  
- **Tier 1 Locations:** ~$336.4K (~28%)  

---

### **7. Metrics by Outlet Type**
| Outlet Type | Total Sales | No. of Items | Avg Sales | Avg Rating | Item Visibility |
|-------------|-------------|-------------|-----------|-------------|----------------|
| Grocery Store | $151.94K | 1,083 | $140 | 4.0 | 0.10 |
| Supermarket Type 1 | $787.55K | 5,577 | $141 | 4.0 | 0.06 |
| Supermarket Type 2 | $131.48K | 928 | $142 | 4.0 | 0.06 |
| Supermarket Type 3 | $130.71K | 935 | $140 | 4.0 | 0.06 |

---

## Recommendations  
- Focus on **Tier 3 outlets** and **medium-sized outlets** for expansion since they deliver maximum sales.  
- Increase promotions for **low-performing categories** like seafood and breakfast items.  
- Analyze post-2018 dip to improve outlet performance trends.  
- Maintain high average ratings to support customer retention while optimizing pricing in high-performing outlets.  






Portfolio: https://amithgowda.netlify.app/
