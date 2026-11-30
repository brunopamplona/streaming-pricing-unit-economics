# Unit Economics Analysis

> All figures are illustrative outputs from the model with hypothetical inputs. Open `model/streaming_pricing_unit_economics.xlsx` → **Modelo** tab for the full waterfall.

---

## Contribution Margin by Plan Type

The revenue waterfall reveals dramatically different margin profiles across plan types — driven primarily by the licensing structure, not the list price.

### MC% by Plan Type (Illustrative)

| Plan Type | Avg MC% of Gross Revenue | Driver |
|-----------|--------------------------|--------|
| OTT Aggregator | ~38–45% | Fixed license structure; platform retains all revenue above fixed cost |
| Telco Bundle | ~47% | Fixed fee from telco carrier; below-market CAC |
| Hybrid (SVOD + Ads) | ~43% | Ad revenue supplements low subscription price |
| Add-on Channel | ~22% | Thin rev-share; partially offset by very low fixed costs |
| À la Carte | ~12–20% | Rev-share paid to individual providers; no bundling benefit |
| Multi-provider Bundle | ~11–13% | Multiple rev-share obligations; discount reduces revenue further |

**Key insight:** Plans with the highest list price (À la Carte Sports/Premium at R$44.9) do not necessarily have the highest contribution margin. MC% at 11.7% for the sports à la carte plan is among the worst in the portfolio — the provider's rev-share captures the majority of gross revenue.

---

## The MG Problem: When Fixed Costs Scale Against You

Minimum guarantee (MG) contracts create a distinctive cost structure that is invisible in ARPU-based analysis:

**How it works:**
- The platform commits to paying the provider at least R$X/month regardless of subscriber count
- If rev_share + fixed_license × base < MG, the shortfall is absorbed by the platform
- Per-subscriber shortfall = shortfall_total / subscriber_base

**Implication:** As subscriber count falls, the per-subscriber shortfall **rises**. This creates a negative feedback loop:
1. Churn increases → subscriber base erodes → MG shortfall per subscriber rises → effective MC per subscriber falls → LTV falls → less investment justified → acquisition slows → further base erosion

The OTT Aggregator plans in this model carry the largest MG exposure. The model calculates per-subscriber shortfall allocation explicitly — see column "(-) Shortfall MG" in the Modelo tab.

---

## LTV/CAC Ranking

The full ranking is in the **Resumo** tab. Summary by strategic recommendation:

### Scale (LTV/CAC ≥ 3.0×, payback ≤ 12 months)

| Plan | Type | LTV/CAC | Payback (months) |
|------|------|---------|-----------------|
| ConnectTel Bundle | Telco Bundle | 5.7× | 3.6 |
| Add-on — Premium Channel | Add-on | 3.0× | 3.8 |

Telco bundle is the highest-value plan in the portfolio by a significant margin. The constraint is distribution capacity, not economics.

### Optimize (1.5× ≤ LTV/CAC < 3.0×)

| Plan | Type | LTV/CAC | Key Lever |
|------|------|---------|-----------|
| NexStream Essential | OTT Aggregator | 2.8× | Subscriber base growth reduces MG shortfall per user |
| NexStream Premium (annual) | OTT Aggregator | 2.6× | Annual cycle improves retention |
| StreamAlpha Standard (annual) | À la Carte | 2.5× | Annual billing reduces churn vs. monthly |
| NexStream Premium (monthly) | OTT Aggregator | 2.7× | High MC% but long payback |
| Bundle 3 Providers | Multi-provider | 2.6× | Bundle discount justified by churn reduction |
| StreamAlpha Ad-Supported | Hybrid | 2.4× | Dependent on ad CPM stability |
| Bundle 3 (annual) | Multi-provider | 2.2× | Annual cycle; complex rev-share |

### Review Price / License (LTV/CAC < 1.5×)

| Plan | Type | LTV/CAC | Problem |
|------|------|---------|---------|
| SportPrime — Sports & Premium (monthly) | À la Carte | 1.2× | High provider rev-share; high churn |
| Bundle 2 Providers (monthly) | Multi-provider | 1.5× | Insufficient churn benefit for discount given |
| SportPrime — Sports & Premium (annual) | À la Carte | 1.5× | Annual improves marginally but still at threshold |

Sports/premium content has structurally challenging economics: high list price drives high provider rev-share expectations, while content seasonality (live sports) creates spiky churn patterns.

---

## Annual vs. Monthly Billing Cycle Economics

A consistent pattern across all plan types: **annual billing improves LTV/CAC relative to the monthly equivalent** — but the mechanism differs by plan type.

| Effect | Annual Plans | Why |
|--------|-------------|-----|
| Churn rate | Lower non-renewal (annual commitment) | Switching cost and payment friction |
| Payment processing fee | Lower (2.8% vs. 3.2%) | No monthly billing cycles |
| Bad debt / chargebacks | Much lower (0.8% vs. 2.0%) | Prepaid upfront |
| CAC | Slightly higher | More qualified acquisition needed |
| Payback | 1 cycle (if MC > CAC) vs. 6–10 months | First annual payment covers CAC |

**The payback insight:** For plans where `MC_annual > CAC`, payback is literally Month 1. The LTV/CAC multiple then measures how much additional value is generated beyond the first cycle — a structurally different profile than monthly plans where payback takes 6–10 months.

---

## MRR Concentration Risk

A portfolio risk metric: how concentrated is MRR across plan types?

| Plan Type | % of Illustrative MRR | Subscriber Count |
|-----------|----------------------|-----------------|
| OTT Aggregator | ~37% | ~250K |
| À la Carte | ~28% | ~262K |
| Telco Bundle | ~10% | ~90K |
| Multi-provider Bundle | ~18% | ~84K |
| Hybrid (SVOD + Ads) | ~4% | ~80K |
| Add-on Channel | ~3% | ~55K |

**Concentration risk:** OTT Aggregator contributes 37% of MRR while also carrying the highest MG exposure. If the aggregator subscriber base erodes due to competitive pressure (global SVOD adding similar content), both MRR and per-subscriber margins deteriorate simultaneously.

**Diversification principle:** A healthy streaming portfolio maintains multiple plan types with uncorrelated churn drivers — telco bundle (structural retention), hybrid (price-sensitive segment), annual plans (committed subscribers), and à la carte (trial-friendly entry point).
