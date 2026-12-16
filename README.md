# 🚕 NYC Yellow Taxi Trip Analysis (2019–2020)

An end-to-end Business Intelligence and Data Analytics solution built in **Microsoft Power BI** to explore and analyze **217,338** cleaned trip records (a 1-in-500 sample) from New York City's Yellow Taxi fleet between 2019 and 2020.

---

## 📊 Executive Summary & Key KPIs

The dashboard provides executive-level visibility into revenue generation, trip volume, tipping behavior, and geographic demand across NYC boroughs.

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Trips** | **217.34K** | Cleaned records (2019–2020) |
| **Total Revenue** | **$4.07M** | Gross revenue across all payment methods |
| **Total Tips** | **$472.73K** | Recorded tips (primarily credit card transactions) |
| **Average Fare** | **$13.10** | Base meter fare per trip |
| **Average Total Amount** | **$18.71** | Including surcharges, tolls, and tips |
| **Average Trip Distance** | **2.98 Miles** | Mean distance traveled per ride |
| **Average Trip Duration** | **14.37 Mins** | Mean ride time from pickup to drop-off |

---

## 🔍 Key Analytical Insights

### 1. Temporal & Pandemic Impact (2019 vs. 2020)
- **COVID-19 Demand Shock:** Trip volume and monthly revenue remained steady throughout 2019 (~$250K–$300K/month) before experiencing a sharp collapse in **March–April 2020** due to lockdowns, followed by a gradual recovery in the second half of 2020.
- **Hourly Demand Peaks:** Ride demand builds steadily through the morning, peaking during evening rush hours between **5:00 PM and 7:00 PM** (17:00–19:00), and drops sharply after midnight.
- **Day-of-Week Trends:** Mid-week days (**Wednesday and Thursday**) record the highest trip volumes (over 33K trips each), while Sunday sees the lowest activity.

### 2. Geographic & Borough Dynamics
- **Manhattan Dominance:** Over **91%** of all taxi pickups originate in **Manhattan**, followed by **Queens** (~7%, driven largely by JFK and LaGuardia airport traffic).
- **High-Value Routes:** While inter-borough trips within Manhattan generate the highest total revenue ($3.10M) due to volume, trips originating in **Queens** yield the highest average fare (**$38.74**) due to long-distance airport transfers.
- **Top Zones:** *Upper East Side South*, *Midtown Center*, and *Upper East Side North* lead in total trip volume, while *JFK Airport* generates the highest revenue per trip.

### 3. Payment Methods & Tipping Behavior
- **Credit Card Preference:** **72.37%** of passengers pay via Credit Card, while **26.86%** use Cash.
- **Tipping Disparity:** Credit card transactions average a **15.80%** tip rate, whereas cash tips are unrecorded (0.00%) in the meter system.
- **Distance vs. Fare Correlation:** Fare amounts scale linearly with trip distance (~$2.50 base + ~$2.50–$3.00 per mile), with clear flat-rate clustering visible around **$52.00** (standard JFK–Manhattan flat fare).

---

## 🗂️ Data Model & Architecture

The report is built on a **Star Schema** data model optimized for DAX performance and interactive filtering:
- **Fact Table (`Fact_Trips`):** Contains transactional trip metrics (fare, tip, tolls, total amount, passenger count, distance, duration, and timestamps).
- **Dimension Tables:**
  - `Dim_Date` & `Dim_Time`: Supports multi-level temporal slicing (Year, Quarter, Month, Day of Week, Hour of Day).
  - `Dim_Location` (Pickup & Dropoff): Maps TLC Location IDs to Boroughs, Zones, and Service Zones.
  - `Dim_Payment`: Decodes payment type IDs into readable categories (Credit Card, Cash, No Charge, Dispute).
  - `Dim_RateCode`: Classifies standard rate, JFK, Newark, negotiated fares, and group rides.

---

## 🖥️ Dashboard Pages Overview

1. **Page 1 — Executive Overview & Temporal Analysis:** High-level KPIs, monthly revenue/trip trends (2019–2020), hourly demand curve, and day-of-week distribution.
2. **Page 2 — Geographic & Borough Analysis:** Interactive pickup/dropoff zone maps, borough market share breakdown, top revenue zones, and inter-borough revenue flow matrix.
3. **Page 3 — Fare, Distance & Payment Insights:** Payment method split, tipping rate analysis, trip distance distribution, and fare-vs-distance scatter correlation.

---

## 🛠️ Tools & Technologies
- **Power BI Desktop:** Data modeling, DAX calculations, custom visual design, and interactive cross-filtering.
- **Power Query (M):** Data cleaning, outlier and anomaly handling, and schema transformation.
- **DAX (Data Analysis Expressions):** Custom measures for KPIs, tipping rates, and time-based comparisons.
- **Power BI Desktop:** Data modeling, DAX calculations, custom visual design, and interactive cross-filtering.
- **Power Query (M):** Data cleaning, outlier and anomaly handling, and schema transformation.
- **DAX (Data Analysis Expressions):** Custom measures for KPIs, tipping rates, and time-based comparisons.
