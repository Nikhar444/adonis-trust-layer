# RCM Data Trust Layer

**Live demo:** https://rcm-data-trust.vercel.app (update after deploy)

A working prototype of one problem a healthcare RCM data platform has to solve as it scales: **bad source data getting into denial alerts and AI agent actions.**

Built by Nikhar Jain as a product exploration. All data is synthetic. No PHI.

## The problem

An AI revenue-cycle platform pulls data from each customer's EHR (Epic Clarity, Cerner, athena), clearinghouse files (837 claims, 835 remits, 277CA acks), eligibility (270/271) and payer portals. It turns that into:

- **Intelligence**: signals such as "UnitedHealthcare CO-197 denials are 2.8x baseline this week"
- **Agents**: automated actions such as appeals, rebills and payer calls

The failure mode that gets worse with scale is **silent bad data**. If 835 remits land 30 hours late, claims look unpaid. Alerts fire for no real reason, and agents call payers about claims that were already paid. One false alert costs the RCM director's trust. One wrong agent action costs payer goodwill and staff time.

With every new health system that goes live, the number of feeds and the ways they can break both grow.

## What the prototype shows

1. **Feed health with data contracts.** Each source has a freshness SLA, a completeness floor and a schema version. You can inject four realistic incidents: late ERAs, Epic schema drift, a duplicate 837 batch, and an RPA portal break. For each one the page shows the blast radius and the right platform response.
2. **Denial signal detector.** It computes a z-score for each payer and CARC code against an 11-week baseline, then ranks anomalies by dollars at risk. Each one comes with a likely root cause, a suggested agent action and its data lineage.
3. **Trust-aware suppression.** One toggle stops signals from firing on feeds that fail their contract. This is the core idea: **Intelligence and Agents should only act on data that has passed its checks.**
4. **Canonical claim model.** The ingest → contract → normalize → resolve → serve → feedback flow, plus the core SQL metric.

## Product thinking

**Who it serves**
- Internal: Intelligence and Agents teams, implementations, data engineering on-call
- External: RCM directors and denial analysts, who need numbers they can trust

**North-star metric:** time from contract signature to a customer's first trusted insight.

**Supporting metrics**
| Metric | Why |
|---|---|
| % of feeds meeting SLA | Platform reliability |
| Incidents caught before the customer notices | Trust |
| % of claims fully mapped to the canonical model | Coverage |
| Agent actions taken on failing data | Should be zero |
| Onboarding days per new health system | Scale and unit economics |

**Roadmap sketch**
- **Now:** contracts on the top 3 feeds (835, 837, EHR extract), suppression flag consumed by Agents queues
- **Next:** reusable mapping library per EHR; freshness banner in the customer UI; idempotent loads keyed on claim control number
- **Later:** agent outcomes (appeal won, rebill paid) written back as labels; contract self-service for implementation teams

**Tradeoffs considered**
- *Suppress vs. warn:* suppressing protects trust but can hide a real spike. The prototype suppresses only the affected payer–source pairs and shows them as "(suppressed)" so nothing disappears silently.
- *z-score vs. seasonal model:* a z-score is simple and explainable to customers. A seasonal model (day of week, month-end) is the next step once there's enough history.
- *Build vs. buy:* buy generic observability; build the RCM-specific contracts and the canonical model, since those are the moat.

## Tech

One static HTML file, vanilla JS, no build step, no dependencies. It deploys to Vercel as-is.

```bash
# run locally
npx serve .
```

## Deploy

```bash
git init && git add . && git commit -m "RCM data trust layer prototype"
gh repo create rcm-data-trust --public --source=. --push
npx vercel --prod
```
