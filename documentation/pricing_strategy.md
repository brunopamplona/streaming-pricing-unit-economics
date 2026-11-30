# Pricing Strategy

## Plan Portfolio Design

The model covers six plan types that collectively represent the full spectrum of streaming distribution models. Each type has a structurally distinct margin profile:

---

### 1. À la Carte

**Structure:** Revenue sharing with individual content providers. Platform retains a take rate (e.g., 25–35%) of net revenue after taxes; the rest goes to the provider.

**Economics:** Margin is primarily driven by the take rate. At typical take rates of 20–35%, gross contribution margins before fixed costs range from 10–20% of list price — the thinnest in the portfolio.

**Churn profile:** Highest monthly churn (5.5%–8.0%) due to lack of content bundling. Subscribers cancel when their primary show/season ends.

**Strategic implication:** À la carte plans require either higher prices or lower CAC to be viable at LTV/CAC ≥ 3×. At the current CAC levels modeled, most à la carte plans land at 1.2×–2.5×, below the strategic target.

---

### 2. Multi-Provider Bundle

**Structure:** Combined subscription covering 2–3 providers under a discounted bundle price. The platform negotiates a single rev-share across the bundle.

**Economics:** Bundle discount (3–8% off combined list) reduces revenue, but the same take rate applies to the lower base. The economic case for bundling is **churn reduction**, not margin expansion. Churn drops from 6.5% (individual) to 3.2% (3-provider bundle) — consistent with academic and industry evidence on bundle retention effects.

**Key modeling caveat:** Churn reduction in bundles is partly **selection bias** (more loyal subscribers choose bundles) and partly a genuine causal effect of content breadth. The model does not separate these; a geo-holdout or diff-in-diff study would be required to isolate the causal component.

**Strategic implication:** Bundle plans justify higher CAC spend due to structurally lower churn. LTV/CAC of 2.6× for the 3-provider bundle beats most à la carte plans despite the lower margin.

---

### 3. OTT Aggregator

**Structure:** Platform pays a **fixed license per subscriber per month** (not a revenue share). Platform retains 100% of subscription revenue after paying the fixed license and minimum guarantee obligations.

**Economics:** The margin profile is inverted relative to rev-share models:
- Above a revenue threshold, the fixed license is cheaper than rev share
- Below the threshold (low prices or low subscriber base), the fixed license becomes relatively expensive
- The minimum guarantee creates a **fixed cost floor** — if subscribers fall below the MG-implied base, the per-subscriber shortfall rises

The NexStream Essential plan shows the strongest MC% (44.9%) precisely because the fixed license is sized for the aggregator's cost structure, not a percentage of a low price.

**Strategic implication:** Aggregator plans are the highest-margin plan type at scale but carry **volume risk**: if the subscriber base erodes below the MG minimum, unit economics deteriorate rapidly. The model explicitly calculates MG shortfall allocation per subscriber.

---

### 4. Telco Bundle

**Structure:** Video subscription sold as part of a telecommunications bundle (broadband + mobile + video). Platform receives a fixed monthly fee per subscriber from the telecom carrier.

**Economics:** The video component is effectively subsidized by the telco's customer retention strategy. This produces:
- Structurally low churn (2.2% monthly — subscribers canceling the entire telco bundle, not just the video component)
- Competitive CAC (R$50 for a channel that benefits from the telco's sales infrastructure)
- High MC% (47%) due to fixed-fee structure

**Strategic implication:** Highest LTV/CAC in the portfolio (5.7×). The constraint is not economics but **distribution access** — telco bundle deals are negotiated at the carrier level and cannot be scaled arbitrarily. The recommendation is "Scale" conditional on distribution capacity.

---

### 5. Add-on Channel

**Structure:** A single premium channel sold as an incremental add-on to an existing subscription. The subscriber already has a base plan.

**Economics:** Very low CAC (R$12.9) because the subscriber acquisition cost is marginal — the customer is already on the platform. MC% of 22% is moderate. Churn at 7.0% is high because the add-on value is concentrated (e.g., a live sports season).

**Strategic implication:** Fast payback (< 4 months), moderate LTV/CAC (3.0×). These plans are **profit-efficient** when the subscriber base is large. The economic case strengthens as the base grows.

---

### 6. Hybrid (SVOD + Ads)

**Structure:** Lower subscription price supplemented by advertising revenue. The platform shares the lower subscription rev with the provider but retains ad inventory.

**Economics:** The ad revenue contribution (R$4.5/subscriber/month in the model) significantly improves contribution margin — hybrid plans show MC% of 43%, comparable to the OTT aggregator. At a list price of R$11.9, this is entirely driven by ad monetization.

**Key risk:** Ad revenue is volatile and CPM-dependent. A 50% CPM decline (not modeled here) would reduce MC from R$6.1 to R$3.8 — compressing LTV/CAC from 2.4× to 1.5×, the minimum viable threshold.

**Strategic implication:** Hybrid plans are attractive for price-sensitive segments and competitive positioning (the cheapest entry point), but require a defensible advertising revenue forecast before scaling.

---

## Pricing Principles Applied

**1. Contribution margin floor**
Every plan must generate positive MC after all variable costs. Plans with MC < 0 are economically destructive regardless of subscriber growth.

**2. LTV/CAC minimum threshold (1.5×)**
Below 1.5× LTV/CAC, the platform is spending more acquiring a subscriber than it recovers over their lifetime, even at zero discount rate. Recommendation: "Review price/license."

**3. Strategic LTV/CAC target (3.0×)**
The benchmark for plans worth scaling. Plans between 1.5× and 3.0× are "Optimize" — explore price adjustments, churn reduction, or CAC efficiency improvements.

**4. Payback as a cash flow constraint**
LTV/CAC measures economic return but not timing. A plan with 3.0× LTV/CAC but 18-month payback has different cash flow implications than one with 6-month payback. Both metrics matter for capital allocation decisions.

**5. Bundle discount justification**
A bundle discount is economically justified only if the resulting churn reduction increases LTV sufficiently to offset the lower revenue per cycle. The model allows testing this breakeven explicitly by adjusting the discount and churn parameters in Planos.
