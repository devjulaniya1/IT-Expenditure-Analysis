# IT-Expenditure-Analysis(PowerBI)

**Project Overview**
This project analyzes IT expenditure across **business areas, regions, and cost categories** using Power BI.  
The goal is to provide an **interactive dashboard** that highlights:

- How IT costs are distributed across functions, regions, and cost elements  
- Variance between **Actual vs. Plan vs. Forecast**  
- Key cost drivers (e.g., **Internal Labor vs. Shared Services**)  
- Trends, budget alignment, and overspend/underspend patterns  

The insights support **strategic budgeting** and **operational accountability** within the organization.

---

**Project Implementation**

**1. Data Preparation**
- Source: Excel file containing IT expenditure details  
- Steps in Power Query:
  - Standardized field names for consistency  
  - Handled missing values (replaced blanks with `null`)  
  - Converted month text fields (e.g., `Jan`, `Feb`) into true Date format with a dummy year  
  - Formatted data types (dates, categories, numbers)  

**2. Cost Analysis**
- Measures created in DAX:
  - `Total Actual`, `Total Forecast`, `Total Plan`  
  - Variance: `Actual vs Plan`, `Forecast vs Plan`  
  - Variance % calculations  
- Trend analysis across **time, regions, and IT sub-areas**

**3. Category & Department Drilldowns**
- Segmentation by:
  - **IT Area**  
  - **Business Area**  
  - **Cost Element Group**  
- Drillthrough pages to investigate regional/department-level overspend  
- Comparison of **Internal Labor vs Shared Services**

**4. Dashboard Design**
- KPIs: Total Actual, Forecast, Plan, Variance %  
- Charts:
  - Column/Bar: Variance by Region or Business Area  
  - Matrix: Hierarchical drilldown (Business Area → IT Area → Cost Element Group)  
  - TreeMap: Distribution of costs by subgroup  
  - Line/Area: Spend trends over months  
- Slicers for **Region**, **Business Area**, **Month**

---

**Features**
- Interactive **Power BI dashboard**  
- Variance analysis (Actual vs Plan vs Forecast)  
- Drillthrough pages for **department-level insights**  
- Sorting months correctly using dummy date conversion  
- Clear visuals for **overspend/underspend identification**  

