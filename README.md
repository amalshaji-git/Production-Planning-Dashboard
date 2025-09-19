# 📊 Production Planning Dashboard

## 📌 Project Overview  
The **Production Planning Dashboard** is an interactive **Power BI** solution designed to analyze and optimize production performance across multiple shops. It provides actionable insights into **monthly and weekly targets**, **product-level output**, and **raw material requirements**, enabling data-driven decision-making for efficient production planning.

---

## 🎯 Project Objectives  
- Monitor **shop-wise production trends** by month, week, and day.  
- Compare **actual output vs. planned targets** to identify gaps.  
- Analyze **category-wise contributions** and **top-performing products**.  
- Estimate **raw material (RM) requirements** using BoM (Bill of Materials) data.  

---

## 📂 Project Structure  
<img width="1920" height="1080" alt="Screenshot 2025-09-19 120618" src="https://github.com/user-attachments/assets/30725309-a4b6-46c7-b857-64c24d75d6d3" />

---

## 🛠 Key Features & Steps  

### Data Cleaning & Preparation  
- Cleaned production logs, standardized product and shop IDs, and created relationships with BoM data.  
- Calculated metrics such as **daily output**, **weekly averages**, and **RM consumption per product**.  

### Dashboard Development  
- **Shop-Wise Production Trends:** Visualized monthly, weekly, and day-level performance.  
- **Category & Product Insights:** Pie charts and bar charts for category contributions and top products.  
- **Raw Material Planning:** Calculated total RM requirements by summing usage across all relevant products.  
- **Dynamic Filters & Slicers:** Enabled filtering by shop, category, product, and date.  

---

## 🧰 Technology Stack  
- **Visualization Tool:** Power BI  
- **Data Modeling:** DAX, Power Query  
- **Data Sources:** Production logs & BoM sheets (Excel/CSV)  
- **Skills Applied:** Data Cleaning, Modeling, Visualization, Production Analytics  

---

## ✅ Results  
- Enhanced **production visibility** with clear KPIs for shops and categories.  
- Supported **material procurement planning** by accurately forecasting RM needs.  
- Enabled **proactive decision-making** with automated trend tracking and performance monitoring.  

---

## ⚠️ Challenges  
- Integrating **multi-level production data** (month → week → day) into a single model.  
- Managing **dynamic date filters** without losing drill-through functionality.  

---

## ▶️ How to Run the Project  
1. Clone or download the repository.  
2. Open the `.pbix` file in **Power BI Desktop**.  
3. Update the data source path to match your local production and BoM files.  
4. Use the dashboard filters to explore insights by shop, category, and date.  
