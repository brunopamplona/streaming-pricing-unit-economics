# Methodology

## Overview

The model calculates unit economics for each plan using a **revenue waterfall** from gross list price to contribution margin, then discounts expected cash flows over a defined LTV horizon to compute LTV, LTV/CAC and payback.

All calculations are **per subscriber, per billing cycle**. Monthly and annual plans are normalized to monthly equivalents for cross-plan comparison.

---

## Revenue Waterfall

Each step in the waterfall is computed as a function of either gross revenue or a fixed cost per subscriber per cycle:

```
(1) Gross revenue = list_price × (1 − promo_discount)
(2) + Net ad revenue          [ad-supported plans only; R$/subscriber/month]
(3) − Taxes                   [blended rate × gross_revenue]
(4) − Provider revenue share  = (1 − take_rate) × (gross_revenue − taxes)
                              [0% if take_rate = 100%, i.e., platform retains all; pays fixed license instead]
(5) − Fixed license           [R$/subscriber/month; used when take_rate = 100%]
(6) − MG shortfall            [max(0, MG_plan − (rev_share + fixed_license × base)) / base]
(7) − Payment processing fee  [% × gross_revenue; varies by cycle]
(8) − Bad debt / chargebacks  [% × gross_revenue; lower for annual prepaid]
(9) − CDN / cloud             [R$/subscriber/month]
(10)− Customer support        [R$/subscriber/month]
= Contribution Margin (MC) per cycle
```

**Take rate interpretation:**
- Take rate = 30% → platform retains 30% of net revenue after taxes; 70% goes to provider
- Take rate = 100% → platform retains 100% of revenue; pays provider a fixed license fee instead of rev share
- OTT Aggregator plans use take_rate = 100% with a fixed license per subscriber

**Minimum guarantee (MG):**
When the total monthly payment to a provider (rev_share + fixed_license × base) falls below the contractual MG, the difference is a shortfall. This shortfall is allocated per subscriber in the plan. As subscriber count falls, cost per subscriber rises — a critical fixed-cost risk in declining plans.

---

## LTV Calculation

LTV is computed as the **discounted present value of expected contribution margin cash flows** over a defined horizon, accounting for monthly churn:

```
LTV = MC_cycle × Σ_{k=0}^{N-1} r^k

where:
  r = (1 − churn_cycle) / (1 + discount_rate_cycle)
  N = number of cycles in LTV horizon (default: 36 months)
  discount_rate_cycle = WACC_annual / (12 / months_per_cycle)
```

This simplifies to the closed form:

```
LTV = MC_cycle × (1 − r^N) / (1 − r)
```

**Annual plan churn convention:**
For annual plans, `churn_cycle` represents the **non-renewal rate per annual cycle** (not monthly churn). To enable comparison, the model also shows the **monthly churn equivalent**:

```
churn_monthly_eq = 1 − (1 − churn_annual)^(1/12)
```

---

## CAC Effective

The effective CAC per paying subscriber includes the cost of converting trial users:

```
CAC_effective = CAC_paid + (trial_days / 30) × variable_costs_monthly / trial_conversion_rate
```

Where `variable_costs_monthly` = CDN + support (costs incurred during the trial period even without payment).

For plans with no trial: `CAC_effective = CAC_paid`.

---

## Payback Period

**Simple payback** (no churn adjustment):
```
payback_months = CAC_effective / MC_monthly_eq
```

Annual plans: payback = 1 cycle (the first annual payment covers CAC) if `MC_annual > CAC`, else 13 (second cycle). Returns 99 if the plan never pays back within the LTV horizon.

**Churn-adjusted payback** (from the Coorte tab):
The month `t` at which the **cumulative net cash flow** (sum of survival-weighted MC, discounted) first exceeds the CAC. This is the operationally relevant measure — it accounts for the fact that a fraction of subscribers churn before payback is reached.

---

## Cohort Simulation (Coorte Tab)

For one cohort of 1 subscriber at acquisition:

| Month t | Survival s(t) | Cash flow CF(t) | Cumulative CF |
|---------|--------------|----------------|---------------|
| 0 | 1.0 | −CAC | −CAC |
| 1 | 1.0 | MC_cycle | −CAC + MC |
| 2 | (1−churn) | MC × s(2) | ... |
| t | s(t−1)×(1−churn) | MC × s(t) | Σ CF |

The model tracks both **undiscounted cumulative cash** and **WACC-discounted cumulative cash** to compute both payback and discounted payback, and reconciles total discounted CF at month 36 with the LTV computed in the Modelo tab.

---

## Sensitivity Analysis (Sensibilidade Tab)

Two grids, applied to the plan selected in the Coorte tab:

**Grid 1 — LTV/CAC: price change × churn multiplier**

A 5×5 matrix varying:
- Price: −20% to +20% of list price (5% steps)
- Churn: 0.6× to 1.4× of base churn

Revenue-proportional costs (taxes, rev share, payment fees) scale with price. Fixed costs per subscriber (license, CDN, support) remain constant.

**Grid 2 — Price optimization curve with churn elasticity**

```
churn_adjusted(Δp) = churn_base × (1 + elasticity × Δp)
```

The model sweeps price from −20% to +30% and plots the resulting LTV. The price that maximizes LTV per subscriber is marked. This is a **partial optimization** — it ignores demand-side volume effects and should be treated as an upper bound on the benefit of price increases.

---

## Color Convention

| Color | Meaning |
|-------|---------|
| Blue text | Hardcoded input (editable) |
| Black text | Formula (do not overwrite) |
| Green text | Direct link to another tab |
| Yellow fill | Key assumption or selector cell |
