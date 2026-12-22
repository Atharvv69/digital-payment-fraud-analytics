# Digital Payment Fraud Detection & Transaction Monitoring Analytics

An end-to-end transaction monitoring and rule-based fraud analytics notebook built on the **PaySim Mobile Money Transaction Dataset** (`ealaxi/paysim1`, **6,362,620** simulated transactions across **743** hourly steps).

## Business Problem

Payment monitoring teams face a trade-off between **missed fraud losses** (when fixed-amount rules miss mid-sized account takeovers) and **alert fatigue** (when broad rules flood analysts with false alarms). This project audits synthetic mobile-money behavior, separates **pre-transaction signals** (known before settlement) from **post-transaction reconciliation signals**, calibrates interpretable rules strictly on an early window (`step <= 520`), and evaluates them on an unseen out-of-time window (`step > 520`).

> **Note:** PaySim is a synthetic simulator, not real bank production data. Rules derived here are analytical starting points and hypotheses to test on real banking logs rather than production-ready bank rules.

## Dataset

- **Source:** [PaySim Mobile Money Simulator (`ealaxi/paysim1`)](https://www.kaggle.com/datasets/ealaxi/paysim1)
- **Size:** 6,362,620 rows × 11 columns (downcast on read from ~705.79 MB to **388.13 MB**, a **45.0%** RAM reduction)
- **Key Simulator Quirks Identified:**
  - **100% of frauds** (`8,213` cases; `0.1291%` overall rate; `12.06B` loss) occur only in `TRANSFER` (`4,097`) and `CASH_OUT` (`4,116`).
  - **2,151,495 `'M'` merchant rows** (`33.81%` of data, all `PAYMENT`) have zeroed destination balances (`oldbalanceDest == 0`, `newbalanceDest == 0`) and `0` frauds, so they are isolated before checking destination discrepancies.
  - Built-in `isFlaggedFraud` triggers only **16 times** overall (**0.1948%** recall, **0.6452%** value captured).

## Key Out-of-Time Results (`step > 520`, `n = 280,613`, `2,432` frauds)

Thresholds were calibrated strictly on `step <= 520` (`6,082,007` txns, `5,781` frauds; `Q95_cal = 957,210.85`). Clean operational rules are reported separately from rules that rely on PaySim's artificial `10M` transaction cap:

| Rule / Strategy | Category | Precision | Recall | F1-Score | Alerts / 10k | FP:TP | Value Capture |
|---|---|---|---|---|---|---|---|
| `Baseline: isFlaggedFraud` | Baseline | 100.00% | 0.41% | 0.82% | 0.36 | 0.00 | 1.28% |
| `P1 (Pre-tx Clean): High-Value >= Q95_cal` | Clean Pre-tx | 14.74% | 32.81% | 20.34% | 192.90 | 5.78 | 87.29% |
| `P2 (Pre-tx Clean): Funded Util >= 90%` | Clean Pre-tx | 69.98% | 97.37% | 81.43% | 120.59 | 0.43 | 85.45% |
| `Combo Pre-tx Clean (P1 \| P2)` | Clean Pre-tx Combo | 30.07% | 99.55% | 46.18% | 286.94 | 2.33 | 99.99% |
| `R1 (Post-tx Clean): Naive Zeroed Origin` | Clean Post-tx | 4.09% | 96.96% | 7.84% | 2,055.79 | 23.46 | 83.83% |
| `R2 (Post-tx Clean): Exact Ledger Drain` | Clean Post-tx | 100.00% | 96.96% | 98.46% | 84.03 | 0.00 | 83.83% |
| `Combo Post-tx Clean (R2 \| R3)` | Clean Post-tx Combo | 100.00% | 98.23% | 99.11% | 85.14 | 0.00 | 92.38% |
| `Combo Hybrid Clean (P2 \| R2 \| R3)` | Clean Hybrid Combo | 70.25% | 98.64% | 82.06% | 121.70 | 0.42 | 94.00% |
| `Artifact: P3 (Exact Cent Drain \| 10M Cap)` | Simulator Artifact | 100.00% | 99.51% | 99.75% | 86.24 | 0.00 | 99.79% |
| `Artifact Combo: P2 \| 10M-Cap` | Simulator Artifact | 70.43% | 99.51% | 82.48% | 122.45 | 0.42 | 99.79% |

## How to Run Locally

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Provide access to the PaySim dataset using **either** option:
   - Set `PAYSIM_DATA_PATH` to your local PaySim `.csv` file or directory, **or**
   - Let `kagglehub` fetch `ealaxi/paysim1` automatically on first run.
3. Open or execute the notebook:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace digital_payment_fraud_analytics.ipynb
   ```
