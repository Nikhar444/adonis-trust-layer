# RCM Data Trust Layer

**Live demo:** https://nikhar444.github.io/adonis-trust-layer/
**Built by:** [Nikhar Jain](https://nikharjain.com)

An independent concept prototype exploring one problem an AI-native revenue cycle platform has to solve as it scales: **keeping bad source data out of its recommendations and its autonomous actions.**

> This is an outside-in exploration built from public information, as preparation for a product conversation. It is **not affiliated with, endorsed by, or built from any Adonis system**. All data is synthetic — no PHI, no customer data. It borrows the Adonis visual language deliberately, so the ideas are easier to evaluate in context.

---

## The problem it explores

An AI-native RCM platform pulls data from each customer's EHR (Epic Clarity, Oracle Cerner, athenahealth, eClinicalWorks), clearinghouse files (837 claims, 835 remits, 277CA acknowledgements), eligibility (270/271), prior auth and payer portals. It turns that into two products:

- **Intelligence** — recommendations such as "UnitedHealthcare CO-197 denials are 2.8x baseline and the cause is an auth policy change"
- **Agents** — autonomous actions: rebills, appeals, portal checks and voice AI payer calls

Three things get harder with every new health system: onboarding its data, keeping that data trustworthy, and understanding how clients use a layer that has no UI of its own.

The failure mode that scales worst is **silent bad data**. If 835 remits land 31 hours late, paid claims look unpaid. Alerts fire for nothing. An agent calls a payer about a claim that was already settled. One false alert costs an RCM director's trust; one wrong agent action costs payer goodwill. Both compound with every new client and every new feed.

**The thesis:** the layer that decides *whether a signal is safe to show and an agent is safe to act on* is the thing that has to exist before autonomy is a good idea.

---

## What the prototype demonstrates

Sixteen connected modules in four groups. One scenario switch — a feed incident — ripples through every one of them.

### Orchestration

| Module | What it addresses |
|---|---|
| **Control tower** | Recoverable dollars split into cleared, held and recovered; what the trust gate stopped and why |
| **Onboarding** | Stage tracker per health system, plus a model of when a reusable EHR mapping template actually pays for itself |
| **Connector catalogue** | Each EHR and clearinghouse as its own integration problem: auth, cadence ceilings, backfill depth, failure modes, capability gaps |
| **Data contracts** | Freshness SLA, completeness floor, schema version and PHI tags per feed, with the machine-readable spec and 90 days of breach history |
| **Canonical claim model** | Field-level mapping from four source systems into eleven entities, and what each unmapped field blocks downstream |
| **Lineage** | Source → landing → contract check → canonical → signal → agent decision → payer action, with blast radius |

### Intelligence

| Module | What it addresses |
|---|---|
| **Signals** | Recommendations with cause, dollar value, action and evidence — withheld when the feed underneath is breaching |
| **Denial clusters** | Thousands of denials grouped into a handful of fixable root causes; the cluster, not the claim, is the unit a human sees |
| **Payer drift** | Detecting payer policy changes from the data before a bulletin arrives, with an explicit confidence call |

### Agents

| Module | What it addresses |
|---|---|
| **Recovery queue** | Routing each claim to the cheapest channel that can resolve it, gated on data trust |
| **Voice AI call** | The pre-call data check that refuses to dial on stale data, and structured write-back instead of an unread transcript |
| **Action ledger** | Every agent action with the data version it relied on, its confidence, and its reversal path — plus an autonomy ladder |

### Running the platform

| Module | What it addresses |
|---|---|
| **Client adoption** | Inferring engagement for a layer with no UI: endpoint consumption, alert acknowledgement, recommendation uptake |
| **Governance** | PHI tagged at ingestion, role-and-purpose access, minimum necessary enforced in code, full audit of agent reads |
| **Cost to collect** | Per-channel unit economics and a payback table that sequences the roadmap |
| **Roadmap** | Now / next / deliberately deferred, a decision log of tradeoffs, and a metrics tree under one north star |
| **Simulation** | Twelve weeks of running the platform under time pressure, where working a claim on a breaching feed looks productive and costs trust |

---

## The product calls I would defend

- **Hold signals from breaching feeds by default, rather than showing a warning banner.** A banner moves the judgement onto the client. If we are not confident enough to act on a number, we should not ask them to be.
- **Measure days to first trusted insight, not pipeline uptime.** Uptime can be 99.9% while a client waits eleven weeks for anything useful.
- **Voice AI keeps a hard pre-call gate even though it blocks calls that would probably have been fine.** A call cannot be unmade; the asymmetry is not close.
- **Defer cross-client benchmarking** until de-identification has an expert determination, despite it being the most requested feature.
- **Build the EHR mapping template before the client that needs it**, and take the schedule hit with sales.

Each one is written up with its tension and its cost in the Roadmap module.

---

## Notes on construction

- Single file, no build step, no dependencies. Open `index.html` in a browser.
- Deterministic seeded data, so figures are stable between loads.
- Chart palette validated for colour-vision deficiency, lightness band, chroma floor and contrast rather than chosen by eye; brand hues were adjusted where the raw tokens failed those checks.
- Keyboard navigable, respects `prefers-reduced-motion`, and readable down to 375px.

## What I am least sure about

Built from the outside, so the most useful part is probably where it is wrong. The five questions I would most want to test are listed at the bottom of the Roadmap module — the biggest being whether onboarding time is genuinely engineering effort or mostly waiting on the client, because that changes which lever matters.
