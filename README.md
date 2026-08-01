# WaDi-Cyber-Physical-Attack-Detection



# Comprehensive Exploratory Data Analysis Report: WADI Water Distribution System Datasets

> **Three-Dataset Analysis:** Normal Operation (2017) | Attack Period (2017) | WADI A3 (Dec 2023)  
> **Prepared by:** Data Analysis Assistant  
> **Date:** April 1, 2026

---

## 📋 Table of Contents
1. [General Overview of All Datasets](#1-general-overview-of-all-datasets)
2. [Dataset 1: Normal Operation – WADI_11days_new2017](#2-dataset-1-normal-operation--wadi_11days_new2017)
3. [Dataset 2: Attack Period – WADI_attack2017](#3-dataset-2-attack-period--wadi_attack2017)
4. [Dataset 3: WADI A3 – December 2023 Historian Data](#4-dataset-3-wadi-a3--december-2023-historian-data)
5. [Sensors and Entities (All Datasets)](#5-sensors-and-entities-all-datasets)
6. [Visualizations](#6-visualizations)
   - [6.1 Records per Day](#61-records-per-day)
   - [6.2 Normal vs Attack Time Series (2017)](#62-normal-vs-attack-time-series-2017)
   - [6.3 Distribution Comparison (Normal vs Attack)](#63-distribution-comparison-normal-vs-attack)
   - [6.4 Box Plot Comparison (Normal vs Attack)](#64-box-plot-comparison-normal-vs-attack)
   - [6.5 WADI A3 Time Series](#65-wadi-a3-time-series)
   - [6.6 WADI A3 Histograms](#66-wadi-a3-histograms)
   - [6.7 WADI A3 Categorical Variables](#67-wadi-a3-categorical-variables)
   - [6.8 Correlation Heatmap (Normal 2017)](#68-correlation-heatmap-normal-2017)
   - [6.9 Cross-Dataset Structural Comparison](#69-cross-dataset-structural-comparison)
7. [Key Insights & Comparative Analysis](#7-key-insights--comparative-analysis)
8. [Preprocessing Recommendations](#8-preprocessing-recommendations)
9. [References](#9-references)

---

## 1. General Overview of All Datasets

This report presents a comprehensive exploratory data analysis (EDA) of three datasets from the **WADI (Water Distribution Infrastructure)** testbed, developed by the **iTrust Centre for Research in Cyber Security** at the Singapore University of Technology and Design (SUTD). 

Together, these datasets span six years (2017–2023) and cover distinct operational phases: baseline normal operations, a deliberate cyber-physical attack period, and a more recent recording from the upgraded WADI A3 system.

| Property | Normal 2017 (11-days) | Attack 2017 (3-days) | WADI A3 (Dec 2023) |
| :--- | :--- | :--- | :--- |
| **File Name** | `WADI_11days_new2017.csv` | `WADI_attack2017.csv` | `WaDi.A3_Dec 2023 Historian Data.csv` |
| **File Size** | 471 MB | 107 MB | 299 MB |
| **Rows (Records)** | 784,571 | 172,801 | 378,660 |
| **Columns** | 130 | 130 | 142 |
| **Days Covered** | 11 | 3 | ~4.4 |
| **Sampling Rate** | 1 Hz (1 sec) | 1 Hz (1 sec) | 1 Hz (1 sec) |
| **Period Start** | Sep 25, 2017 | Oct 9, 2017 | Dec 18, 2023 |
| **Period End** | Oct 7, 2017 | Oct 11, 2017 | Dec 22, 2023 |
| **Missing Columns** | 4 (100%) | 4 (100%) | 0 |
| **Constant Columns** | 34 | 22 | 61 |
| **Duplicates** | 0 | 0 | 0 |
| **Data Type** | Multivariate Time Series | Multivariate Time Series | Multivariate Time Series |

---

## 2. Dataset 1: Normal Operation (WADI_11days_new2017)

### 2.1 Dataset Overview
The 11-day normal operation dataset represents the baseline behavior of the WADI system under undisturbed, standard operating conditions. Recorded between September 25 and October 7, 2017, at a 1-second interval, this dataset serves as the standard reference for healthy behavior and model training in anomaly detection research.

### 2.2 Data Structure & Column Descriptions
The dataset contains 130 columns: 3 metadata columns (`Row index`, `Date`, `Time`) followed by 127 sensor and actuator readings across three process stages.
- **Naming Convention:** `[Stage]_[SensorType]_[ID]_[Suffix]`
- **Suffixes:** `PV` (Process Value), `STATUS` (Actuator State), `CO` (Controller Output), `SP` (Set Point), `AL/AH` (Alarm Low/High).

| Data Type | Count | Description |
| :--- | :--- | :--- |
| **float64** | 71 | Continuous sensor readings (flow, level, pressure, water quality, controller outputs) |
| **int64** | 57 | Discrete values: actuator status codes, alarms, row index |
| **object** | 2 | String columns: Date and Time |

### 2.3 Time Information
- **Total Records:** 784,571
- **Complete Days:** Sep 26 – Sep 28, Oct 3 – Oct 6 (86,400 records/day)
- **Partial Days:** Sep 25 (21,600 records), Sep 29 (55,199 records), Oct 2 (26,401 records), Oct 7 (76,571 records).
- *Note:* Contains 60 rare "24:xx" hour values representing midnight rollovers requiring custom parsing.

### 2.4 Data Quality Assessment
- **100% Missing Columns:** `2_LS_001_AL`, `2_LS_002_AL`, `2_P_001_STATUS`, `2_P_002_STATUS`.
- **Minor Missing Values:** `1_AIT_002_PV` (12 rows), `1_AIT_004_PV` (6 rows), `2B_AIT_004_PV` (10 rows), `3_AIT_004_PV` (6 rows).
- **Constant Columns:** 34 columns carry a single unique value throughout.

### 2.5 Descriptive Statistics
| Sensor | Mean | Median | Std Dev | Min | Max | Range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1_AIT_001_PV** | 169.82 | 167.40 | 14.90 | 0.00 | 214.31 | 214.31 |
| **1_AIT_004_PV** | 493.76 | 496.96 | 19.33 | 0.00 | 526.53 | 526.53 |
| **1_FIT_001_PV** | 0.519 | 0.001 | 0.849 | 0.001 | 2.066 | 2.065 |
| **1_LT_001_PV** | 56.37 | 57.30 | 8.85 | 38.81 | 71.62 | 32.81 |
| **2_LT_001_PV** | 69.77 | 69.71 | 0.648 | 68.51 | 71.55 | 3.04 |
| **2_LT_002_PV** | 75.41 | 75.60 | 3.47 | 65.70 | 82.98 | 17.28 |
| **2_FIC_101_PV** | 0.118 | 0.063 | 0.145 | 0.017 | 2.895 | 2.878 |
| **2_PIT_001_PV** | 152.62 | 152.69 | 1.87 | 132.65 | 163.33 | 30.68 |
| **3_FIT_001_PV** | 0.517 | 0.626 | 0.268 | 0.001 | 1.140 | 1.140 |
| **3_LT_001_PV** | 65.17 | 64.45 | 1.22 | 63.96 | 69.17 | 5.21 |
| **LEAK_DIFF_PRES.** | 63.06 | 61.71 | 6.03 | 45.40 | 147.30 | 101.90 |
| **TOTAL_CONS_FLOW** | 0.543 | 0.530 | 0.459 | 0.00 | 2.26 | 2.26 |

---

## 3. Dataset 2: Attack Period (WADI_attack2017)

### 3.1 Dataset Overview
Recorded between October 9 and October 11, 2017 (172,801 records), this dataset includes **15 deliberate cyber-physical attacks** injected into the WADI testbed by security researchers at SUTD.

### 3.2 Time & Quality Information
- **Time Format:** 12-hour AM/PM format (`HH:MM:SS.mmm AM/PM`).
- **High Outlier Rates:** Caused by cyber-physical attacks (e.g., `3_FIT_001_PV` has 22.34% outliers; `2_FIC_201_PV` has 9.55%).

### 3.3 Descriptive Statistics under Attack
| Sensor | Mean | Median | Std Dev | Min | Max | Range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1_AIT_001_PV** | 176.21 | 177.23 | 18.67 | 0.00 | 634.49 | 634.49 |
| **1_AIT_004_PV** | 453.78 | 454.98 | 18.86 | 0.00 | 484.87 | 484.87 |
| **1_FIT_001_PV** | 0.543 | 0.001 | 0.862 | 0.001 | 2.495 | 2.494 |
| **1_LT_001_PV** | 55.54 | 55.93 | 8.71 | 37.00 | 75.22 | 38.21 |
| **2_LT_001_PV** | 69.86 | 78.59 | 14.31 | 0.00 | 84.50 | 84.50 |
| **2_FIC_101_PV** | 0.241 | 0.000 | 0.591 | 0.000 | 68.70 | 68.70 |
| **2_PIT_001_PV** | 152.44 | 89.58 | 66.01 | 0.03 | 166.00 | 165.97 |
| **3_FIT_001_PV** | 0.000 | 0.000 | 0.040 | -1.00 | 1.14 | 2.14 |
| **LEAK_DIFF_PRES.** | 63.36 | -65.97 | 91.26 | -1241.2 | 147.30 | 1288.5 |

---

## 4. Dataset 3: WADI A3 – December 2023 Historian Data

### 4.1 Dataset Overview
Represents the upgraded **WADI A3** testbed recorded in December 2023 (378,660 records, 142 columns). Features ISO 8601 UTC timestamps, direct HMI tag logging (`HMI_` prefix), and string-encoded categorical variables.

### 4.2 Feature Highlights
- **Zero Missing Values (0%)**.
- **61 Constant Columns**.
- Includes new parameters: `MCV.Position` (valve positions), `FQ.Pv` (cumulative flow), `MV.Auto`/`MV.Cmd`, and `FS` (flow switch) alarms.

### 4.3 Descriptive Statistics (WADI A3 Dec 2023)
| Sensor (HMI_ prefix removed) | Mean | Median | Std Dev | Min | Max | Range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1_LT_001.PV** | 75.02 | 74.79 | 8.56 | 59.43 | 91.03 | 31.60 |
| **1_FIT_001.PV** | 0.692 | 0.006 | 0.902 | 0.002 | 2.166 | 2.163 |
| **1_AIT_001.PV** | 86.40 | 77.30 | 57.08 | 18.00 | 176.30 | 158.30 |
| **1_AIT_002.PV** | 0.109 | 0.090 | 0.060 | 0.050 | 0.490 | 0.440 |
| **1_AIT_003.PV** | 7.784 | 7.760 | 0.742 | 6.270 | 9.190 | 2.920 |
| **1_AIT_004.PV** | 367.23 | 374.00 | 57.59 | 32.00 | 466.00 | 434.00 |
| **2_LT_001.PV** | 73.49 | 73.37 | 4.62 | 64.66 | 83.56 | 18.90 |
| **2_LT_002.PV** | 72.19 | 72.00 | 4.34 | 63.20 | 81.06 | 17.86 |
| **2_FIT_001.PV** | 0.674 | 0.006 | 1.055 | 0.002 | 2.450 | 2.448 |
| **2_PIT_001.PV** | 153.76 | 155.83 | 7.25 | 0.000 | 162.14 | 162.14 |
| **2_FIT_002.PV** | 0.471 | 0.351 | 0.295 | 0.002 | 0.979 | 0.977 |

---

## 5. Sensors and Entities (All Datasets)

| Type | Abbrev. | 2017 Count | 2023 Count | Measurement | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Analysing Indicator Transmitter** | AIT | 18 | 18 | Water quality (pH, conductivity, turbidity, ORP) | Values differ: 2023 has lower conductivity range |
| **Motorised Valve** | MV | 20 | 21+ | Valve open/close/position status | A3 adds MV.Auto, MV.Cmd, MV.008 |
| **Flow Indicator Controller** | FIC | 18 | 0 | Flow set-point control signals | Not present in A3 (replaced by direct readings) |
| **Level Switch** | LS | 17 | 17 | Tank level high/low alarms | A3 uses "Active"/"Inactive" strings vs 0/1 |
| **Pump** | P | 16 | 11 | Pump status and speed | A3 has fewer active pump signals |
| **Modulating Control Valve** | MCV | 7 | 12 | Proportional valve control output | A3 adds Position and new Status format |
| **Flow Quantity** | FQ | 6 | 6 | Cumulative flow volumes | Same across versions |
| **Solenoid Valve** | SV | 6 | 6 | Binary solenoid valve status | Same; all constant in 2023 A3 |
| **Flow Indicator Transmitter** | FIT | 5 | 5 | Instantaneous flow rates | Same sensor IDs |
| **Level Transmitter** | LT | 4 | 4 | Continuous tank water levels | Same; key operational sensor |
| **Pressure Indicator Transmitter** | PIT | 3 | 3 | System pressure readings | 2023 adds PIT_003 active data |
| **Pressure Indicator Controller** | PIC | 3 | 4 | Pressure control signals (CO, PV, SP) | A3 adds PIC_004 |
| **Diff. Pressure Transmitter** | DPIT | 1 | 1 | Filter differential pressure | Same sensor |

---

## 6. Visualizations

### 6.1 Records per Day
![Records per Day 2017](images/records_per_day_2017.png)  
*Figure 1: Records per day for Normal Operation (left) and Attack Period (right) – 2017*

![Records per Day 2023](images/records_per_day_2023.png)  
*Figure 2: Records per day for WADI A3 – December 2023*

### 6.2 Normal vs Attack Time Series (2017)
![Time Series Overlay](images/timeseries_normal_vs_attack.png)  
*Figure 3: Overlay of Normal (blue) vs Attack (red) time series for 8 key sensors. Significant deviations in 1_AIT_001, 2_PIT_001, and LEAK_DIFF_PRESSURE are indicative of attack activity.*

### 6.3 Distribution Comparison (Normal vs Attack)
![Density Histograms](images/distribution_normal_vs_attack.png)  
*Figure 4: Density histograms comparing Normal (blue) vs Attack (red) distributions for 12 sensors.*

### 6.4 Box Plot Comparison (Normal vs Attack)
![Boxplot Comparison](images/boxplot_normal_vs_attack.png)  
*Figure 5: Box plots – Normal (blue) vs Attack (red) for level, flow, and pressure sensors.*

### 6.5 WADI A3 Time Series
![WADI A3 Time Series](images/wadi_a3_timeseries.png)  
*Figure 6: Time series of 8 key sensors from WADI A3 (Dec 2023).*

### 6.6 WADI A3 Histograms
![WADI A3 Histograms](images/wadi_a3_histograms.png)  
*Figure 7: Histograms of key continuous sensors – WADI A3 (Dec 2023).*

### 6.7 WADI A3 Categorical Variables
![WADI A3 Categorical](images/wadi_a3_categorical.png)  
*Figure 8: Frequency distributions of categorical status variables – WADI A3 (Dec 2023).*

### 6.8 Correlation Heatmap (Normal 2017)
![Correlation Heatmap](images/correlation_heatmap_2017.png)  
*Figure 9: Pearson correlation heatmap – Normal Operation 2017 dataset.*

### 6.9 Cross-Dataset Structural Comparison
![Structural Comparison](images/structural_comparison.png)  
*Figure 10: Cross-dataset structural comparison – rows, columns, and constant columns.*

---

## 7. Key Insights & Comparative Analysis

1. **Three Complementary Datasets for ICS Security Research:** The 11-day normal dataset provides a rich baseline (~784K records), the 3-day attack dataset introduces labeled anomalies (172K records), and the 2023 A3 dataset offers a newer system configuration.
2. **Consistent Missing Pattern in 2017 Datasets:** Both 2017 datasets share identical missing columns (`2_LS_001_AL`, `2_LS_002_AL`, `2_P_001_STATUS`, `2_P_002_STATUS`), suggesting a systematic hardware logging issue during 2017.
3. **Identifiable Attack Signatures:** Attack periods exhibit extreme anomalies (e.g., `1_AIT_001_PV` reaches 634.49 vs 214.31 normal max; `LEAK_DIFF_PRESSURE` drops to -1,241).
4. **Stage 3 Inactivity:** Stage 3 actuators (`3_MV_001–003`, `3_P_001–004`) remain constant across all datasets.
5. **Structural Evolution (2017 vs 2023):** WADI A3 introduces 12 additional columns, text-based categoricals, and UTC timestamps.
6. **Bimodal Distributions:** Flow sensors exhibit clear bimodal distributions corresponding to pump ON/OFF cycles.

---

## 8. Preprocessing Recommendations

1. **Missing Data Handling:** Drop the 4 fully missing columns in 2017 datasets (`2_LS_001_AL`, `2_LS_002_AL`, `2_P_001_STATUS`, `2_P_002_STATUS`).
2. **Feature Selection:** Filter out constant zero-variance columns (34 in Normal 2017, 61 in A3 2023).
3. **Categorical Encoding:** Convert string states (`Active`, `Inactive`, `Bad Input`) in WADI A3 to numerical representations.
4. **Datetime Parsing:** Address `24:xx` midnight rollover entries in 2017 timestamps.
5. **Normalization:** Use robust scaling or MinMax scaling due to varied operational ranges.

---

## 9. References

- **Ahmed, C. M., Palleti, V. R., & Mathur, A. P. (2017).** WADI: A water distribution testbed for research in the design of secure cyber physical systems. *Proceedings of the 3rd International Workshop on Cyber-Physical Systems for Smart Water Networks (CySWater).*
- **iTrust Centre for Research in Cyber Security, SUTD.** WADI Dataset. Available at: [https://itrust.sutd.edu.sg/testbeds/water-distribution-wadi/](https://itrust.sutd.edu.sg/testbeds/water-distribution-wadi/)
