# Assumptions & Limitations

## Model Assumptions

### Economic Parameters (Premissas Tab)

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Blended tax rate | 13.5% | Simplified combination of PIS/COFINS/ISS; validate with fiscal team for real use |
| Payment processing — monthly | 3.2% | Credit card, boleto and billing fees; hypothetical |
| Payment processing — annual | 2.8% | Lower rate for prepaid annual; hypothetical |
| Bad debt / chargebacks — monthly | 2.0% | Hypothetical; actual rates vary by payment method mix |
| Bad debt / chargebacks — annual | 0.8% | Lower for prepaid annual plans |
| WACC (annual) | 18.0% | Illustrative cost of capital for a Brazilian streaming business; adjust to actual |
| LTV horizon | 36 months | 3 years; use multiples of 12 for clean annual cycle alignment |
| LTV/CAC target | 3.0× | Common subscription benchmark |
| LTV/CAC minimum | 1.5× | Below this, the plan destroys value |
| Payback target | 12 months | Hypothetical |
| Churn-price elasticity | 2.0× | +10% price → +20% relative churn; illustrative only — must be measured |

### Churn Modeling

**Assumption:** Constant churn rate per cycle throughout the subscriber lifetime.

**Reality:** Survival curves in subscription businesses are typically **front-loaded** — churn is highest in the first 1–3 months and declines as the surviving cohort becomes more loyal. A constant-churn model **underestimates early-life churn** and **overestimates LTV** relative to a Kaplan-Meier or log-logistic survival model.

**Practical impact:** LTV values in this model should be treated as an upper bound on actual LTV until real cohort data is used to fit the survival curve.

The Coorte tab supports future replacement of the constant-churn assumption with an empirical survival vector — each row can reference a lookup table of month-specific churn rates instead of a fixed value.

### Price Elasticity

**Assumption:** Churn elasticity is constant and symmetric: a 10% price increase raises churn by `elasticity × 10%` relative to base.

**Reality:** Elasticity is non-linear, segment-specific and direction-asymmetric (customers respond differently to increases vs. decreases). The elasticity parameter here is a **placeholder for estimation** via:
- A/B price test (randomized at the subscriber level)
- Geo-holdout experiment (randomized at the DMA/geography level)
- Regression discontinuity at a price change event

The sensitivity analysis (Sensibilidade tab) should be used to identify the range of elasticity values over which a pricing decision remains robust, not to calculate a point estimate.

### Minimum Guarantee (MG)

**Assumption:** MG is treated as fixed monthly cost allocated uniformly across all subscribers in the plan. Shortfall = max(0, MG − (rev_share_total + fixed_license_total)).

**Simplification:** In reality, MG contracts often have:
- Step-down structures (MG decreases as volume increases)
- Quarterly or annual true-up periods (not monthly allocation)
- Content-specific minimums that cannot be reallocated across plans

This model provides a first-order estimate of MG impact. For contract renegotiation analysis, build a dedicated MG model with the specific contractual structure.

### Taxes

**Assumption:** A single blended rate applied uniformly to all plans.

**Reality:** Tax incidence in Brazil for streaming services is complex (ISS vs. ICMS jurisdiction disputes, PIS/COFINS non-cumulative regimes, potential differences by content type). Validate with the fiscal/legal team before using tax assumptions for pricing decisions.

### CAC

**Assumption:** A single CAC per plan, representing the blended cost of acquisition across all channels.

**Reality:** CAC varies significantly by channel (organic, paid search, social, affiliate, telco distribution, trial conversion). Channel-level CAC tracking and attribution are prerequisites for optimizing acquisition mix — see the incrementality playbook for the measurement approach.

---

## Model Limitations

### 1. No cross-plan dynamics

The model treats each plan as independent. It does not model:
- **Upgrade flows:** A subscriber starting on À la Carte migrating to a Bundle
- **Downgrade flows:** A Bundle subscriber downgrading to À la Carte before churning
- **Cannibalization:** A price reduction on one plan reducing revenue from subscribers who would have paid more on another plan

For a full revenue optimization, these flows require a subscriber-level state transition model (Markov chain or cohort-flow model).

### 2. No demand-side volume effects

The price sensitivity analysis maximizes **LTV per subscriber** but does not model how price changes affect new subscriber acquisition volume or trial conversion rates. A price that maximizes per-subscriber LTV may reduce total platform value if it significantly reduces conversion.

The economically correct objective is to maximize **total platform LTV** = LTV_per_subscriber × subscriber_volume, which requires both the supply-side model here and a demand-side elasticity model.

### 3. No seasonality

Streaming platforms typically show strong seasonal patterns — sports rights spikes, year-end gifting, January churn (New Year cancellations), summer activity drops. This model uses flat monthly inputs. Seasonality adjustments require monthly subscriber-level data.

### 4. Constant costs

CDN, cloud, and support costs per subscriber are fixed inputs. In reality:
- CDN costs scale with viewing hours, not subscriber count
- Support costs spike at acquisition and churn events
- Infrastructure costs have step-function behavior (capacity upgrades)

### 5. No multi-year pricing evolution

The model uses a fixed price for the full LTV horizon. It does not model:
- Planned price increases (which change the LTV calculation if churn elasticity is non-zero)
- Grace periods or win-back pricing
- Loyalty pricing for long-tenure subscribers

---

## Recommended Next Steps (From Model to Decision)

| Limitation | Measurement Approach |
|------------|---------------------|
| Churn-price elasticity is assumed | A/B price test or geo-holdout — see `streaming-incrementality-playbook` |
| Constant churn assumption | Fit Kaplan-Meier or Weibull survival curve to real cohort data |
| CAC by channel is blended | Incrementality measurement by channel (geo holdout or matched markets) |
| No demand-volume model | Price test with conversion-rate measurement, not just retention |
| Seasonality ignored | Build monthly seasonal index from historical subscriber count data |
| No upgrade/downgrade flows | Cohort-level state transition model (Markov chain) |
