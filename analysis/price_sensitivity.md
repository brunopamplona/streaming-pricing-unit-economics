# Price Sensitivity Analysis

> The Sensibilidade tab in `streaming_pricing_unit_economics.xlsx` runs two sensitivity grids for the plan selected in the Coorte tab. This document explains the framework and key findings.

---

## Analytical Framework

### The Core Trade-off

A price increase simultaneously affects LTV through two opposing channels:

1. **Positive:** Higher MC per surviving subscriber (more revenue per cycle)
2. **Negative:** Higher churn (fewer subscribers survive to generate future MC)

The net effect on LTV depends on the relative strength of these two channels, governed by **churn-price elasticity**:

```
churn_adjusted(Δp) = churn_base × (1 + elasticity × Δp)
```

Where `Δp` is the fractional price change (e.g., +0.10 = +10%).

At elasticity = 2.0 (the model default):
- A 10% price increase → churn rises by 20% relative to base
- A 20% price increase → churn rises by 40% relative to base

**This elasticity is a placeholder.** It must be measured empirically — the value will differ by plan type, subscriber segment, competitive environment and price range. See the incrementality playbook for measurement approaches.

---

## Grid 1: LTV/CAC Sensitivity (Price × Churn Multiplier)

The first grid fixes the relationship between price and churn (independent variation) to show the **structural sensitivity** of LTV/CAC to both parameters simultaneously. This answers: "If I'm wrong about churn by X%, how much does that change the economics?"

**Example output for NexStream Premium (monthly, base case: LTV/CAC = 2.69×):**

| Δ Price \ Churn multiplier | 0.6× | 0.8× | 1.0× (base) | 1.2× | 1.4× |
|---------------------------|------|------|-------------|------|------|
| −20% | 1.06× | 0.98× | 0.90× | 0.84× | 0.78× |
| −10% | 2.10× | 1.94× | 1.80× | 1.67× | 1.55× |
| 0% | 3.14× | 2.90× | **2.69×** | 2.49× | 2.32× |
| +10% | 4.19× | 3.86× | 3.58× | 3.32× | 3.09× |
| +20% | 5.23× | 4.83× | 4.47× | 4.15× | 3.86× |

**Key readings:**
- The plan crosses the 3.0× strategic target at +10% price — even at 1.4× base churn
- The plan falls below 1.5× minimum at −10% price if churn is at or above base
- Churn must increase by more than 1.4× to wipe out the benefit of a +10% price increase

**How to use this grid:**
Before approving a price change, identify the minimum churn increase that would make the change value-destructive. If your experiment or market intelligence suggests actual churn increase will be below that threshold, the price increase is likely value-creating.

---

## Grid 2: Price Optimization Curve (With Churn Elasticity)

The second grid combines price and churn into a single curve using the elasticity assumption, then plots LTV as a function of price change. This identifies the **LTV-maximizing price** for a single subscriber.

**Key findings for NexStream Premium (monthly):**

| Δ Price | List Price | Adj. Churn | MC/Cycle (R$) | LTV (R$) | LTV/CAC |
|---------|-----------|------------|--------------|---------|---------|
| −20% | R$51.9 | 1.68% | 9.0 | ~200 | 2.11× |
| −10% | R$58.4 | 2.24% | 11.3 | ~230 | 2.42× |
| 0% | R$64.9 | 2.80% | 13.5 | ~255 | **2.69×** |
| +10% | R$71.4 | 3.36% | 15.7 | ~286 | 3.01× |
| +20% | R$77.9 | 3.92% | 18.0 | ~315 | 3.32× |
| +30% | R$84.3 | 4.48% | 20.2 | ~342 | 3.60× |
| **+40%** | **R$90.8** | **5.04%** | **22.4** | **~360 (peak)** | **3.79×** |

At elasticity = 2.0, the LTV-maximizing price for this plan is approximately **+30–40% above current list price**. At elasticity = 3.0, the optimum shifts lower (higher churn sensitivity makes price increases more costly). At elasticity = 1.0, the optimum shifts higher.

**Critical caveat:**
This LTV optimization **maximizes value per subscriber acquired, not total platform value.** If a 30% price increase also reduces conversion by 25%, total LTV may fall even as per-subscriber LTV rises. A complete price optimization must model both dimensions simultaneously.

---

## Practical Application: Price Change Decision Framework

### Step 1: Classify the plan type

| Plan Type | Expected Elasticity Range | Preferred Test Method |
|-----------|--------------------------|----------------------|
| Telco bundle | Low (0.5–1.0) | Difficult to test; use market comparison |
| Annual SVOD | Moderate (1.0–1.5) | A/B at renewal; geo-holdout |
| Monthly SVOD | Moderate to high (1.5–2.5) | A/B price test |
| Sports/seasonal | High (2.5–4.0) | Geo-holdout (seasonality complicates A/B) |
| Hybrid / ad-supported | High (2.5–3.5) | A/B at acquisition |

### Step 2: Run sensitivity analysis before the test

Using Grid 1 (independent price × churn variation):
- Identify the **churn breakeven** at the proposed price change: "At what churn multiplier does the price increase become value-neutral?"
- If the breakeven is above your upper-bound estimate of actual churn impact, the test is worth running

### Step 3: Design the experiment

The price test should measure:
- **Activation rate:** Did the price change affect new subscriber conversion?
- **Early churn (months 1–3):** The most sensitive signal for LTV impact
- **Holdout group:** At least 20% of target population kept at current price as control
- **Statistical power:** At typical streaming churn rates, detecting a 1 p.p. churn difference requires at minimum 5,000 subscribers per arm per month

For platforms with geographic variation, a geo-holdout (treating markets as the unit of randomization) avoids cross-contamination and captures demand-side volume effects simultaneously.

### Step 4: Interpret results with the model

After the test, update the model with:
1. The measured churn change (`Δchurn` in Planos tab)
2. The measured conversion change (adjusts subscriber base projection)
3. Recalculate LTV/CAC under new parameters

Compare to the pre-test prediction. The **model accuracy** (how close the prediction was to observed results) is itself a signal about the quality of the elasticity assumption — and input for calibrating future sensitivity analyses.

---

## LTV Optimization vs. Revenue Optimization

A common confusion in pricing decisions: **maximizing ARPU ≠ maximizing LTV ≠ maximizing total revenue.**

| Objective | Optimizes | Ignores |
|-----------|-----------|---------|
| Maximize ARPU | Revenue per active subscriber | Churn impact, subscriber volume |
| Maximize LTV/subscriber | Per-subscriber lifetime value | Volume effects, acquisition costs |
| Maximize total LTV | Total platform value | None — this is the correct objective |
| Maximize short-term MRR | Current monthly revenue | Future churn, CAC payback |

The model in this repository optimizes **LTV/CAC per plan**, which is the correct input for the **capital allocation decision** (where to invest acquisition budget). It is not the final word on the optimal price — that requires a demand model and total value optimization.
