# 🛡️ UPI Fraud Pattern Analysis

> Behavioural risk profiling of **100,000 real UPI transactions** across India — identifying fraud clusters by transaction type, time of day, and amount anomaly, with a weighted explainable risk scoring model (0–100 pt output).

---

## 📌 Project Overview

This project performs end-to-end fraud intelligence analysis on UPI transaction data, combining exploratory data analysis, fraud type profiling, temporal pattern detection, and a rule-based risk scoring model — all visualised through a multi-page Power BI dashboard.

| Metric | Value |
|---|---|
| Total Transactions | 100,000 |
| Fraud Cases | 2,309 |
| Fraud Rate | 2.31% |
| Total Fraud Value | ₹944.1L |
| High Risk Flagged | 2,080 |
| Avg Portfolio Risk Score | 34.3 / 100 |

---

## 📁 Project Structure

```
UPI-FRAUD-PATTERN-ANALYSIS/
├── data/
│   ├── analysis_summaries/        # Intermediate analysis outputs
│   └── upi_transactions_raw.csv   # Raw transaction dataset (100K rows)
├── excel/
│   └── upi_transactions_clean.xlsx  # Cleaned & feature-engineered dataset
├── notebooks/
│   ├── Data_Generation.ipynb      # Synthetic data generation logic
│   └── EDA_Analysis.ipynb         # Exploratory data analysis & feature engineering
├── powerbi/
│   └── UPI.pbix                   # Power BI dashboard file (4 report pages)
├── screenshots/
│   ├── 01_overview.jpg            # Dashboard: Overview page
│   ├── 02.png                     # Dashboard: Transaction Analysis page
│   ├── 03.png                     # Dashboard: Time Analysis page
│   ├── 04.png                     # Dashboard: Fraud Types page
│   └── 05.png                     # Dashboard: Risk Model page
└── README.md
```

---

## 📊 Dashboard Pages

### Page 1 — Overview
High-level KPI summary with total transactions, fraud rate, fraud value, and high-risk flagged count. Navigation panel linking to all four analytical modules.

### Page 2 — Transaction Analysis
- **Fraud Rate by Transaction Type** — COLLECT transactions show the highest fraud rate at **7.46%**, nearly 4× the average
- **Fraud Rate by Amount Bracket** — Very Large transactions (₹50K+) carry a **61.77%** fraud rate
- **Transaction Type Performance Summary** table with fraud cases, avg amount, and % of fraud

### Page 3 — Time Analysis
- **Fraud Incidents by Hour of Day** — Peak fraud activity at **01:00h**
- **Fraud Rate by Day of Week** — Tuesday is the highest-risk day (2.48%)
- **Time Window Fraud Concentration** — Late Night (12am–5am) runs at **9.47%** fraud rate, **4.10×** baseline

### Page 4 — Fraud Types
- **6 distinct fraud categories**: Phishing, Fake Collect, Account Takeover, SIM Swap, Merchant Fraud, Screen Share
- **Dominant type**: Phishing (32.3% of cases, avg ₹64,999 stolen)
- **Device Change Rate**: 21.2% — highest in Account Takeover (72.2%) and SIM Swap (68.0%)
- Behavioural profile table with avg hour of attack per fraud type

### Page 5 — Risk Model
- **Weighted scoring formula**: `Type(25) + Time(20) + Amount(25) + Behaviour(30) = 100 pts`
- **Fraud Rate by Risk Tier**: Low Risk 0.3% → Critical Risk 84%+
- **Optimal threshold**: Score ≥ 60 (Fraud Catch Rate: 39.9%, Review Burden: 2.1%)
- **Behavioural Flag Analysis**: `device_change=1` gives a **43.31× lift** over baseline

---

## 🔍 Key Findings

1. **COLLECT transactions are highest risk** — 7.46% fraud rate vs. 1.66–1.75% for P2P and P2M
2. **Very large transactions (₹50K+) are disproportionately fraudulent** — 61.77% fraud rate, though rare in volume
3. **Late-night hours (12am–5am) are 4× more dangerous** — fraudsters exploit reduced user vigilance
4. **Phishing and Account Takeover together account for ~51% of all fraud** and the highest average stolen amounts (₹63K–₹65K)
5. **Device change is the strongest single behavioural fraud signal** — 43.31× lift over baseline when flagged
6. **A threshold of 60 optimally balances** fraud catch rate (~40%) against review burden (~2%)

---

## 🧠 Risk Scoring Model

The model assigns a 0–100 risk score using four weighted components:

| Component | Weight | Logic |
|---|---|---|
| Transaction Type | 25 pts | COLLECT = high risk; SELF_TRANSFER = low |
| Time of Day | 20 pts | Late night (12–5am) scores highest |
| Amount Bracket | 25 pts | Very Large (₹50K+) = maximum score |
| Behavioural Flags | 30 pts | New receiver + device change = critical |

**Risk Tiers:**
- 🟢 Low Risk: Score < 40 → 0.3% fraud rate
- 🟡 Medium Risk: Score 40–59 → 1.7% fraud rate
- 🟠 High Risk: Score 60–79 → 11.2% fraud rate
- 🔴 Critical Risk: Score ≥ 80 → 84%+ fraud rate

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python (Jupyter) | Data generation, EDA, feature engineering |
| Pandas / NumPy | Data manipulation |
| Matplotlib / Seaborn | Exploratory visualisations |
| Power BI Desktop | Interactive dashboard (4 pages) |
| Excel | Cleaned dataset storage |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Power BI Desktop (free, Windows)
- Jupyter Notebook

### Run the Notebooks

```bash
# Clone the repository
git clone https://github.com/your-username/upi-fraud-pattern-analysis.git
cd upi-fraud-pattern-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn openpyxl jupyter

# Launch notebooks
jupyter notebook notebooks/
```

Run `Data_Generation.ipynb` first to regenerate the raw dataset, then `EDA_Analysis.ipynb` for the full analysis pipeline.

### Open the Dashboard

Open `powerbi/UPI.pbix` in **Power BI Desktop**. The file references the cleaned Excel file at `excel/upi_transactions_clean.xlsx` — ensure the path is correct in Power BI's data source settings.

---

## 📸 Screenshots

| Page | Preview |
|---|---|
| Overview | ![Overview](screenshots/01_overview.jpg) |
| Transaction Analysis | ![Transaction](screenshots/02.png) |
| Time Analysis | ![Time](screenshots/03.png) |
| Fraud Types | ![Fraud Types](screenshots/04.png) |
| Risk Model | ![Risk Model](screenshots/05.png) |

---

## 📄 License

This project is for educational and portfolio purposes. The transaction dataset is synthetically generated and does not represent real individuals or accounts.

---

*Built with Python · Power BI · Pandas | UPI Fraud Intelligence Platform · India*