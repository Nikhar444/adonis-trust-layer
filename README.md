# Revenue Rescue: RCM Data Trust Console

**Live demo:** https://rcm-data-trust.vercel.app (update after deploy)
**Code:** https://github.com/YOUR_GITHUB/rcm-data-trust

A working prototype of one problem a healthcare RCM data platform has to solve as it scales: **bad source data getting into denial alerts and AI agent actions.**

Built by Nikhar Jain as a product exploration. All data is synthetic. No PHI.

## The problem

An AI revenue-cycle platform pulls data from each customer's EHR (Epic Clarity, Cerner, athena), clearinghouse files (837 claims, 835 remits, 277CA acks), eligibility (270/271) and payer portals. It turns that into:

- **Intelligence**: signals such as "UnitedHealthcare CO-197 denials are 2.8x baseline this week"
- **Agents**: automated actions such as appeals, rebills and payer calls

Three things get harder with every new health system: onboarding its data, keeping that data trustworthy, and showing clients value through a data layer they never see as a UI. The failure mode that gets worse with scale is **silent bad data**. If 835 remits land 30 hours late, claims look unpaid. Alerts fire for no real reason, and agents call payers about claims that were already paid. One false alert costs the RCM director's trust. One wrong agent action costs payer goodwill and staff time.

With every new health system that goes live, the number of feeds and the ways they can break both grow.

## Play it: Revenue Rescue

A 12-week simulation of running an RCM data platform. Each week brings denied claims from live health systems and, sometimes, a broken feed. You have:

- **Engineering points** to fix incidents, ship platform investments (trust gate, schema contracts, idempotent loads, Epic templates, payer master, outcome loop) and onboard new clients
- **Agent capacity** to route claims to rebill, portal, voice AI, appeal or human review
- **Stakeholder decisions** in weeks 3, 6 and 9 (a sales go-live promise, headcount vs. agent capacity, a one-off CFO report)

The trap: claims from a broken feed. Working them means an agent acts on bad data, and client trust drops. Scoring rewards recovered dollars, trust and clients live, and penalizes bad actions and missed filing deadlines. You earn levels, achievements and a local leaderboard.

## Explore the modules

## What the prototype shows

Nine connected modules. One scenario switch (a feed incident) ripples through all of them.

| Module | Problem it addresses |
|---|---|
| **Overview** | Recoverable dollars split into cleared to act, held by the trust gate, and recovered; where onboarding slows down |
| **Onboarding** | Scaling to more hospitals: stage tracker per health system (Epic, Cerner, athena, eCW), blockers, and a model of how reusable EHR mapping templates save engineer-days |
| **Feeds & contracts** | Freshness, completeness and schema contracts on EHR extracts, 837, 835, 277CA, 270/271 and payer portals; four injectable incidents with blast radius and automatic responses |
| **Claim model** | Source-to-canonical field mapping for Epic Clarity, Oracle Health, X12 835 and athenaOne, with PHI tags and coverage |
| **Intelligence** | Recommendations, not reports: denial spikes by payer and CARC, with cause, dollar value, action and evidence trail; held when the source feed fails |
| **Recovery queue** | Denied and stuck claims routed to the cheapest channel (rebill, portal, appeal, voice AI call, human), with expected yield, cost to collect and a trust gate |
| **Voice AI call** | A simulated payer call showing how the agent uses platform data, with the outcome written back |
| **Client usage** | Product analytics for a data layer with no UI: API calls, alert action rate, stale-data tickets, most-queried tables |
| **Governance** | HIPAA-style role and purpose access by field class, plus an audit log of every person and agent read |
| **Roadmap** | Now/next/later plan, decision log of engineering tradeoffs, and a metrics tree |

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

One static HTML file, vanilla JS, no build step, no dependencies. The visual language (Inter, deep teal, teal gradient) is inspired by the company it was built for; it is a concept, not an official product. It deploys to Vercel as-is.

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
