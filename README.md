# 🏥 Healthcare Insurance Fraud Detection & Root Cause Analysis System

![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?logo=streamlit&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-F7931E?logo=scikit-learn&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-KPI_Dashboard-217346?logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 📌 Executive Summary
Healthcare insurance fraud causes massive financial leakage every year. This project is an **end-to-end Fraud Detection, Root Cause Analysis (RCA), and SIU Audit Prioritization System** built on **5,000 healthcare claims** spanning **11 distinct fraud types**.

It combines **SQL Rule Engines (35+ fraud rules)**, **Machine Learning (Random Forest & Multi-Class Routing)**, **Statistical Anomaly Detection (3-Sigma / Z-Score)**, **Automated Excel KPI Dashboards**, and a **premium Streamlit Web Application** to help Special Investigation Units (SIU) move from reactive claim rejection to proactive, explainable fraud prevention.

---

## 📊 Key Business Impact & Verified KPIs

| Financial KPI | Verified Value |
| :--- | :--- |
| **Total Claims Analyzed** | 5,000 |
| **Total Claim Amount Requested** | ₹88.18 Crore (₹88,18,05,884) |
| **Total Claim Amount Approved** | ₹74.67 Crore (₹74,67,47,508) |
| **Total Deducted / Prevented** | ₹13.50 Crore (₹13,50,58,376) |
| **Average Claim Amount** | ₹1,76,361.18 |
| **Amount at Risk (Fraud Exposure)** | **₹21.55 Crore** (₹21,55,45,373) |
| **Potential Recovery (Approved Fraud)** | **₹14.80 Crore** (₹14,80,88,757) |

| Core Fraud & Risk KPI | Verified Value |
| :--- | :--- |
| **Overall Fraud Rate** | **18.00%** (900 Fraud / 4,100 Legitimate) |
| **Duplicate Claim Rate** | 1.62% (81 claims with `num_insurers_same_event > 1`) |
| **Label Reliability Score** | 79.79% (`fraud_confidence` average) |
| **ICD-Procedure Mismatch Rate** | 5.12% (256 claims) |
| **Blacklisted Provider Claims** | 7.24% (362 claims) |
| **Repeat Offender Patients** | 78 patients (2.46% of 3,171 unique patients) |
| **Average Length of Stay (LOS)** | 15.36 Days |
| **Average Claim Submission Lag** | 12.15 Days |
| **Average Pharmacy Bill Ratio** | 20.82% |
| **Early Policy Claims (<200 days)** | 67 claims (1.34%) |
| **Readmission Claims (<30 days)** | 56 claims (1.12%) |
| **Cashless vs Reimbursement Split** | 65.66% Cashless (3,283) / 34.34% Reimbursement (1,717) |

---

## 🧬 Fraud Taxonomy (11 Categories)

| Fraud Type | Count | Share (%) | Primary Detection Signal |
| :--- | :---: | :---: | :--- |
| **Bill Inflation** | 217 | 24.11% | Low `approval_ratio` (<0.60), high amount gap |
| **Unnecessary Procedure** | 142 | 15.78% | `icd_code_matches_procedure = FALSE` |
| **ICD Upcoding** | 114 | 12.67% | High severity code vs peer baseline (3-StdDev) |
| **Coordinated Ring** | 89 | 9.89% | Shared agent–hospital–TPA network patterns |
| **Duplicate Claim** | 81 | 9.00% | `num_insurers_same_event > 1` (100% fraud precision) |
| **Phantom Provider** | 79 | 8.78% | `provider_blacklist_flag = TRUE` |
| **Pharmacy Fraud** | 69 | 7.67% | `pharmacy_bill_ratio > 0.60` on routine diagnoses |
| **Readmission Fraud** | 56 | 6.22% | `discharge_readmit_gap_days < 7–30` |
| **Staged Accident** | 26 | 2.89% | Blacklisted provider + trauma billing |
| **Pre-existing Hidden** | 18 | 2.00% | `days_since_policy_start < 200` on chronic disease |
| **Fake Policy** | 5 | 0.56% | Policy anomalies + early high-value claims |
| **Identity Fraud** | 4 | 0.44% | Early policy + demographic/coding mismatch |
| **Total** | **900** | **100%** | |

---

## 🏗️ System Architecture & Methodology

### 1. Exploratory Data Analysis (EDA) & KPI Engineering
- Built derived features: `approval_ratio`, `claim_lag_days`, `amount_difference`, `cost_per_day`, `is_early_policy`, `is_short_readmit`.
- Identified deterministic rules (e.g., `num_insurers_same_event > 1` has a **100% fraud rate**).

### 2. Root Cause Analysis (RCA)
- **Global RCA (Decision Tree):** Revealed `approval_ratio < 0.61` (Bill Inflation) and `icd_code_matches_procedure = FALSE` (Clinical Mismatch) as the #1 and #2 root causes.
- **Local Entity RCA:** High-risk hospitals maintain normal Length of Stay (~15.8 days) but inflate **Cost-Per-Day by ~5x** compared to clean peers, proving pure billing markup rather than over-stay.
- **Pharmacy Fraud RCA:** Routine procedures like Normal Delivery (`O80`) and Cataract (`H26.9`) exhibit pharmacy ratios of 75–95%, which is medically impossible.

### 3. SQL Fraud Rule Engine (MySQL — 35+ Rules)
Implemented using CTEs, Window Functions (`LAG`, `DENSE_RANK`), and Self-Joins:
- **Upcoding Outlier (3-StdDev):** Providers exceeding Mean + 3σ of upcoding rate for the same diagnosis.
- **Impossible Day / Burst Billing:** >5 claims filed by one hospital on a single calendar date.
- **Unbundling / Split Billing:** Multiple claims for the same patient on the same day.
- **Out-of-Specialty Billing:** Hospitals treating >10 unrelated unique diagnoses with high fraud counts.
- **Weekend & Holiday Spikes:** >40% of outpatient claims submitted on weekends/national holidays.
- **Deceased / Ghost Provider Billing:** Claims with >365 days submission lag or from blacklisted providers.
- **High Deductible Waivers:** Providers consistently achieving >95% reimbursement-to-billed ratios (industry avg ~65%).
- **Doctor Shopping:** Patients visiting >5 different hospitals for the same primary diagnosis within 30 days.
- **Procedure / Imaging Duplication:** High-cost outpatient workups (>₹20,000) at two facilities within 7 days.
- **Overlapping Inpatient Stays:** Simultaneous admission/discharge dates across two different hospitals.
- **End-of-Year Billing Surges:** >200% spike in claim volume during the final two weeks of the fiscal year.
- **Kickback Referral Loops & Network Clustering:** Agents routing >80% of patients to a single hospital, or hospitals sharing >60% of the exact same patient cohort.

### 4. Machine Learning Pipeline
- **Binary Classifier:** Random Forest with `class_weight='balanced'` and time-based train/test split.
- **Multi-Class Fraud Router:** Predicts the specific fraud category (grouping rare classes <5 into `other_fraud` to avoid overfitting) and routes claims to the appropriate SIU team.
- **Target Leakage Prevention:** Strictly excluded `fraud_type`, `fraud_confidence`, and `ground_truth_source` from model features.
- **Precision@K & Lift Curve:** Simulates review team capacity; reviewing the top 20 prioritized claims captures a disproportionate share of total fraud.

### 5. Interactive Streamlit Web Application
- **Single Claim Checker:** Manual form with 1-click **Demo Presets** (Legitimate, Bill Inflation, Pharmacy Fraud, Duplicate Claim, Phantom Provider).
- **Hybrid AI + Rule Engine:** Combines ML probability with hard deterministic rules and displays Root Cause Flags.
- **Automated SIU Routing:** Outputs predicted fraud type and assigns the investigation team.
- **Batch CSV Upload:** Scores thousands of claims at once and exports predictions as CSV.
- **Model Insights & RCA Tab:** Interactive feature importance and fraud type breakdown charts.

---

## 🛠️ Tech Stack

- **Languages:** Python 3.x, SQL (MySQL)
- **Data Analysis & ML:** Pandas, NumPy, Scikit-Learn
- **Web App & Visualization:** Streamlit, Matplotlib, Seaborn, Plotly
- **Database & BI:** MySQL Workbench, Microsoft Excel (Advanced `COUNTIFS`, `SUMIFS`, `UNIQUE`, Pivot Tables)
- **IDE:** Spyder / Jupyter / VS Code

---

## 📂 Repository Structure

```text
healthcare-fraud-detection/
│
├── data/
│   ├── claimsdataset.csv                  # 5,000 claims dataset (26 columns)
│   └── Dataset_Column_Reference.txt       # Column mapping reference
│
├── sql/
│   └── master_fraud_detection.sql         # Complete 35+ rules & executive KPI queries
│
├── python/
│   ├── eda_claims.py                      # Exploratory Data Analysis
│   ├── hospital_audit_priority.py         # Hospital Risk Scorecard
│   ├── agent_fraud_investigation.py       # Agent Risk & Statistical Significance (p-value)
│   ├── root_cause_analysis.py             # Decision Tree Global & Local RCA
│   └── model_evaluation_master.py         # Multi-class, Temporal & Threshold tuning
│
├── app/
│   └── app1.py                            # Premium Streamlit Web Application
│
├── excel/
│   └── Fraud_Project_Dashboard.xlsx       # 10-sheet automated KPI dashboard
│
├── requirements.txt
└── README.md
