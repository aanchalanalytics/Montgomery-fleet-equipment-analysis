# 🚓 Montgomery County Fleet Equipment Inventory Analysis

## 📌 Project Overview
Acting as a Junior Data Analyst for a local government office, I cleaned, standardized, and analyzed vehicle fleet inventory data from Montgomery County, Maryland. The goal was to transform a raw, fragmented CSV export into an analysis-ready dataset and summarize equipment distribution across county departments using Excel Pivot Tables.

- **Data Source:** [Montgomery County Open Data Portal](https://montgomerycountymd.gov) (Public Domain)
- **Tools Used:** Microsoft Excel (Data Cleaning, Flash Fill, Find & Replace, AutoSum, Pivot Tables)

---

## 🧹 Part 1: Data Cleaning & Preparation
The raw dataset (`Montgomery_Fleet_Equipment_Inventory_FA_PART_1_START.csv`) contained formatting and entry errors that prevented accurate aggregation. I performed the following cleaning steps:
1. **Removed Blank & Duplicate Rows:** Filtered out empty records and removed duplicate entries (such as duplicate *Fire and Rescue* and *Environmental Protection* rows).
2. **Standardized Department Names:** Used **Flash Fill** to merge department names that were split across two columns (e.g., combining `Board of` + `Elections` into `Board of Elections`).
3. **Corrected Spelling Errors:** Fixed typos across department names (e.g., `Enviromnental` → `Environmental`, `Rehabilltation` → `Rehabilitation`, `Recsue` → `Rescue`, `Servcies` → `Services`).
4. **Trimmed Whitespace:** Used **Find & Replace** to remove double spaces in equipment classes (e.g., `Pick Up  Trucks` → `Pick Up Trucks`).

---

## 📊 Part 2: Pivot Table Analysis & Key Findings
Using the cleaned dataset (`Montgomery_Fleet_Equipment_Inventory_FA_PART_2_END.xlsx`), I built summary statistics and three multi-level Pivot Tables to analyze the **1,582** total vehicles across **12** departments in the Part 2 subset:

- **Summary Metrics (AutoSum):** Total: **1,582** | Average: **32.29** | Min: **1** | Max: **379** | Count: **49**
- **Largest Fleet by Department:** **Transportation** accounts for **1,221 vehicles (77.2%)** of the analyzed inventory, followed by **Permitting Services (109)** and the **Sheriff's Office (85)**.
- **Most Common Equipment Classes:** **Transit Buses (379)**, **Heavy Duty vehicles (290)**, and **Off-Road Vehicle Equipment (283)** make up the largest share of the fleet.

### Department Breakdown (Pivot Table 1)

| Department | Sum of Equipment Count | % of Total Fleet |
| :--- | :---: | :---: |
| **Transportation** | 1,221 | 77.2% |
| **Permitting Services** | 109 | 6.9% |
| **Sheriff's Office** | 85 | 5.4% |
| **Liquor Control** | 56 | 3.5% |
| **Housing and Community Affairs** | 45 | 2.8% |
| **Recreation** | 35 | 2.2% |
| **Technology Services** | 16 | 1.0% |
| **Libraries** | 6 | 0.4% |
| **State Attorney's Office** | 5 | 0.3% |
| **Human Rights** | 2 | 0.1% |
| **Office of Homeland Security** | 1 | 0.1% |
| **Public Information Office** | 1 | 0.1% |
| **Grand Total** | **1,582** | **100%** |

---

## 📂 Repository Files
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_1_START.csv` — Raw uncleaned dataset
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_1_END.xlsx` — Cleaned and standardized Excel workbook
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_2_END.xlsx` — Final workbook with formatted table, AutoSum metrics, and 3 Pivot Tables

