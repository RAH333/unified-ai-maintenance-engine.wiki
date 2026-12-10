# AI Models & Reliability Math

This page explains the algorithms and engineering formulas used inside `src/predictive_ai_engine.py`, `src/preventive_scheduler.py`, and `src/corrective_assistant.py`.

## 1. Hybrid Predictive Maintenance (PdM) Engine
The system combines unsupervised anomaly detection with supervised fault classification:
* **Isolation Forest (Unsupervised):** Trained exclusively on healthy baseline telemetry (`health_state == 0`). It isolates unusual spikes in vibration (`mm/s`), bearing temperature (`°C`), or motor current (`A`) even if a specific failure pattern has never been seen before.
* **Random Forest Classifier (Supervised):** Classifies operating health into three states:
  * `0` – **HEALTHY:** Normal baseline operation.
  * `1` – **WARNING (EARLY WEAR):** Early bearing friction, minor misalignment, or seal degradation.
  * `2` – **CRITICAL (FAULT IMMINENT):** Severe vibration/overheating requiring immediate intervention.
* **Remaining Useful Life (RUL) Estimation:**
  $$\text{Failure Probability} = (0.5 \times P_{\text{Warning}}) + (1.0 \times P_{\text{Critical}})$$
  $$\text{Estimated RUL (Hours)} = \max\left(4, \text{round}((1.0 - \text{Failure Probability}) \times 500)\right)$$

## 2. Dynamic Preventive Maintenance (PM) Adjustment
Instead of relying strictly on static calendar intervals, the PM scheduler adjusts service intervals dynamically:
* **Healthy (`Risk = 0`):** $\text{Adjusted Interval} = 100\% \times \text{Base Interval}$ (`ROUTINE_PM`)
* **Warning (`Risk = 1`):** $\text{Adjusted Interval} = 85\% \times \text{Base Interval}$ (`EXPEDITED_PM`)
* **Critical (`Risk = 2`):** $\text{Adjusted Interval} = 70\% \times \text{Base Interval}$ (`IMMEDIATE_SHUTDOWN_PM`)

## 3. NLP Corrective Maintenance (CM) Assistant
* Uses **TF-IDF (Term Frequency–Inverse Document Frequency)** vectorization and **Cosine Similarity** to compare live symptom descriptions against historical technician repair logs.
* Returns the closest historical Root Cause Analysis (RCA), verified corrective action, required spare part SKU, and expected **MTTR (Mean Time To Repair)**.
