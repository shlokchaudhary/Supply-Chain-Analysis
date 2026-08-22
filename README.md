# Supply-Chain-Analysis
# Supply Chain Analysis & Delivery Performance

## 📌 Project Overview

This project analyzes supply chain and order-level data to understand **delivery performance, delays, profitability, customer behavior, and operational factors** affecting the business.

The objective is to identify key patterns in delivery delays, determine the major drivers of late deliveries, and understand how delivery performance impacts overall profitability.

The analysis was performed using **Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook**.

---

## 🎯 Business Objectives

The project focuses on answering the following business questions:

- How many orders are delivered late?
- What percentage of orders experience delays?
- What is the typical order processing time?
- Which regions have the highest delay rates?
- Which customer segments experience more delays?
- Which shipping modes are associated with higher delays?
- Which departments and order types contribute to late deliveries?
- How does delivery delay affect profitability?
- Which days, months, and hours show higher delay rates?
- What are the major operational drivers of late delivery?

---

## 📊 Key Areas of Analysis

### 1. Order & Delivery Performance

Analyzed:

- Total Orders
- Late Deliveries
- On-Time Delivery %
- Late Delivery %
- Order Processing Time
- Delay in Days
- 90th Percentile Delay

---

### 2. Delay Analysis

Delivery delays were analyzed across multiple dimensions:

- Order Region
- Customer Segment
- Shipping Mode
- Order Status
- Order Type
- Department
- Month
- Day of Week
- Hour of Day

This helps identify the areas of the supply chain where delivery performance needs improvement.

---

### 3. Profitability Analysis

The project examines the relationship between delivery performance and profitability.

Key metrics include:

- Total Profit
- Profit per Order
- Total Loss associated with Delayed Orders
- Profitability by Delay Days
- Profitability Distribution

Orders were also categorized into:

- **Profit**
- **Loss**
- **Break-even**

based on order-level profitability.

---

### 4. Delay Distribution

The distribution of delivery delays was analyzed to understand how frequently orders are:

- Early
- On Time
- 1 day late
- 2 days late
- 3+ days late

This provides a clear picture of overall delivery reliability.

---

### 5. Delay Drivers

The project identifies the top factors associated with late deliveries across:

- Regions
- Customer Segments
- Shipping Modes
- Departments
- Order Types
- Order Status

The analysis calculates the **delay percentage for each category** and ranks the highest-risk groups.

---

### 6. Time-Based Analysis

Delivery delays were analyzed by:

- **Month**
- **Day of Week**
- **Hour of Day**

This helps identify seasonal and operational patterns in delivery performance.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Data analysis |
| Pandas | Data cleaning & manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis & documentation |
| GitHub | Project version control |

---

## 🔄 Project Workflow

```text
Raw Supply Chain Data
        ↓
Data Cleaning
        ↓
Data Validation
        ↓
Missing Value Analysis
        ↓
Date & Time Processing
        ↓
Feature Creation
        ↓
Exploratory Data Analysis
        ↓
Delivery Delay Analysis
        ↓
Profitability Analysis
        ↓
Delay Driver Analysis
        ↓
Business Insights
