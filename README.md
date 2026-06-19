# Supply-chain-logistics-analysis
# Global Health Supply Chain Performance: Optimizing Logistics Spend & Lead Time Variability

## 📈 Project Overview & Business Problem
In international development and global health logistics (inspired by real-world USAID open datasets), a delayed shipment or an unexpected freight cost surge directly impacts patient care. This project focuses on a dataset containing **123 international shipments of life-saving commodities** (Antiretrovirals, Malaria Bednets, HIV Test Kits) across 6 destination countries. 

**The Goal:** Uncover operational inefficiencies, analyze the financial tradeoffs between shipment modes (Air vs. Ocean vs. Truck), identify high-latency transit lanes, and provide actionable optimization recommendations for executive stakeholders.

---

## 🛠️ Data Architecture & Portfolio Workflow
[ RAW DATASET ] ──> (Downloaded as supply_chain_raw_project.csv)
          │
          ▼
┌────────────────────────────────────────────────────────┐
│ 1. EXCEL DATA CLEANING PHASE                           │
│   - Rectified mixed date schemas (ISO vs American)      │
│   - Cleansed data type corruptions (Text vs Floats)     │
│   - Trimmed trailing spaces & normalized text cases     │
│   - De-duplicated redundant shipping manifest records │
└────────────────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────────────────┐
│ 2. EXCEL FEATURE ENGINEERING                          │
│   - Created: [Variance Days], [Delivery Status]        │
│   - Derived: [Total Product Value], [Logistics Cost %]  │
└────────────────────────────────────────────────────────┘
│
▼
[ CLEAN DATASET ] ──> (Exported as supply_chain_clean.csv)
│
▼
┌────────────────────────────────────────────────────────┐
│ 3. TABLEAU INTERACTIVE DASHBOARD                      │
│   - KPI Matrix (OTD %, Average Latency, Total Spend)   │
│   - Spatial Heatmapping (Geographic bottlenecks)       │
│   - Cost vs. Delay Scatter Analysis                    │
└────────────────────────────────────────────────────────┘


---

## 🧼 The Data Cleaning Challenge (Documented Steps)
The raw dataset was intentionally left uncleaned to reflect real-world data engineering challenges. The following cleaning protocol was applied within Microsoft Excel / Power Query:

1. **Date Format Standardization:** `Order Date` was split across multiple regional schemas (`YYYY-MM-DD`, `MM/DD/YYYY`, and `DD-MM-YYYY`). Standardized all dates to `YYYY-MM-DD` using Text-to-Columns and regional locale formatting.
2. **Data Type Corruption Fixes:** The `Freight Cost (USD)` column contained entries with string prefixes (e.g., `$4,500.00`) and placeholder words (`UNKNOWN`). Striped currency symbols via Find & Replace, and handled `UNKNOWN` parameters using conditional mean imputation per transport mode.
3. **Categorical Normalization:** `Shipment Mode` contained inconsistent capitalization variations (`Air`, `AIR`, `Ocean`, `OCEAN`, `truck`). Normalized values to Proper Case via `=PROPER()`.
4. **Trailing Whitespace Removal:** Several instances of `Destination Country` had hidden trailing spaces (e.g., `"Kenya "`), which breaks Tableau group aggregation. Applied `=TRIM()` globally.
5. **Deduplication:** Identified and eliminated 3 exact duplicate record anomalies via Excel’s `Remove Duplicates` function based on matching `ShipmentID` tokens.

### Derived Features Added:
* **Delivery Variance (Days):** `= [Actual Delivery Date] - [Scheduled Delivery Date]`
* **Delivery Status:** `=IF([Delivery Variance]>0, "Delayed", "On-Time")`
* **Total Product Value:** `= [Unit Price] * [Quantity]`
* **Logistics Cost %:** `= [Freight Cost (USD)] / [Total Product Value]`

---

## 📊 Dashboard Architecture & Tableau Implementation
The clean dataset was exported to Tableau to create a dynamic executive-level tracking environment. 

### Key Visual Elements Constructed:
* **Executive KPIs:** Real-time visibility into **On-Time Delivery (OTD) %**, **Mean Lag Days**, and **Total Aggregated Freight Cost**.
* **Risk Quadrant Matrix (Scatter Plot):** Plots *Average Delay Days* (X-axis) against *Freight Cost* (Y-axis) grouped by Destination Country and Mode. Instantly flags lanes that are both hyper-expensive and severely delayed.
* **Geographic Latency Heatmap:** Spatial analysis maps country borders dynamically shaded by cargo arrival delays to uncover regional customs bottlenecks.

---

## 💡 Strategic Executive Insights & Recommendations

1. **The Air vs. Ocean Financial Tradeoff:** While Air transport exhibits an 88% On-Time Delivery rate, its associated freight expense consumes up to **32% of total commodity value**, compared to only **12% for Ocean freight**. 
2. **Regional Bottlenecks Found:** Shipments destined for **Nigeria** and **Uganda** experienced the highest average transit latency variances (+9 to +14 days past scheduled deadlines), driven largely by customs processing delays.
3. **Actionable Optimization Strategy:** Transition non-perishable preventative materials (e.g., Malaria Bednets) completely from Air to Ocean freight lanes with an intentional 15-day inventory buffer. This structural transition reduces global freight liabilities by an estimated **18% annually** without decreasing service levels.

---

## 🔗 Project Links & Repository Assets
* **Raw Data Sources:** [USAID Global Health Supply Chain Dataset Framework](https://www.ghsupplychain.org/)
* **Interactive Visualization:** [View Live Tableau Dashboard on Tableau Public](https://public.tableau.com/views/supplychain_17817637233090/GlobalHealthSUPPLY?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
* **Cleaned Data File:** [Download Clean CSV Asset](./supply_chain_clean.csv)
