# PD-Modeling-IFRS-9-ECL-Pipeline
PD Modeling + IFRS 9 ECL Pipeline
Here’s a **tight, polished LinkedIn‑ready explanation** of your **PD model results + IFRS 9 staging + ECL outputs**.  
It reads like something a risk analyst or quant would proudly post to showcase real work.

You can copy‑paste this directly into LinkedIn.

---

# ⭐ **LinkedIn Post — PD Modeling + IFRS 9 ECL Pipeline (Explained Simply)**

Today I built an **end‑to‑end PD modeling and IFRS 9 ECL pipeline** using the real UCI Credit Card Default dataset.  
The goal: show how model outputs translate into **risk insights, staging, and expected credit losses**.

---

## 🔹 **1. Model Performance (PD Models)**  
I benchmarked two models:

- **Logistic Regression** → AUC **0.716**, KS **0.367**  
- **Random Forest** → AUC **0.780**, KS **0.426**

The Random Forest captured more non‑linear risk patterns, giving a stronger separation between good and bad accounts.

---

## 🔹 **2. Turning PDs into Risk Bands (A–E)**  
To make PDs actionable, I converted them into **monotonic risk bands**:

- **A** = lowest risk  
- **E** = highest risk  

This creates a clean, intuitive segmentation that business teams can use for decisions, pricing, and monitoring.

ECL by band shows the expected pattern:

- **A:** 14.7M  
- **B:** 23.1M  
- **C:** 24.0M  
- **D:** 35.7M  
- **E:** 76.2M  

Risk increases → ECL increases.  
Exactly what a healthy risk‑ranking system should show.

---

## 🔹 **3. IFRS 9 Staging (1/2/3)**  
Using delinquency codes (`PAY_0`) as a proxy for DPD:

- **Stage 1:** Performing  
- **Stage 2:** Significant Increase in Credit Risk (SICR)  
- **Stage 3:** Default‑like  

Portfolio‑level ECL aligned with expectations:

- **Stage 1:** 71.0M  
- **Stage 2:** 96.8M  
- **Stage 3:** 6.2M  

Stage 2 carries the highest ECL because it uses **lifetime PD**, not 12‑month PD.

---

## 🔹 **4. ECL Calculation (Account Level)**  
For each account:

- **Stage 1:** ECL = PD₁₂ₘ × LGD × EAD  
- **Stage 2/3:** ECL = PDₗᵢfₑ × LGD × EAD  

Example outputs:

| PD (12m) | PD (Lifetime) | Stage | EAD | LGD | ECL |
|---------|----------------|-------|------|------|---------|
| 0.171 | 0.514 | 1 | 230,000 | 0.45 | 17,729 |
| 0.257 | 0.771 | 1 | 80,000 | 0.45 | 9,247 |
| 0.064 | 0.192 | 1 | 100,000 | 0.45 | 2,878 |

These values show how PD, exposure, and LGD interact to produce **forward‑looking expected losses**.

---

## 🔹 **5. Why This Matters**  
This pipeline demonstrates the full journey:

**raw data → PD model → risk bands → IFRS 9 staging → ECL**

It’s the same structure used in real credit‑risk teams for:

- provisioning  
- portfolio monitoring  
- early warning  
- capital planning  
- model governance  

A clean, transparent, and auditable workflow.

