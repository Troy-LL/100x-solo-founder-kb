# 03 · Feature Tracks for Builders

> **Theme:** Tools for the "100x Solo Founder". These are operational AI platforms (an AI CFO, an AI support lead, an AI supply chain manager, and so on) that let one person, or a tiny "fat startup" team, run a multi-million-dollar company. The theme comes from a16z Speedrun's May 2026 idea list (see `sources/seed1.txt` and `sources/seed2.txt`).
>
> **Who this is for:** Troy and 8–10 friends building features around this theme together, for fun.
>
> **Lane:** Product. This doc covers problem framing and the modular builder tracks. Other numbered files in this repo cover the rest of the knowledge base.

**The one-line product test used throughout:** a solo founder keeps an operational tool if it *does the work and only interrupts them for decisions*. They drop it if it gives them one more place to check.

---

## Contents

1. [Part 1 · Operational AI vs. gimmick wrappers](#part-1--operational-ai-vs-gimmick-wrappers)
2. [Part 2 · Shared platform contract](#part-2--shared-platform-contract-how-8-to-10-friends-build-without-colliding)
3. [Part 3 · The 10 modular feature tracks](#part-3--the-10-modular-feature-tracks)
4. [Part 4 · Comparison matrix & team assignment](#part-4--quick-comparison-matrix--team-assignment-guide)

---

## Part 1 · Operational AI vs. Gimmick Wrappers

### 1.1 The user and the moment

Picture one founder with real revenue, a handful of contractors or agencies, and no ops team. Their week is full of small decisions spread across many tools: a refund request in the helpdesk, an invoice 40 days overdue in the accounting app, a supplier email saying a shipment slipped, a contract auto-renewing next month, and a Stripe payout that looks smaller than usual.

None of these is hard on its own. The cost is **noticing them in time and remembering to act**. A gimmick wrapper adds a chat box on top of one of those tools. An operational tool notices the item, prepares the fix, and asks the founder for one decision.

### 1.2 Useful vs. gimmick

| | Gimmick wrapper | Operational tool |
|---|---|---|
| **Starting point** | The founder opens it and types a question | It runs on a schedule or on events and comes to the founder |
| **Output** | An answer or a summary | A staged action with evidence, ready to approve |
| **When things are fine** | Still shows charts and "insights" | Says nothing, or one line: "All clear" |
| **When it's wrong** | The founder has to notice | The item shows its source, and the action can be undone or was never executed |
| **Week 3** | Forgotten, because it needs prompting | Still running, because it keeps catching things |
| **Trust** | "Sounds confident" | Every claim links to the record it came from |

A quick test for any feature idea: **if the founder stopped opening the app, would the tool still do useful work?** If not, it's a wrapper.

### 1.3 Trust boundaries: the autonomy ladder (draft vs. execute)

Every action a track proposes carries a **tier**. The tier decides whether it runs by itself or waits for the founder. Tiers belong to *actions*, not to tracks. The same track can emit Tier 0 alerts and Tier 3 decisions.

| Tier | Name | What the system does | Examples |
|---|---|---|---|
| **0** | Observe & alert | Read-only. Monitors, flags anomalies, summarizes. Changes nothing outside itself. | "Runway dropped from 9 to 6 months." "Signups fell 38% vs. the 4-week average." |
| **1** | Prepare & draft | Stages an action with evidence attached. The founder clicks **Approve / Edit / Reject**. | Draft refund email, draft purchase order, suggested ledger category, redline notes on an NDA. |
| **2** | Bounded auto-execute | Acts alone, but only inside explicit guardrails: reversible, capped, or pre-approved by template. Logs everything and reports it in the digest. | Refunds under $25 to customers in good standing. Auto-tagging tickets. Sending a pre-approved overdue-invoice reminder. |
| **3** | Hard human gate | Never runs without an explicit human approval, whatever the confidence. | Moving money above the threshold, signing or committing to legal terms, public posts, cancelling a vendor, deleting data, filing taxes. |

**Rules that keep the ladder honest:**

- **Start every new action type at Tier 1.** Promote it to Tier 2 only after the founder has approved it unchanged many times in a row, and let the founder do the promoting with a toggle. Never promote automatically.
- **Tier 2 needs three things written down:** a cap (amount, count per day), a reversibility story, and a kill switch.
- **Tier 3 is a floor, not a suggestion.** No confidence score, and no "the founder said yes last time", moves a Tier 3 action down.
- **Money out, legal commitments, anything public, and anything destructive are Tier 3 by default.**
- **The LLM never picks its own tier.** The tier comes from a policy table the Core owns, keyed by `action_type`. The model proposes *what*; the policy decides *whether it may run*.

### 1.4 Exception-first UX

A solo founder does not want to read 40 green checkmarks. A good operational tool stays quiet when things are normal and surfaces only the exceptions. Each exception card answers four questions:

1. **What broke, or what needs a decision?** One sentence, in plain language, with the number that triggered it.
2. **What's the evidence?** Links to the source records: the ticket, the invoice, the bank line, the contract clause.
3. **What do you propose?** The staged action, shown in full (the email text, the PO lines, the category), not a vague "handle this".
4. **What can I do?** **Approve · Edit · Reject · Snooze**, ideally with one tap each.

Design consequences:

- **Rank by consequence, not by recency.** A $12k overdue invoice outranks a typo in a ticket tag.
- **Group repeats.** "7 tickets about the same checkout bug" is one card, not seven.
- **Snooze is a real option.** Without it, founders reject things they only meant to defer, and the system learns the wrong lesson.
- **Show the "all clear" once a day, briefly.** Silence is good, but total silence makes people wonder whether the tool is still running.

### 1.5 Daily digest vs. dashboard

Dashboards rot for a solo founder because they are **pull**: they only help if someone remembers to open them. A founder with nine admin panels (payments, bank, helpdesk, CRM, store, analytics, email, accounting, contracts) will not check all nine every day. The panels that get skipped are where problems pile up.

What works better is **push plus one queue**:

- **A morning brief** (email, Slack DM, or a mobile-friendly page) lists only the exceptions and decisions for today, ranked, with approve buttons where the channel allows it.
- **A weekly note** covers trends: runway, revenue, support themes, pipeline. This is where summaries belong, not in the daily brief.
- **One Approval Queue** holds every staged action from every track. The founder clears it in one sitting instead of visiting nine tools.

Dashboards still have a place as the **drill-down** behind a digest line ("show me the transactions"). They should not be the front door.

### 1.6 Failure UX & auditability

Assume the AI will be wrong sometimes, and design for the moment the founder finds out.

- **Source citation on every claim.** If a card says "customer was charged twice", it links to both charges.
- **Confidence and risk tag.** Confidence says how sure the system is about its reading. Risk says how bad it is if the action is wrong. Keep them separate: a high-confidence refund can still be high-risk.
- **Undo or rollback where possible.** Tier 2 actions should be reversible, or cheap enough that a mistake doesn't matter. If an action can't be undone, it isn't Tier 2.
- **Immutable audit log.** Record who or what proposed the action, the evidence at the time, the policy tier applied, the founder's decision (and any edits), what was executed, the result, and timestamps. Append-only.
- **Edit is feedback.** When the founder edits a draft before approving, store the diff. It's the cheapest signal for improving prompts and templates.
- **Visible failure.** If a connector breaks (expired token, API error), that is itself an exception card. A silent connector makes "all clear" a lie.

### 1.7 When AI is not the answer

Keep deterministic work deterministic. Use an LLM only where the input is unstructured or the output is language.

| Keep deterministic | Use an LLM |
|---|---|
| Threshold alerts (cash below X, stock below reorder point) | Classifying a messy support email |
| SQL checks and reconciliation matching on exact IDs/amounts | Extracting fields from a PDF receipt or a contract |
| Date math: due dates, renewal notice windows, runway = cash ÷ burn | Summarizing a thread or a week of metrics |
| Webhook triggers and schedules | Drafting a reply, reminder, or PO note in the founder's voice |
| Computing totals, aging buckets, landed cost | Guessing a root cause from several signals, then showing the evidence |
| Enforcing tiers, caps, and approval rules | Explaining *why* something looks off |

Two reasons this matters. Deterministic checks are **testable and repeatable**, so the founder can trust the numbers. And they are **cheap**, so the tool can run often. An LLM that "calculates" runway is a bug waiting to happen: let code compute, and let the model explain.

---

## Part 2 · Shared Platform Contract: How 8 to 10 Friends Build Without Colliding

### 2.1 The shape

```
  [Track 2 CFO] [Track 3 Support] [Track 4 Supply] ... [Track 10 Inbox]
        │              │                │                     │
        └──── emit ActionItem / DigestEntry (JSON contract) ───┘
                               │
                 ┌─────────────▼──────────────┐
                 │  Track 1 · Shared Core      │
                 │  Approval Queue · Digest    │
                 │  Policy (tiers) · Audit log │
                 │  Auth/secrets · Cron/hooks  │
                 └─────────────┬──────────────┘
                               │  approved / auto-executed
                 ┌─────────────▼──────────────┐
                 │  Back to the owning track's │
                 │  executor (it performs it)  │
                 └────────────────────────────┘
```

The Core **never executes domain actions itself**. It decides *whether* an action may run and records *what happened*. The track that owns the domain performs the action through its own connector. That keeps credentials and domain logic with the person who understands them.

### 2.2 The `ActionItem` contract

Every track emits the same object. `DigestEntry` is the same shape with `kind: "digest"` and no executable action.

```json
{
  "id": "support_01J...",
  "schema_version": "0.1",
  "kind": "action",
  "track_id": "support",
  "action_type": "support.refund.propose",
  "severity": "medium",
  "priority": 62,
  "category": "refund",
  "title": "Refund request: duplicate charge, $49",
  "summary": "Customer says they were charged twice on Dec 12. Stripe shows two charges of $49 four minutes apart.",
  "evidence_links": [
    { "label": "Ticket #4821", "url": "https://...", "snapshot": "..." },
    { "label": "Stripe charges", "url": "https://dashboard.stripe.com/test/...", "snapshot": "..." }
  ],
  "proposed_action_payload": {
    "type": "stripe.refund",
    "charge_id": "ch_...",
    "amount": 4900,
    "currency": "usd",
    "reply_draft": "Hi Sam, you're right, you were charged twice..."
  },
  "requested_tier": 1,
  "tier": 1,
  "risk": "medium",
  "confidence": 0.86,
  "reversibility": "partial",
  "amount": { "value": 4900, "currency": "usd" },
  "dedupe_key": "support:refund:ch_...",
  "status": "pending",
  "created_at": "2026-12-28T01:00:00Z",
  "expires_at": "2026-12-31T01:00:00Z"
}
```

**Field notes**

| Field | Rule |
|---|---|
| `track_id` | One of `core`, `cfo`, `support`, `supply`, `outbound`, `books`, `legal`, `ops`, `analytics`, `inbox`. |
| `action_type` | Namespaced `<track>.<object>.<verb>`. The Core's policy table maps it to a tier. |
| `kind` | `action` (something to approve or execute), `digest` (information for the brief), `alert` (Tier 0 exception). |
| `severity` | `low` · `medium` · `high` · `critical`. Set by the track. |
| `priority` | 0–100, used for ranking across tracks. The Core may re-rank. |
| `evidence_links` | At least one for any Tier 1+ item. `snapshot` keeps a copy of what the source said at proposal time. |
| `requested_tier` | What the track thinks. **`tier` is set by the Core policy** and can only be equal or stricter. |
| `reversibility` | `full` · `partial` · `none`. `none` can't be Tier 2. |
| `dedupe_key` | Stops the same issue from appearing every run. Re-emitting updates the existing item. |
| `status` | `pending` → `approved` / `edited_approved` / `rejected` / `snoozed` / `expired` → `executing` → `done` / `failed` → `undone`. |
| `expires_at` | Stale proposals expire instead of being approved late (a PO draft based on last week's stock, for example). |

**Events the Core sends back to tracks**

```json
{ "event": "action.decided", "id": "support_01J...", "decision": "edited_approved",
  "final_payload": { "...": "after founder edits" }, "decided_by": "founder", "decided_at": "..." }

{ "event": "action.execute", "id": "support_01J...", "payload": { "...": "..." }, "idempotency_key": "..." }
```

The track replies with `action.result` (`done` or `failed`, plus a link to what changed). The Core writes all of it to the audit log.

### 2.3 Ownership boundaries

| Owner | Owns | Does not own |
|---|---|---|
| **Each vertical track (2–10)** | Its connector/ingester, its domain logic (rules + prompts), its executor, its track-specific preview/drawer in the queue, its mock data | Tier policy, the queue UI shell, digest layout, audit storage, secrets storage |
| **Core (Track 1)** | Auth and secrets vault, the unified Approval Queue, the Daily Digest compiler, the tier policy table, the audit log, the cron/webhook runner, the event bus, the schema | Any domain decision (what counts as a refund, a reorder, a risky clause) |

**Collision rules**

- Each track lives in its own folder or package (`tracks/<track_id>/`) and only talks to the Core through the contract.
- Shared code goes in `shared/` and changes only with the Core owner's agreement.
- When two tracks want the same data (for example CFO and Bookkeeping both read the bank feed), **one track owns the connector** and publishes normalized records the other reads. See the per-track "plugs into" notes for who owns what.
- Cross-track signals go through the Core as items, never by one track calling another's internals.

**Suggested connector owners** (to avoid two people building the same integration):

| Data source | Owner | Readers |
|---|---|---|
| Bank / ledger transactions | Bookkeeping (6) | CFO (2), Analytics (9) |
| Stripe payments, refunds, disputes | CFO (2) | Support (3), Analytics (9) |
| Helpdesk tickets | Support (3) | Ops (8) |
| Email / Slack messages | Inbox (10) | Outbound (5) reads replies to its own sequences |
| Product analytics events | Analytics (9) | Ops (8) |
| Orders, inventory, suppliers | Supply (4) | CFO (2) for payables |
| Contracts | Legal (7) | CFO (2) for renewal costs |

### 2.4 Build order: what to stub on Day 1

Nobody should wait for the Core to be finished. On Day 1, agree on three small things and put them in the repo:

1. **`contract/action-item.schema.json`**: the schema above, frozen at `0.1`. Changes after Day 1 are additive only.
2. **`fixtures/`**: 2–3 example `ActionItem` JSON files per track, including one Tier 0 alert, one Tier 1 draft, and one Tier 3 gate.
3. **A mock queue**: a script or tiny page that reads a folder of JSON files (`outbox/<track_id>/*.json`), lists them sorted by priority, and writes decisions to `decisions/*.json`. Fifty lines is enough.

With that, all nine vertical tracks can build on weekend 1 against files. When the real Core is ready, tracks switch from "write a JSON file" to "POST to the Core" with no change to their logic. Wrap both behind one `emit(item)` function from the start.

**Definition of "plugged in"** for a track: it emits valid items that pass schema validation, renders its own preview in the queue, handles `action.execute` idempotently, and reports `action.result`.

---

## Part 3 · The 10 Modular Feature Tracks

Each track uses the same headings so they can be compared and assigned quickly.

### Track 1 · Shared Core: Founder Command & Approval Queue

**Solo-founder JTBD.** "Every morning, show me the few things across my business that need my decision, let me clear them in five minutes, and keep a record of what was done in my name."

**Why most AI versions fail.** They become a dashboard of dashboards, or a chat assistant the founder has to prompt. Others let each agent act on its own, so the founder loses track of what happened and stops trusting all of it. The Core wins by being boring and reliable: one queue, one brief, one log.

**MVP scope**
- **Weekend v0:**
  - Schema validation for incoming items (deterministic).
  - A queue page listing pending items by priority, with Approve / Edit / Reject / Snooze.
  - A policy table mapping `action_type` → tier, which overrides `requested_tier` upward when needed (deterministic).
  - An append-only audit log (SQLite or Postgres table, insert-only).
  - A plain-text morning digest built from pending items and yesterday's Tier 2 actions (deterministic assembly; optional LLM one-line intro).
- **Week-2 stretch:**
  - Execute callbacks to tracks with idempotency keys, plus result handling.
  - Autonomy toggles per `action_type` (promote Tier 1 → Tier 2, with caps).
  - Expiry handling, dedupe on `dedupe_key`, and grouping of repeated items.
  - Digest delivery by email or Slack DM.
  - A connector-health card when a track stops reporting.
- **Deterministic vs. LLM:** almost everything in the Core is deterministic. Use an LLM only to write the digest's short narrative summary, and never to decide tiers or approvals.

**Data & APIs touched.** Only the tracks' emitted items. For delivery: SMTP or Resend for email, a Slack incoming webhook or bot token for DMs. Storage: SQLite for the weekend, Postgres later. No real company credentials needed.

**Human-approval boundary.** The Core enforces the ladder. It auto-runs nothing except delivering digests and executing items the policy marks Tier 2 (or that the founder approved). Tier 3 always waits for an explicit click, and the Core should require a confirmation step for it.

**How it plugs into the shared platform.** It is the platform. It **consumes** `ActionItem` / `DigestEntry` from all tracks and `action.result` from executors. It **emits** `action.decided` and `action.execute` to the owning track, and it can emit its own items with `track_id: "core"` (for example "Support connector hasn't reported in 26 hours").

**Fun-to-build / demo moment.** Nine tracks drop items into the queue at once. The founder opens one morning brief on a phone, approves a refund, edits a PO, rejects a cold email, and the audit log shows every step. Then flip one toggle and watch small refunds start clearing themselves, logged as Tier 2.

---

### Track 2 · AI CFO & Cashflow Copilot

**Solo-founder JTBD.** "Tell me before I run out of cash, and tell me which unpaid invoices or upcoming bills are the reason, while there's still time to do something."

**Why most AI versions fail.** They produce pretty charts of the past, or let a model "estimate" runway in prose. Founders need a forward-looking cash view with the specific levers named: who owes them, what's due, and what happens if a big customer pays late.

**MVP scope**
- **Weekend v0:**
  - Ingest bank and Stripe transactions (CSV export or Stripe test mode).
  - Compute cash balance, monthly burn (trailing 3-month average), runway, and AR/AP aging buckets (deterministic).
  - Flag exceptions: runway below a threshold, an invoice overdue past N days, a bill due within 7 days that the balance can't cover (deterministic).
  - Draft a payment reminder for each overdue invoice, using a template plus LLM tone adjustment (Tier 1).
- **Week-2 stretch:**
  - 13-week cash forecast from known receivables, payables, payroll, and subscriptions (deterministic).
  - Scenario checks: "What if Customer X pays 30 days late?" or "What if we hire a contractor at $4k/month?"
  - Weekly CFO note in plain English (LLM writes the narrative from computed numbers).
  - Pull upcoming renewal costs from Legal (7) and supplier payments from Supply (4).
- **Deterministic vs. LLM:** all math, aging, thresholds, and forecasts are code. The LLM explains changes, writes reminders, and summarizes scenarios.

**Data & APIs touched.** Stripe test mode (charges, payouts, invoices). Bank data via CSV exports, or Plaid Sandbox if the group wants a live-style feed. Accounting exports from QuickBooks Online sandbox or Xero demo company. A hand-built CSV of a fictional company works fine for the weekend.

**Human-approval boundary.**
- Auto-runs: calculations, forecasts, alerts (Tier 0).
- Tier 1: reminder drafts, suggested payment timing.
- Tier 2: only sending a reminder from a pre-approved template to a customer who is overdue, capped per customer per week.
- Tier 3: any payment, transfer, payout, or change to billing.

**How it plugs into the shared platform.**
- **Emits:** `cfo.runway.alert` (Tier 0), `cfo.invoice.remind` (Tier 1/2 draft), `cfo.cashcrunch.alert` (Tier 0, high), `cfo.weekly_note` (`DigestEntry`), `cfo.scenario.result` (`DigestEntry`).
- **Consumes:** normalized transactions from Bookkeeping (6), renewal costs from Legal (7), supplier payables from Supply (4). Owns the Stripe connector.

**Fun-to-build / demo moment.** Move one big customer's payment 30 days later in the scenario panel and watch the projected cash-out date move earlier on the chart. The queue then shows the reminder drafts that would close the gap.

---

### Track 3 · AI Support Lead

**Solo-founder JTBD.** "When support tickets pile up while I'm building, sort them, draft answers grounded in our docs and policies, and only bring me the refunds, angry customers, and bugs I need to see."

**Why most AI versions fail.** They auto-reply with confident, invented answers (wrong refund policy, made-up features), or they draft replies without looking at the customer's order history. One wrong auto-reply to an angry customer costs more than the time saved.

**MVP scope**
- **Weekend v0:**
  - Ingest tickets (CSV, a free helpdesk, or GitHub Issues as a stand-in).
  - Classify each as bug / billing / how-to / feature request / spam (LLM classification with a fixed label set).
  - Draft replies grounded in a small help-center and policy file, citing the doc section used (LLM with retrieval over local files).
  - Propose refunds or credits only when policy rules match, checked in code (order exists, within window, amount) (deterministic gate + LLM draft).
  - Group tickets that describe the same issue (LLM clustering or embeddings).
- **Week-2 stretch:**
  - Repeat-issue escalation: when N tickets share a root cause in a window, open one card with a draft bug report.
  - Customer-history context from Stripe (previous refunds, plan, lifetime value).
  - Macros learned from the founder's edits to drafts.
- **Deterministic vs. LLM:** refund eligibility, amounts, and time windows are rules. Classification, clustering, and drafting are LLM.

**Data & APIs touched.** Helpdesk: a free tier or trial of Zendesk, Freshdesk, Help Scout, or open-source Chatwoot; GitHub Issues also works. Stripe test mode for orders and refunds. A markdown folder as the help center. Public support-ticket datasets or hand-written tickets for volume.

**Human-approval boundary.**
- Auto-runs: tagging and routing (Tier 2, reversible), internal grouping.
- Tier 1: every customer-facing reply by default, and all refund or credit proposals.
- Tier 2: sending replies to simple how-to questions from an approved macro, and refunds under a small cap to customers in good standing, only after promotion.
- Tier 3: refunds above the cap, account closures, public responses.

**How it plugs into the shared platform.**
- **Emits:** `support.reply.draft` (Tier 1), `support.refund.propose` (Tier 1/3 by amount), `support.ticket.tag` (Tier 2, logged), `support.repeat_issue.alert` (Tier 0), `support.daily_summary` (`DigestEntry`).
- **Consumes:** Stripe data from CFO (2). Sends repeat-issue bug reports to Ops (8) as items.
- **Boundary with Inbox (10):** Support owns messages that arrive through the helpdesk or support address. Inbox owns the founder's personal email, Slack, and DMs.

**Fun-to-build / demo moment.** Drop in 30 tickets. They sort themselves, 7 collapse into one "checkout bug on Safari" card with a draft bug report, and a duplicate-charge ticket shows a refund proposal with both Stripe charges linked as evidence.

---

### Track 4 · AI Supply Chain & Vendor Ops

**Solo-founder JTBD.** "Don't let me stock out of a best-seller or get surprised by a late shipment. Tell me what to reorder, from whom, and when, and draft the PO."

**Why most AI versions fail.** They forecast demand with a model nobody can check, or they chat about inventory without knowing lead times and open orders. Reordering is mostly arithmetic; the hard part is noticing supplier slips and acting early.

**MVP scope**
- **Weekend v0:**
  - Load products, stock levels, sales velocity, suppliers, and lead times (CSV).
  - Reorder point = average daily sales × lead time + safety stock (deterministic).
  - Flag SKUs below reorder point, and SKUs that will stock out before the next delivery (deterministic).
  - Draft a PO per supplier with quantities and expected cost (deterministic lines + LLM note to supplier).
- **Week-2 stretch:**
  - Supplier ETA tracking from supplier emails (LLM extraction of dates and delays) compared against promised dates (deterministic).
  - Landed-cost calculation: unit cost + freight + duties + fees (deterministic), with alerts when it moves past a threshold.
  - Delay exceptions that name the affected SKUs and orders.
- **Deterministic vs. LLM:** reorder math, stock-out dates, and landed cost are code. The LLM reads supplier emails and writes supplier messages.

**Data & APIs touched.** Shopify development store (free via a Shopify Partner account) for products, inventory, and orders. CSV exports for suppliers and lead times. Hand-written supplier email samples. For a non-commerce version, the same logic works on SaaS vendors and subscriptions.

**Human-approval boundary.**
- Auto-runs: stock checks, ETA comparisons, alerts (Tier 0).
- Tier 1: every PO draft and supplier message.
- Tier 2: none by default. A repeat PO to a trusted supplier under a cap could be promoted later.
- Tier 3: sending a PO (a purchase commitment), cancelling a supplier, changing supplier terms.

**How it plugs into the shared platform.**
- **Emits:** `supply.reorder.alert` (Tier 0), `supply.po.draft` (Tier 3 on send), `supply.supplier_delay.alert` (Tier 0), `supply.landed_cost.alert` (Tier 0), `supply.supplier_message.draft` (Tier 1).
- **Consumes:** supplier emails routed by Inbox (10). Publishes upcoming supplier payments for CFO (2).

**Fun-to-build / demo moment.** A supplier email says "shipment delayed two weeks". The tool extracts the new date, shows which two SKUs will stock out before it arrives, and drafts both a PO to a backup supplier and a note asking the original supplier for an update.

---

### Track 5 · AI Outbound & Pipeline Operator

**Solo-founder JTBD.** "Keep my pipeline moving without me spending evenings researching leads and writing follow-ups, and tell me which deals went quiet and what to say next."

**Why most AI versions fail.** They mass-produce generic "I loved your recent post" emails that hurt the founder's reputation, or they send automatically. Outbound is one of the easiest places for AI to do public damage at scale.

**MVP scope**
- **Weekend v0:**
  - Load a lead list (CSV) and an ICP definition (markdown).
  - Score fit against the ICP with a rubric: deterministic checks for firmographics, LLM judgment for free-text descriptions, with the reason shown.
  - Draft a first-touch email per lead using only facts present in the lead record, and list which facts it used (LLM).
  - Track sequence state: drafted, approved, sent (manually), replied (deterministic).
- **Week-2 stretch:**
  - Reply classification: interested / not now / not interested / unsubscribe / out of office (LLM).
  - Follow-up drafts for non-responders after N days (deterministic timing, LLM draft).
  - Stalled-deal nudges from CRM stage age (deterministic) with a suggested next step (LLM).
  - Enrichment from public company websites.
- **Deterministic vs. LLM:** timing, sequence state, stage age, and suppression lists are code. Fit reasoning, personalization, and reply classification are LLM.

**Data & APIs touched.** CSV lead lists the group writes itself. HubSpot free CRM or a Google Sheet as the pipeline. Gmail API in draft-only mode on a test account. Public company websites for enrichment. Never scrape personal data the group doesn't need.

**Human-approval boundary.**
- Auto-runs: scoring, sequence tracking, reply classification, CRM field updates that are internal (Tier 2).
- Tier 1: every outbound email draft.
- Tier 2: none for sending in v0. Sending stays manual or approved per message.
- Tier 3: any bulk send, and any message to a lead who unsubscribed. Unsubscribes are suppressed permanently by rule.

**How it plugs into the shared platform.**
- **Emits:** `outbound.first_touch.draft` (Tier 1), `outbound.follow_up.draft` (Tier 1), `outbound.reply.classified` (`DigestEntry`), `outbound.deal_stalled.alert` (Tier 0), `outbound.pipeline_weekly` (`DigestEntry`).
- **Consumes:** replies to its sequences, routed by Inbox (10).
- **Boundary with Inbox (10):** Outbound owns prospecting sequences and pipeline. Inbox owns everything else in the founder's mailbox.

**Fun-to-build / demo moment.** Paste 20 leads. Each gets a fit score with its reason and a draft that cites the exact facts it used. Mark one reply "unsubscribe" and watch that lead get locked out of every future sequence.

---

### Track 6 · AI Bookkeeping & Tax Prep

**Solo-founder JTBD.** "Keep my books clean without a Sunday-night receipt hunt, flag what doesn't reconcile, and have a tidy pack ready for my accountant before each tax deadline."

**Why most AI versions fail.** They categorize everything with an LLM, including obvious repeat vendors that a rule would handle perfectly, and they quietly miscategorize. Or they present themselves as a tax advisor. The tool should prepare and organize, and leave filing and tax judgment to the founder and their CPA.

**MVP scope**
- **Weekend v0:**
  - Ingest bank transactions (CSV) and receipts/invoices (PDF or images).
  - Extract receipt fields: vendor, date, total, tax, currency (LLM or OCR extraction, validated by code: totals parse, dates valid).
  - Categorize: vendor → category rules first (deterministic), LLM suggestion only for unknown vendors, with confidence.
  - Match receipts to transactions by amount and date window (deterministic). Flag unmatched items.
- **Week-2 stretch:**
  - Bank reconciliation exceptions against the ledger or Stripe payouts.
  - Quarterly tax reserve estimate: a configurable percentage of profit set aside (deterministic; the percentage is an input from the founder or CPA, not a model guess).
  - CPA-ready pack: categorized ledger export, unmatched items list, receipts folder, and a summary of open questions.
  - Deadline calendar for the founder's jurisdiction, entered by hand.
- **Deterministic vs. LLM:** matching, reconciliation, totals, and reserve math are code. Extraction from documents and suggestions for unknown vendors are LLM.

**Data & APIs touched.** Bank CSV exports. QuickBooks Online sandbox or Xero demo company. Sample receipts generated by the group or public receipt datasets. Stripe payouts from CFO (2).

**Human-approval boundary.**
- Auto-runs: rule-based categorization for known vendors, and exact receipt matches (Tier 2, reversible, logged).
- Tier 1: LLM-suggested categories, fuzzy matches, reserve transfers as suggestions.
- Tier 3: posting adjusting entries to closed periods, moving money to a tax reserve, anything filed with a tax authority.

**How it plugs into the shared platform.**
- **Emits:** `books.category.suggest` (Tier 1), `books.reconcile.exception` (Tier 0), `books.receipt.unmatched` (Tier 0), `books.tax_reserve.suggest` (Tier 1), `books.cpa_pack.ready` (`DigestEntry`).
- **Consumes:** receipts forwarded by Inbox (10). Owns the bank/ledger connector and publishes normalized transactions for CFO (2) and Analytics (9).

**Fun-to-build / demo moment.** Drop a folder of messy receipt photos and a bank CSV. Most match automatically, three land in the queue as exceptions with the receipt image beside the bank line, and one click exports the CPA pack.

---

### Track 7 · AI Legal & Contract Reviewer

**Solo-founder JTBD.** "Before I sign a customer MSA, vendor agreement, or NDA, tell me which clauses break my rules and what to ask for instead. And warn me before anything auto-renews."

**Why most AI versions fail.** They summarize a contract in general terms without comparing it to what this founder actually cares about, or they present output as legal advice. Without a founder playbook, every contract looks "mostly fine".

**MVP scope**
- **Weekend v0:**
  - A founder playbook file: positions like "liability capped at fees paid in the last 12 months", "no auto-renewal longer than 12 months", "payment terms net 30 or better", "IP stays ours for pre-existing work".
  - Ingest contracts (PDF/DOCX → text).
  - Extract key terms: parties, term, renewal, notice period, liability cap, indemnity, payment terms, termination, governing law (LLM extraction into a fixed schema, with clause quotes).
  - Compare extracted terms to the playbook (deterministic comparison where possible) and flag deviations with the quoted clause and a suggested fallback position (LLM wording).
- **Week-2 stretch:**
  - Renewal and lock-in tracker: notice deadline = renewal date − notice period (deterministic), with alerts ahead of the deadline.
  - Plain-English risk summary per contract, ranked by severity.
  - Side-by-side comparison of a counterparty's redline against the previous version.
- **Deterministic vs. LLM:** date math, notice windows, and comparisons of extracted values against playbook rules are code. Extraction, clause interpretation, and suggested wording are LLM.

**Data & APIs touched.** Public sample contracts (for example SEC EDGAR exhibits, or standard templates like Common Paper agreements). Playbook written by the group. PDF text extraction libraries. No legal database subscription needed.

**Human-approval boundary.**
- Auto-runs: extraction, flagging, renewal tracking (Tier 0).
- Tier 1: suggested redlines and reply drafts to the counterparty.
- Tier 3: sending any redline or reply to a counterparty, signing, accepting terms, sending a non-renewal notice. Every output carries a "not legal advice, review before signing" note.

**How it plugs into the shared platform.**
- **Emits:** `legal.clause.flag` (Tier 0/1), `legal.redline.draft` (Tier 1, send is Tier 3), `legal.renewal.alert` (Tier 0), `legal.risk_summary` (`DigestEntry`).
- **Consumes:** contracts arriving as email attachments, routed by Inbox (10). Publishes renewal costs and dates for CFO (2).

**Fun-to-build / demo moment.** Upload a vendor MSA. Three clauses light up against the playbook, each with the quoted text and a suggested fallback, and a banner says "Auto-renews Mar 1; notice deadline Jan 30".

---

### Track 8 · AI Ops & SOP Monitor

**Solo-founder JTBD.** "I run recurring work through contractors, agencies, and checklists. Tell me when a step was skipped or an SLA was missed, and turn the fixes I keep making by hand into an updated SOP."

**Why most AI versions fail.** They generate SOPs from scratch that nobody follows, or they nag about every small deviation. The useful version watches real runs of real processes and only reports drift that matters.

**MVP scope**
- **Weekend v0:**
  - Define 2–3 recurring workflows as checklists with owners, expected timing, and evidence of completion (YAML or a sheet). Examples: weekly payout reconciliation, new-customer onboarding, order fulfillment handoff.
  - Check each run against its checklist using signals from the tools involved (deterministic).
  - Flag missed steps and SLA breaches with the evidence (Tier 0).
- **Week-2 stretch:**
  - Drift detection across runs: a step that is late or skipped repeatedly.
  - SOP update drafts: when the founder or a contractor fixes the same issue ad hoc several times (seen in Slack threads, ticket notes, or comments), draft a proposed SOP change with the examples linked (LLM).
  - Weekly ops health note.
- **Deterministic vs. LLM:** checklist evaluation, timing, and SLA math are code. Reading unstructured fix notes and drafting SOP changes are LLM.

**Data & APIs touched.** Google Sheets or YAML for workflow definitions. GitHub Issues, Linear, Trello, or Notion exports for task runs. Slack export or sample threads for ad-hoc fixes. Helpdesk data from Support (3). All can be mocked with sample files.

**Human-approval boundary.**
- Auto-runs: checks and alerts (Tier 0), reminders to the founder.
- Tier 1: SOP change drafts, reminder drafts to contractors.
- Tier 2: routine internal reminders from a pre-approved template, if promoted.
- Tier 3: publishing an SOP change as the official version, or messaging contractors or customers externally without approval.

**How it plugs into the shared platform.**
- **Emits:** `ops.step_missed.alert` (Tier 0), `ops.sla_breach.alert` (Tier 0), `ops.sop_update.draft` (Tier 1), `ops.weekly_health` (`DigestEntry`).
- **Consumes:** repeat-issue cards from Support (3), signals from Analytics (9).
- **Boundary with Analytics (9):** Analytics watches *metrics*. Ops watches *process steps*.

**Fun-to-build / demo moment.** Replay four weeks of onboarding runs. The monitor shows that the "send welcome kit" step was skipped in 3 of the last 5, finds two Slack threads where someone fixed it by hand, and drafts an SOP change that adds an owner and a deadline to that step.

---

### Track 9 · AI Analytics & Anomaly Watcher

**Solo-founder JTBD.** "Tell me when a number that matters suddenly moves, like revenue, signups, conversion, or errors, and give me the most likely reason with the evidence, before a customer tells me."

**Why most AI versions fail.** They build another dashboard, or they alert on every wiggle until the founder mutes them. Some let a model eyeball a chart and invent a cause. Detection should be statistical and boring; the LLM's job is the explanation.

**MVP scope**
- **Weekend v0:**
  - Pull daily metrics: revenue, orders, signups, conversion, errors (CSV, Stripe test mode, or a PostHog/GA4 export).
  - Anomaly detection against a trailing baseline (for example, outside a range based on the recent median and spread), with day-of-week awareness (deterministic).
  - Emit one alert per anomaly with the metric, expected range, actual value, and time window (Tier 0).
- **Week-2 stretch:**
  - Root-cause drill-down: break the metric down by dimension (channel, device, country, plan, product) to find where the change concentrates (deterministic), then have the LLM write the explanation from those breakdowns and cite them.
  - Correlate with deploys or releases from GitHub.
  - Plain-English weekly board note.
- **Deterministic vs. LLM:** baselines, thresholds, and breakdowns are code. Narrative explanation and the weekly note are LLM, limited to the computed breakdowns.

**Data & APIs touched.** Stripe test mode. PostHog (free tier) or GA4 exports. A Postgres or SQLite database with generated events. GitHub releases API for deploy markers. Synthetic data with planted anomalies makes testing easy.

**Human-approval boundary.** Read-only by nature. Everything is Tier 0 or a `DigestEntry`. If it suggests an action (for example "roll back release"), that suggestion becomes a Tier 1 item owned by the relevant track, never an automatic change.

**How it plugs into the shared platform.**
- **Emits:** `analytics.anomaly.alert` (Tier 0), `analytics.root_cause` (`DigestEntry` attached to the alert), `analytics.weekly_board_note` (`DigestEntry`).
- **Consumes:** Stripe data from CFO (2), transactions from Bookkeeping (6). Owns the product-analytics connector.
- **Dedupe:** repeated anomalies on the same metric update one item instead of creating a new one each day.

**Fun-to-build / demo moment.** Plant a checkout bug in synthetic data. The watcher flags a conversion drop, breaks it down, and reports: "Drop is concentrated on mobile Safari since release v1.42, deployed Tuesday 14:05", with the breakdown table linked.

---

### Track 10 · AI Founder Inbox & Triage

**Solo-founder JTBD.** "My inbox mixes investors, customers, vendors, and noise. Show me what needs me today, draft the replies, and remind me of what I'm waiting on so nothing important slips."

**Why most AI versions fail.** They summarize the inbox (still a list to read), or they auto-reply in the founder's name. Priority is personal: an email from a key investor matters more than its wording suggests. Without a VIP list and the founder's own rules, triage is generic.

**MVP scope**
- **Weekend v0:**
  - Ingest email from a test account (Gmail API or exported `.eml` files).
  - Label by sender type using a VIP list and domain rules first (deterministic), then LLM classification for the rest: investor / customer / vendor / partner / admin / newsletter / spam.
  - Rank by "needs a reply from me" and urgency (LLM judgment, with the reason shown).
  - Draft replies for the top items in the founder's voice, based on a few sample emails (LLM).
- **Week-2 stretch:**
  - Waiting-on tracker: detect threads where the founder asked for something and got no reply after N days, and threads where someone is waiting on the founder (deterministic thread state + LLM detection of asks).
  - Slack and DM sources.
  - Routing: forward support mail to Support (3), supplier mail to Supply (4), contracts to Legal (7), receipts to Bookkeeping (6), prospect replies to Outbound (5).
  - Daily inbox brief.
- **Deterministic vs. LLM:** VIP lists, thread state, timers, and routing rules are code. Classification of unknown senders, urgency, ask detection, and drafting are LLM.

**Data & APIs touched.** A dedicated test Gmail account filled with sample threads the group writes. Gmail API (draft scope only). Slack API on a free workspace. Exported email files for offline work.

**Human-approval boundary.**
- Auto-runs: labeling, archiving obvious newsletters (Tier 2, reversible), routing copies to other tracks.
- Tier 1: every reply draft.
- Tier 2: none for sending replies in v0.
- Tier 3: sending anything to investors, customers, or the public without approval; deleting mail.

**How it plugs into the shared platform.**
- **Emits:** `inbox.reply.draft` (Tier 1), `inbox.needs_reply.alert` (Tier 0), `inbox.waiting_on.alert` (Tier 0), `inbox.daily_brief` (`DigestEntry`).
- **Consumes:** nothing required. Acts as the router for email-borne inputs to tracks 3, 4, 5, 6, and 7. Owns the email/Slack connector.

**Fun-to-build / demo moment.** Load 60 sample emails. The brief shows five that need the founder today, with drafts. A thread from 9 days ago appears as "Waiting on: Acme to send signed contract", and a supplier email is routed straight to the Supply track.

---

## Part 4 · Quick Comparison Matrix & Team Assignment Guide

### 4.1 Matrix

Difficulty is relative within this set: **Low** means a weekend v0 is realistic for one person, **Medium** means the v0 is doable but the stretch needs real integration work, and **High** means correctness or trust is hard to get right.

| # | Track | Difficulty | Primary APIs / data | Highest risk tier it touches | Best builder profile |
|---|---|---|---|---|---|
| 1 | Shared Core: Founder Command & Approval Queue | Medium | Track events, SQLite/Postgres, email/Slack delivery | Enforces Tier 3 | Frontend/UX + backend |
| 2 | AI CFO & Cashflow Copilot | Medium | Stripe test mode, bank CSV, Plaid Sandbox, accounting exports | Tier 3 (payments) | Backend/data |
| 3 | AI Support Lead | Medium | Helpdesk or GitHub Issues, Stripe, local help docs | Tier 3 (large refunds) | Agent/prompting |
| 4 | AI Supply Chain & Vendor Ops | Medium | Shopify dev store, supplier CSVs, supplier emails | Tier 3 (sending POs) | Backend/data |
| 5 | AI Outbound & Pipeline Operator | Low–Medium | CSV leads, HubSpot free or Sheets, Gmail drafts | Tier 3 (bulk sends) | Agent/prompting |
| 6 | AI Bookkeeping & Tax Prep | Medium–High | Bank CSV, receipts, QuickBooks sandbox or Xero demo | Tier 3 (filings, reserve moves) | Backend/data |
| 7 | AI Legal & Contract Reviewer | Medium | Public sample contracts, PDF/DOCX extraction, playbook file | Tier 3 (signing, sending redlines) | Agent/prompting |
| 8 | AI Ops & SOP Monitor | Medium | Sheets/YAML definitions, task-tool exports, Slack samples | Tier 3 (publishing SOPs) | Backend/integrations |
| 9 | AI Analytics & Anomaly Watcher | Low–Medium | Stripe, PostHog/GA4 exports, synthetic events, GitHub releases | Tier 0 (read-only) | Backend/data |
| 10 | AI Founder Inbox & Triage | Medium | Gmail API (test account), Slack API, `.eml` samples | Tier 3 (sending as the founder) | Integrations + agent/prompting |

### 4.2 Assignment guide

- **Core needs the most reliable builder, or a pair** (one frontend/UX, one backend). Every other track depends on its contract, even though nobody has to wait for it to be finished.
- **Pair by shared data, not by similarity.** CFO + Bookkeeping share transactions. Support + Inbox share messages. Supply + Ops share process signals. Put those pairs next to each other so connector ownership gets settled early.
- **If fewer than 10 people:** merge Analytics (9) into CFO (2), or Ops (8) into the Core. Both are mostly read-only and deterministic.
- **If more than 10 people:** split the Core into queue UI and policy/audit/runner, or add a "mock company" role that builds one shared fictional dataset (a fake DTC or SaaS company with bank lines, tickets, orders, emails, and contracts) that every track uses. A shared dataset makes the final demo feel like one business.
- **Match risk to care, not skill.** Tracks that touch money or outside communication (CFO, Support, Outbound, Legal, Inbox) need builders who will respect the tier rules.

### 4.3 Running a 2-week group sprint

| When | What happens | Done when |
|---|---|---|
| **Day 1 (kickoff)** | Agree on the `ActionItem` schema v0.1, connector owners, and the fictional company dataset. Core owner ships the mock queue and fixtures folder. | Every track can write a JSON file and see it in the mock queue. |
| **Weekend 1** | Each track builds its weekend v0 against the mock queue, using mock or sandbox data. | Each track emits at least one valid Tier 0 item and one valid Tier 1 item. |
| **Midweek check (about 30 min)** | Schema validation on everyone's output. Settle connector ownership disputes. Cut scope that isn't working. | All emitted items pass validation. |
| **Week 2** | Tracks add their stretch features and their preview drawer. Core replaces the mock queue with the real one, adds policy, audit log, and digest delivery. | Each track meets the "plugged in" definition in Part 2.4. |
| **Demo day** | Run one scripted day in the fictional company: a duplicate charge, a delayed shipment, an overdue invoice, a contract near renewal, a conversion drop. Watch them land in one morning brief. | The founder persona clears the queue in one sitting, and the audit log explains every action. |

**Ground rules that keep it fun and clean**

- Freeze the schema after Day 1; only add optional fields.
- No track sends real email, moves real money, or posts publicly during the sprint. Use sandboxes, draft modes, and test accounts.
- Every demo shows one case where the AI is wrong or unsure, and what the founder sees.
- Judge each track by the Part 1 test: does it do useful work without being opened, and does it only interrupt for real decisions?

---

*Sources for the theme: `sources/seed1.txt` (FoundingTeams.ai RFS snapshot, "Tools for the 100x Solo Founder", a16z Speedrun, May 2026) and `sources/seed2.txt` (Superframeworks summary of a16z Speedrun ideas, including the "fat startups" framing). Everything else in this doc is product framing and build guidance for the group, not sourced market data.*
