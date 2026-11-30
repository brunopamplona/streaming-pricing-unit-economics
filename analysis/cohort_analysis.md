# Cohort Analysis

> The Coorte tab in `streaming_pricing_unit_economics.xlsx` runs a 36-month cohort simulation for any selected plan. This document summarizes the analytical framework and key findings across plan types.

---

## Cohort Setup

The cohort simulation models the lifecycle of **1 subscriber acquired at t=0**:

- **t=0:** CAC paid out (negative cash flow = −CAC)
- **t=1 to t=36:** Each month, the surviving fraction of the original cohort generates MC cash flows
- **Survival rate:** `s(t) = s(t−1) × (1 − churn_monthly)`
- **Monthly cash flow:** `CF(t) = MC_cycle × s(t)`
- **Payback month:** First `t` where `Σ CF(0..t) > 0` (i.e., cumulative cash turns positive)

The simulation also runs a **discounted version** using the WACC, computing discounted payback.

---

## Survival Curves by Plan Type

The churn rate is the single most important driver of LTV. The difference between a 2.2% monthly churn (telco bundle) and an 8.0% monthly churn (à la carte sports) is dramatic in survival terms:

| Month | Telco Bundle (2.2%) | À la Carte Standard (6.5%) | OTT Aggregator (3.5%) |
|-------|--------------------|--------------------------|-----------------------|
| 1 | 97.8% | 93.5% | 96.5% |
| 6 | 87.6% | 65.2% | 80.8% |
| 12 | 76.7% | 42.5% | 65.3% |
| 24 | 58.8% | 18.1% | 42.6% |
| 36 | 45.1% | 7.7% | 27.8% |

**At month 36:**
- Telco bundle retains **45%** of its original cohort
- À la carte sports retains only **8%**
- The 37-percentage-point difference in retention explains most of the LTV/CAC gap (5.7× vs. 1.2×)

---

## Payback Analysis

### Simple Payback (No Churn Adjustment)

Simple payback = CAC / MC_monthly. This is an **overoptimistic** metric because it ignores that some subscribers churn before payback is reached.

| Plan | CAC (R$) | MC Monthly (R$) | Simple Payback (mo.) |
|------|---------|----------------|---------------------|
| ConnectTel Bundle | 39.9 | 13.9 | 2.9 |
| Add-on Channel | 12.9 | 3.1 | 4.2 |
| NexStream Essential | 70 (eff.) | 12.1 | 5.8 |
| StreamAlpha Standard | 30 (eff.) | 4.9 | 6.1 |
| SportPrime Premium | 40.0 | 4.4 | 9.0 |

### Churn-Adjusted Payback (From Coorte Tab)

The churn-adjusted payback is the month at which **cumulative survival-weighted cash flows** exceed CAC. It is always ≥ simple payback because early churners never contribute their expected MC.

**The gap between simple and churn-adjusted payback is an indicator of retention risk:**
- Plans with low early churn: gap is small (1–2 months)
- Plans with high early churn: gap can be 3–5+ months

For annual plans, payback is computed at cycle granularity: if `MC_annual_cycle > CAC`, payback = 1 (the first annual payment recovers CAC). Otherwise payback = 2 cycles (13 months) or 99 (never).

---

## Discounted Payback vs. Simple Payback

At an 18% annual WACC (1.39% monthly), the discounted payback is typically 1–2 months longer than the undiscounted payback for plans with 6–12 month paybacks:

| Plan | Churn-Adj. Payback | Discounted Payback | Delta |
|------|-------------------|-------------------|-------|
| NexStream Premium (monthly) | 7 months | 9 months | +2 |
| NexStream Essential (monthly) | 6 months | 8 months | +2 |
| Bundle 3 Providers (monthly) | 7 months | 8 months | +1 |

The discounted payback matters for capital allocation: a plan that takes 9 months to reach discounted payback consumes capital for longer and requires higher LTV to justify the same investment as a plan with 4-month payback.

---

## LTV Reconciliation

A key validation in the model: the **LTV computed from the analytical formula** (Modelo tab) must equal the **sum of discounted cohort cash flows** at month 36 (Coorte tab).

```
LTV_formula = MC_cycle × (1 − r^N) / (1 − r)
LTV_cohort  = Σ_{t=1}^{36} MC × s(t) × discount_factor(t)
```

The Coorte tab shows a reconciliation flag ("OK" / "CHECK") comparing the two. Any discrepancy indicates either a formula error or a mismatch in churn convention between tabs. All plans in this model reconcile correctly.

---

## Implications for CAC Budget Allocation

The cohort simulation directly answers the capital allocation question: **given a fixed subscriber acquisition budget, which plans generate the highest return?**

The decision rule:
1. Rank plans by LTV/CAC
2. Allocate acquisition budget starting from the highest LTV/CAC plan
3. Stop when the marginal LTV/CAC of the next plan falls below the minimum threshold (1.5×)
4. Within plans above the threshold, weight by payback — shorter payback = faster capital recycling

**Practical constraint:** Plans with the highest LTV/CAC (telco bundle) are often supply-constrained (distribution deals, carrier partnership limits). The allocation framework must include both economic return and acquisition volume capacity.

---

## Cohort Survival: Monthly vs. Annual Plans

A key non-obvious finding from the cohort model:

**Annual plans do not simply reduce churn — they defer it.**

For annual plans, churn is measured as the **non-renewal rate at cycle end** (e.g., 28% non-renewal for NexStream Premium annual). The monthly equivalent is ~2.7% — lower than the monthly plan's 2.8%. This difference is partly:
- **Genuine retention effect:** Annual commitment reduces impulsive cancellations
- **Measurement artifact:** You only observe annual churn at the renewal date, not each month

The practical implication: an annual cohort's **cash flow profile is lumpy** (large payment at cycle start, nothing for 11 months) while the **monthly cohort's is smooth**. For cash flow forecasting, model annual and monthly cohorts separately.
