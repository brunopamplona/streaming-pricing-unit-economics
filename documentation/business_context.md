# Business Context

## The Problem

Streaming platforms operating as aggregators or distributors of third-party content face a structurally different pricing challenge than pure-play SVOD providers.

Their unit economics are governed not just by churn and ARPU, but by a multilayer cost structure:

- **Revenue sharing** with content providers (take rate or fixed license per subscriber)
- **Minimum guarantee obligations** (MG) that create fixed-cost pressure independent of subscriber volume
- **Heterogeneous billing cycles** (monthly vs. annual) that affect cash flow, churn behavior and payback
- **Multiple plan types** (à la carte, bundles, OTT aggregator, telco bundles, add-ons, hybrid) with fundamentally different margin profiles

The central question for a Senior Manager in this context is not "what's the right price?" in isolation — it's: **given this cost structure, which plan types are economically viable, which should be scaled, and which should be repriced or discontinued?**

---

## Market Context (Illustrative)

This model is built around a fictional streaming aggregator platform serving the Brazilian market. The platform:

- Distributes content from multiple third-party providers under revenue-sharing or fixed-license agreements
- Operates across six plan types with different provider economics
- Faces monthly churn rates ranging from 2.2% (telco-bundled) to 9.0% (à la carte sports)
- Competes in a market where subscribers increasingly compare value against pure-play SVOD alternatives (e.g., global SVOD services)

The analytical challenge is real and common to any multi-provider aggregator: **the same subscriber-facing price hides very different underlying economics depending on the content mix, licensing structure, and billing cycle.**

---

## Why Pricing Strategy Matters Here

For a pure SVOD with owned content, the marginal cost per subscriber is near zero and the pricing problem is primarily one of willingness-to-pay segmentation.

For an aggregator with licensed content, the economics change materially:

| Factor | Pure SVOD | Aggregator / Distributor |
|--------|-----------|------------------------|
| Marginal content cost | ≈ R$0 | Fixed license or % of revenue |
| Minimum guarantee exposure | None | Yes — shortfall allocated per subscriber |
| Take rate | N/A (owns content) | Retained share after provider rev share |
| Pricing floor | Defined by churn elasticity | Defined by break-even MC > 0 |
| CAC recovery | Driven by LTV | Driven by LTV **net of licensing costs** |

This means a plan that looks profitable at the ARPU level can be economically destructive once licensing, MG shortfalls and payment fees are deducted.

---

## Decision Framework

This model operationalizes a four-step pricing decision framework:

1. **Viability filter:** Does the plan generate positive contribution margin? (MC > 0)
2. **Recovery filter:** Does LTV/CAC exceed the minimum viable threshold (1.5×)?
3. **Target filter:** Does LTV/CAC meet the strategic target (3.0×)?
4. **Scale decision:** Given payback and churn, which plans deserve more subscriber acquisition investment?

The **Resumo** tab translates this framework into a ranked recommendation (Scale / Optimize / Review Price-License) for each plan.

---

## Scope and Limitations

This model addresses **plan-level unit economics** for existing or hypothetical subscriber cohorts. It does not model:

- Demand-side effects of pricing on new subscriber acquisition volume
- Cannibalization between plans (upgrade/downgrade flows)
- Seasonality (e.g., sports event spikes)
- Real subscriber-level data (all inputs are hypothetical)

For price optimization that accounts for demand elasticity on volume, the natural extension is an A/B price test or geo-holdout experiment — described in the `streaming-incrementality-playbook` repository.
