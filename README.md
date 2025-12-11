# A09-The-Science-of-Retail-Sales-Projection-and-Stocking

## 🧭 Executive Summary

This project analyzes two separate retail datasets—the Amazon Sale Report and a general Sale Report—to build a consolidated analytical base for understanding product performance, demand behavior, fulfillment reliability, and promotional effectiveness.

Because the raw datasets were inconsistent in structure, format, and completeness, substantial cleaning and integration work was required. After preprocessing, the unified dataset enables insights into:

- Category-level sales concentration  
- Promotion uplift and order behavior  
- Fulfillment trends and cancellation patterns  
- SKU-level repeat-purchase intensity  
- Opportunities for inventory optimization and forecasting  

The goal is to translate raw transactional data into actionable retail insights that support stocking, operations, and promotional decisions.

---

## 👥 Team

- **Team Number:** 09    
- **Team Members:** Parisha, Ansh, Danish, Jingyao, Pin-Chen, Keane  
- **Project Manager:** Parisha

---

## 📂 Contents
- Data sourcing and preprocessing  
- Cleaning and standardization of Amazon Sale Report  
- Cleaning and transformation of the Sale Report dataset  
- Integration into a unified SKU-level analytical base  
- Exploratory data analysis (SQL + Python)  
- Demand insights across categories, sizes, and promotions  
- Fulfillment and cancellation analysis  
- Recommendations and next steps  

---

## 🧹 Data Cleaning Summary

### **Amazon Sale Report – Key Cleaning Steps**
- Standardized city/state using postal code mapping  
- Converted numeric and date fields from text  
- Fixed missing courier status for cancelled orders  
- Rebuilt SKU codes using first and last segments  
- Removed redundant or unclear columns  
- Normalized product/category fields and removed emojis/unstructured text  

### **Sale Report – Key Cleaning Steps**
- Removed corrupted or empty rows  
- Standardized SKU codes using Design No + Size when missing  
- Cleaned price and discount fields containing symbols or inconsistent formatting  
- Standardized category and subcategory names  
- Removed Excel formatting remnants and duplicate entries  

---

## 🔗 Data Integration

### **Challenges addressed**
- Mismatched SKUs, category structures, and date formats  
- Missing identifiers requiring assumptions  
- Different reporting periods and inconsistent field names  

### **Integration steps**
- Rebuilt unified SKU codes across both datasets  
- Standardized column names and date structures  
- Aligned categories and product attributes  
- Combined into a single SKU-level analytical dataset for forecasting and EDA  

---

## 📊 Key Insights

### **Theme 1: Sales Concentration & Product Mix**
- Sales heavily concentrated in Sets, Kurtas, and Western Dresses (~90% of revenue)  
- Strong demand for M and L sizes  
- Premium ethnic categories are high-priced but low-volume  

### **Theme 2: Customer Behavior & Promotions**
- Promotional orders show higher AOV and strong uplift  
- B2B orders have high AOV but minimal volume  
- Most orders contain a single unit → very limited bulk purchasing  

### **Theme 3: Operational & Fulfillment Patterns**
- Expedited shipping shows higher cancellation rates  
- Amazon fulfillment more reliable than Merchant fulfillment  
- Returns slightly higher under Standard shipping  

### **Theme 4: Repeat-Purchase Patterns**
- A few SKUs generate most repeat sales  
- Long tail of low-engagement products  
- Repeat behavior observed only at SKU level, not customer level  

---

## ⚠️ Limitations
- No customer-level identifiers → cannot measure loyalty or true repeat buyers  
- Promotion impact may include selection bias  
- Cancellation patterns may reflect product mix rather than shipping method  
- Limited operational visibility (no SLA timestamps)  
- Integration required assumptions due to inconsistent identifiers  

---

## 🚀 Next Steps
- Run elasticity and stock tests on top-performing categories  
- Conduct A/B testing for targeted promotions  
- Explore SKU-level clustering for demand forecasting  
- Expand dataset with operational timestamps or customer-level attributes  
- Build a more sophisticated forecasting model with external data (holidays, seasonality)  
