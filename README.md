# Streaming Pricing & Unit Economics Framework

**Subscription Pricing & Monetization Analytics** — a financial and analytical framework for evaluating pricing strategies, subscription unit economics, LTV/CAC dynamics, cohort profitability and price sensitivity in streaming businesses.

> **Disclaimer:** All providers, plans, prices and subscriber counts in this repository are entirely fictional and created for analytical and portfolio purposes. No real company's proprietary data, contracts or metrics are represented.

---

## Business Problems Addressed

| Problem | Analytical Capability Demonstrated |
|---------|-----------------------------------|
| What is the economically optimal price for each plan? | Pricing Analytics & Willingness-to-Pay |
| Which plans generate the highest contribution margin? | Unit Economics & Revenue Waterfall |
| Which plan types recover CAC fastest? | Growth Economics & Payback Analysis |
| How do price changes affect LTV across plan types? | Monetization Strategy & Sensitivity Analysis |

---

## Repository Structure

```
streaming-pricing-unit-economics/
├── README.md
├── model/
│   └── streaming_pricing_unit_economics.xlsx   ← main model (7 tabs)
├── analysis/
│   ├── pricing_analysis.ipynb                  ← Python notebook: waterfall, LTV/CAC, cohort, sensitivity
│   ├── unit_economics.md                       ← per-plan contribution margin analysis
│   ├── cohort_analysis.md                      ← 36-month survival & payback
│   └── price_sensitivity.md                    ← price × churn elasticity findings
├── documentation/
│   ├── business_context.md                     ← problem framing & market context
│   ├── methodology.md                          ← revenue waterfall & LTV formula
│   ├── pricing_strategy.md                     ← plan portfolio & pricing rationale
│   └── assumptions_limitations.md              ← model boundaries & next steps
└── images/
    └── (screenshots & charts exported from the model)
```

---

## Model Overview — 7 Tabs

| Tab | Purpose |
|-----|---------|
| **Leia-me** | Navigation guide, methodology summary, color conventions |
| **Premissas** | Global parameters: tax rate, payment fees, bad debt, WACC, LTV horizon, churn elasticity |
| **Planos** | Input catalog — 14 fictional plans across 6 types (all blue cells editable) |
| **Modelo** | Revenue waterfall per plan: gross revenue → contribution margin → LTV → LTV/CAC → payback |
| **Coorte** | Month-by-month cohort simulation (36 months): survival, cumulative cash, payback reconciliation |
| **Sensibilidade** | Price × churn sensitivity grid and price-optimization curve for the selected plan |
| **Resumo** | Executive dashboard: MRR, MC%, LTV/CAC by plan type and billing cycle, ranking + recommendation |

---

## Plan Portfolio — 6 Types, 14 Plans

| Type | Plans | Key Economic Driver |
|------|-------|-------------------|
| À la carte | P01–P05 | Individual content licensing; margin limited by take rate |
| Multi-provider Bundle | P06–P08 | Discount justification vs. à la carte sum; churn reduction |
| OTT Aggregator | P09–P11 | Fixed license cost structure; high fixed cost per subscriber |
| Telco Bundle | P12 | Structural churn reduction; cross-subsidized CAC |
| Channel Add-on | P13 | Low CAC, low price; fast payback |
| Hybrid (SVOD + Ads) | P14 | Ad revenue offsets low subscription price; margin depends on CPM |

---

## Key Metrics — Illustrative Results

| Metric | Portfolio |
|--------|-----------|
| Total subscribers (illustrative base) | ~820K |
| Weighted LTV/CAC | ~2.8× |
| Best LTV/CAC (Telco Bundle) | 5.7× |
| Worst LTV/CAC (Sports à la carte) | 1.2× |
| Plans at or above 3.0× target | 3 of 14 |
| Monthly churn range | 2.2% – 9.0% |

### Executive Dashboard (Excel model)

![Executive Dashboard — Summary Tab](images/resumo-screenshot-01.jpg)

![MRR & Contribution Margin by Plan Type](images/resumo-screenshot-02.jpg)

### Unit Economics — LTV/CAC & Payback (Excel model)

![Unit Economics — LTV/CAC Ranking and Payback Analysis](images/unit-economics-01.jpg)

### Price Sensitivity (Excel model)

![Price Sensitivity Grid — NexStream Premium](images/sensibilidade-01.jpg)

### Python Notebook Charts

![LTV/CAC Ranking — All 14 Plans](images/ltv_cac_ranking.png)

![Revenue Waterfall — Best vs Worst Plan](images/revenue_waterfall.png)

![Cohort Survival & Cumulative Cash Flow](images/cohort_survival.png)

![Price Sensitivity — NexStream Premium with Churn Elasticity](images/price_sensitivity.png)

---

## Revenue Waterfall Logic

```
Gross revenue (after promo discount)
(+) Net ad revenue
(−) Taxes (PIS/COFINS/ISS — simplified blended rate)
(−) Provider revenue share = (1 − take rate) × net revenue
(−) Fixed license per subscriber
(−) Minimum guarantee shortfall (allocated per subscriber)
(−) Payment processing fee
(−) Bad debt / chargebacks
(−) CDN / cloud infrastructure
(−) Customer support
= Contribution Margin (MC)
```

**LTV Formula:**

```
LTV = MC_per_cycle × (1 − r^N) / (1 − r)
where r = (1 − churn_cycle) / (1 + discount_rate_cycle)
      N = number of cycles in LTV horizon
```

---

## How to Use

1. Open `model/streaming_pricing_unit_economics.xlsx` in Excel
2. Adjust global parameters in **Premissas** (blue/yellow cells)
3. Modify plan inputs in **Planos** (blue cells only)
4. All derived metrics in **Modelo**, **Coorte** and **Sensibilidade** update automatically
5. Executive view in **Resumo**

To evaluate a new pricing scenario: change the price in the **Planos** tab → review LTV/CAC impact in **Modelo** → check payback trajectory in **Coorte** → test price × churn trade-off in **Sensibilidade**

---

## Analytical Skills Demonstrated

- Subscription economics modeling (LTV, CAC, payback, churn)
- Revenue waterfall from gross price to contribution margin
- Multi-plan portfolio pricing strategy
- Cohort survival analysis and discounted cash flow
- Price elasticity modeling and sensitivity grids
- Executive dashboard design for monetization decisions
- Minimum guarantee (MG) economics and shortfall allocation

---

## License

MIT License — see [LICENSE](LICENSE)
