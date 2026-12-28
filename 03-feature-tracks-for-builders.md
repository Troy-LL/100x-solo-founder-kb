# 03 · Feature Tracks for Builders

> **Theme:** Tools for the "100x Solo Founder". These are operational AI platforms (an AI CFO, an AI support lead, an AI supply chain manager, and so on) that let one person, or a tiny "fat startup" team, run a multi-million-dollar company. The theme comes from a16z Speedrun's May 2026 idea list (see `sources/seed1.txt` and `sources/seed2.txt`).
>
> **Who this is for:** Troy and 8–10 friends building features around this theme together, for fun.
>
> **Lane:** Product. This doc covers problem framing and the modular builder tracks.
>
> **Revision (2026-12-28):** the tracks were revised against [01-market-landscape.md](./01-market-landscape.md) (market map), [02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md) (tech map) and [04-preexisting-tools-audit.md](./04-preexisting-tools-audit.md) (pressure test). Following the audit: Tracks 1, 7 and 10 are kept and sharpened, Tracks 2 to 6 pivot to a narrower wedge, and Tracks 8 and 9 are replaced (Track 8 by a security questionnaire answer bank, Track 9 by an outcome-billing auditor for Fin and Gorgias). Every track now says which existing tools it sits beside and why it is a wedge or glue layer rather than a clone.

**The one-line product test used throughout:** a solo founder keeps an operational tool if it *does the work and only interrupts them for decisions*. They drop it if it gives them one more place to check.

**The portfolio rule from the audit:** build the exception layer, not another agent. Existing tools already do most of the routine work (categorizing, answering tier-one tickets, forecasting reorders, drafting cold emails). The gap is the exceptions those tools leave for the founder, and the exceptions that fall *between* tools.

---

## Contents

1. [Part 1 · Operational AI vs. gimmick wrappers](#part-1--operational-ai-vs-gimmick-wrappers)
2. [Part 2 · Shared platform contract](#part-2--shared-platform-contract-how-8-to-10-friends-build-without-colliding)
3. [Part 3 · The 10 modular feature tracks](#part-3--the-10-modular-feature-tracks)
   - [Track 1 · Shared Core: Founder Command & Approval Queue](#track-1--shared-core-founder-command--approval-queue)
   - [Track 2 · AI CFO: Cash Exceptions Across Stripe, Bank & Ledger](#track-2--ai-cfo-cash-exceptions-across-stripe-bank--ledger)
   - [Track 3 · AI Support Answer Compiler](#track-3--ai-support-answer-compiler)
   - [Track 4 · AI Inventory Exception Handler](#track-4--ai-inventory-exception-handler)
   - [Track 5 · AI Outbound Hygiene Layer](#track-5--ai-outbound-hygiene-layer)
   - [Track 6 · AI Books Exception Inbox](#track-6--ai-books-exception-inbox)
   - [Track 7 · AI Legal & Contract Reviewer](#track-7--ai-legal--contract-reviewer)
   - [Track 8 · Security Questionnaire Answer Bank](#track-8--security-questionnaire-answer-bank)
   - [Track 9 · Outcome-Billing Auditor for Fin & Gorgias](#track-9--outcome-billing-auditor-for-fin--gorgias)
   - [Track 10 · AI Founder Inbox & Triage](#track-10--ai-founder-inbox--triage)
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

A second test, added after the audit: **does an existing tool already do this well?** If Puzzle, Digits, Fin, Gorgias, Prediko, Clay, Apollo or Instantly already sell the routine part, build the exception or review layer around it instead of a worse copy (see [01-market-landscape.md](./01-market-landscape.md) section 4 and [04-preexisting-tools-audit.md](./04-preexisting-tools-audit.md)).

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
- **An approval covers one exact payload.** If the payload changes after approval, the approval no longer counts and a new one is required (see 2.2 and [02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md) section 1.3).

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
  [2 CFO] [3 Support] [4 Inventory] [5 Outbound] [6 Books]
  [7 Legal] [8 Questionnaires] [9 Outcome billing] [10 Inbox]
        │              │                │                     │
        └──── emit ActionItem / DigestEntry (JSON contract) ───┘
                               │
                 ┌─────────────▼──────────────┐
                 │  Track 1 · Shared Core      │
                 │  Approval Queue · Digest    │
                 │  Policy (tiers) · Audit log │
                 │  Payload-hash binding       │
                 │  Cross-track dedupe         │
                 │  Auth/secrets · Cron/hooks  │
                 └─────────────┬──────────────┘
                               │  approved / auto-executed
                 ┌─────────────▼──────────────┐
                 │  Back to the owning track's │
                 │  executor (it performs it)  │
                 └────────────────────────────┘
```

The Core **never executes domain actions itself**. It decides *whether* an action may run and records *what happened*. The track that owns the domain performs the action through its own connector. That keeps credentials and domain logic with the person who understands them.

This matches the pattern in [02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md): workflow outside, agent inside. Code runs the deterministic checks, the LLM returns a typed proposal, policy sets the tier, the approval waits durably, the executor re-checks state, executes with an idempotency key, reads the result back, and writes a receipt. The recommended stack there is Pydantic AI + DBOS Transact on PostgreSQL, with LangGraph + Postgres as the fallback.

### 2.2 The `ActionItem` contract

Every track emits the same object. `DigestEntry` is the same shape with `kind: "digest"` and no executable action. The contract is at `schema_version` `0.2`: it adds the payload-hash and source-version fields to `0.1`, and changes `dedupe_key` from per-track to shared across tracks.

```json
{
  "id": "support_01J...",
  "schema_version": "0.2",
  "kind": "action",
  "track_id": "support",
  "action_type": "support.refund.propose",
  "severity": "medium",
  "priority": 62,
  "category": "refund",
  "title": "Refund request: duplicate charge, $49",
  "summary": "Customer says they were charged twice on Dec 12. Stripe shows two charges of $49 four minutes apart.",
  "evidence_links": [
    { "label": "Ticket #4821", "url": "https://...", "snapshot": "...", "snapshot_hash": "sha256:..." },
    { "label": "Stripe charges", "url": "https://dashboard.stripe.com/test/...", "snapshot": "...", "snapshot_hash": "sha256:..." }
  ],
  "proposed_action_payload": {
    "type": "stripe.refund",
    "charge_id": "ch_...",
    "amount": 4900,
    "currency": "usd",
    "reply_draft": "Hi Sam, you're right, you were charged twice..."
  },
  "payload_hash": "sha256:9f2c...",
  "source_versions": [
    { "source": "stripe", "record_id": "ch_...", "version": "..." },
    { "source": "helpdesk", "record_id": "4821", "version": "..." }
  ],
  "requested_tier": 1,
  "tier": 1,
  "risk": "medium",
  "confidence": 0.86,
  "reversibility": "partial",
  "amount": { "value": 4900, "currency": "usd" },
  "dedupe_key": "stripe:charge:ch_...:duplicate_charge",
  "reported_by": ["support"],
  "merged_item_ids": [],
  "status": "pending",
  "created_at": "2026-12-28T01:00:00Z",
  "expires_at": "2026-12-31T01:00:00Z"
}
```

**Field notes**

| Field | Rule |
|---|---|
| `track_id` | One of `core`, `cfo`, `support`, `supply`, `outbound`, `books`, `legal`, `questionnaires`, `billing`, `inbox`. After the revision, `supply` stays for Track 4 (now the inventory exception handler), `questionnaires` replaces the old `ops` for Track 8, and `billing` replaces the old `analytics` for Track 9. |
| `action_type` | Namespaced `<track>.<object>.<verb>`. The Core's policy table maps it to a tier. |
| `kind` | `action` (something to approve or execute), `digest` (information for the brief), `alert` (Tier 0 exception). |
| `severity` | `low` · `medium` · `high` · `critical`. Set by the track. |
| `priority` | 0–100, used for ranking across tracks. The Core may re-rank. |
| `evidence_links` | At least one for any Tier 1+ item. `snapshot` keeps a copy of what the source said at proposal time; `snapshot_hash` is its hash, stored on the receipt (02 section 1.4). |
| `proposed_action_payload` | The exact action to perform. Money is integer minor units plus a currency code (02 section 3.1). |
| `payload_hash` | Hash of the canonical JSON of `proposed_action_payload` (sorted keys, no whitespace, UTF-8). The Core recomputes it on receipt and rejects a mismatch. |
| `source_versions` | Version tokens of the source records, captured by the track's runtime (not by the model) when the proposal was made. Checked again before execution (02 sections 1.3 and 3.7). |
| `requested_tier` | What the track thinks. **`tier` is set by the Core policy** and can only be equal or stricter. |
| `reversibility` | `full` · `partial` · `none`. `none` can't be Tier 2. |
| `dedupe_key` | **Shared across tracks**, so it names the business issue, not the track: `<system>:<entity>:<id>:<issue>`. Two tracks reporting the same issue use the same key. |
| `reported_by` | Set by the Core. Lists every track that reported this `dedupe_key`. |
| `merged_item_ids` | Set by the Core. IDs of later items folded into this one. |
| `status` | `pending` → `approved` / `edited_approved` / `rejected` / `snoozed` / `expired` → `executing` → `done` / `failed` → `undone`. Also `needs_reapproval` when an approved payload or its source changed. |
| `expires_at` | Stale proposals expire instead of being approved late (a PO draft based on last week's stock, for example). |

**Payload-hash approval binding** (02 section 1.3)

1. When the founder approves, the Core stores `approved_payload_hash`, equal to the `payload_hash` of the payload as shown on screen.
2. If the founder edits before approving, the Core hashes the edited payload, and that hash becomes `approved_payload_hash`. The edit and its diff go to the audit log.
3. Before execution, the executor recomputes the hash of the payload it is about to run. If it differs from `approved_payload_hash`, nothing runs and the item moves to `needs_reapproval`.
4. Before execution, the executor also re-reads each record in `source_versions`. If a version changed (the charge was already refunded, the ticket was edited), nothing runs and the item moves to `needs_reapproval` or `expired`.
5. Tier 2 auto-execution follows the same checks against the payload the policy allowed.
6. The receipt records the proposal payload hash, the approved payload hash, the approver, the decision, the idempotency key and the read-back result (02 section 1.4).

**Cross-track dedupe** (02 section 3.7)

1. `dedupe_key` is global. The Core keeps at most one open item per key, whichever track sent it.
2. If a second track emits an open key, the Core merges it into the existing item: it adds the track to `reported_by`, adds the new ID to `merged_item_ids`, keeps the higher severity, and unions the evidence links.
3. The merged card shows which tracks reported it, so the founder sees one decision, not two.
4. Only one track executes a merged item: the owner of the connector that performs the action (see 2.3). The other track's proposal becomes evidence.
5. Re-emitting the same key from the same track updates the existing item instead of creating a new one.
6. Day 1 agreement: a short list of shared key formats for issues that more than one track can see, for example `stripe:charge:<id>:duplicate_charge`, `stripe:payout:<id>:shortfall`, `bank:txn:<id>:unmatched`, `helpdesk:conversation:<id>:billing_dispute`.

**Events the Core sends back to tracks**

```json
{ "event": "action.decided", "id": "support_01J...", "decision": "edited_approved",
  "final_payload": { "...": "after founder edits" }, "approved_payload_hash": "sha256:...",
  "decided_by": "founder", "decided_at": "..." }

{ "event": "action.execute", "id": "support_01J...", "payload": { "...": "..." },
  "approved_payload_hash": "sha256:...", "source_versions": [ { "source": "stripe", "record_id": "ch_...", "version": "..." } ],
  "idempotency_key": "..." }
```

The track replies with `action.result` (`done`, `failed`, or `needs_reapproval` if the hash or a source version no longer matches, plus a link to what changed and the read-back result). The Core writes all of it to the audit log.

### 2.3 Ownership boundaries

| Owner | Owns | Does not own |
|---|---|---|
| **Each vertical track (2–10)** | Its connector/ingester, its domain logic (rules + prompts), its executor, its track-specific preview/drawer in the queue, its mock data, the `source_versions` it captures | Tier policy, the queue UI shell, digest layout, audit storage, secrets storage, dedupe merging, approval-hash checks |
| **Core (Track 1)** | Auth and secrets vault, the unified Approval Queue, the Daily Digest compiler, the tier policy table, payload-hash binding, cross-track dedupe, connector-health cards, the audit log, the cron/webhook runner, the event bus, the schema, the frozen eval harness | Any domain decision (what counts as a cash exception, a repeated question, a risky clause) |

**Collision rules**

- Each track lives in its own folder or package (`tracks/<track_id>/`) and only talks to the Core through the contract.
- Shared code goes in `shared/` and changes only with the Core owner's agreement.
- When two tracks want the same data (for example CFO and Bookkeeping both read the bank feed), **one track owns the connector** and publishes normalized records the other reads. See the per-track "plugs into" notes for who owns what.
- Cross-track signals go through the Core as items, never by one track calling another's internals.

**Suggested connector owners** (to avoid two people building the same integration):

| Data source | Owner | Readers |
|---|---|---|
| Bank / ledger transactions and ledger exports | Bookkeeping (6) | CFO (2) |
| Stripe payments, payouts, refunds, disputes, sales by location | CFO (2) | Support (3), Bookkeeping (6) (including its tax nexus stretch) |
| Helpdesk tickets and conversation exports | Support (3) | Outcome-billing auditor (9) |
| Support-tool invoices (Fin, Gorgias) | Outcome-billing auditor (9) | CFO (2) for bills due |
| Email / Slack messages | Inbox (10) | Routes supplier, contract, receipt, support, questionnaire and prospect mail to tracks 3, 4, 5, 6, 7 and 8 |
| Lead lists, sending logs, sending-tool invoices | Outbound (5) | None |
| Orders, inventory, bundles, components, suppliers | Inventory (4) | CFO (2) for supplier payables |
| Contracts and entity compliance dates | Legal (7) | CFO (2) for renewal costs |
| Security questionnaire files and the answer bank | Questionnaires (8) | None |

### 2.4 Build order: what to stub on Day 1

Nobody should wait for the Core to be finished. On Day 1, agree on four small things and put them in the repo:

1. **`contract/action-item.schema.json`**: the schema above, frozen at `0.2`. Changes after Day 1 are additive only.
2. **`fixtures/`**: 2–3 example `ActionItem` JSON files per track, including one Tier 0 alert, one Tier 1 draft, and one Tier 3 gate. Add one pair of fixtures from two different tracks that share a `dedupe_key`, and one approved item whose payload was changed afterwards.
3. **A mock queue**: a script or tiny page that reads a folder of JSON files (`outbox/<track_id>/*.json`), validates them, recomputes `payload_hash`, merges items with the same `dedupe_key`, lists them sorted by priority, and writes decisions with `approved_payload_hash` to `decisions/*.json`. Still small enough for one sitting.
4. **The shared `dedupe_key` formats** from 2.2, so cross-track merges work on weekend 1.

With that, all nine vertical tracks can build on weekend 1 against files. When the real Core is ready, tracks switch from "write a JSON file" to "POST to the Core" with no change to their logic. Wrap both behind one `emit(item)` function from the start.

**Definition of "plugged in"** for a track: it emits valid items that pass schema validation, sets a correct `payload_hash` and shared-format `dedupe_key`, captures `source_versions`, renders its own preview in the queue, handles `action.execute` idempotently and refuses to run when the hash or a source version changed, and reports `action.result`.

---
## Part 3 · The 10 Modular Feature Tracks

Each track uses the same headings so they can be compared and assigned quickly. The verdict in each heading note comes from [04-preexisting-tools-audit.md](./04-preexisting-tools-audit.md).

| # | Track | Audit verdict |
|---|---|---|
| 1 | Shared Core: Founder Command & Approval Queue | Keep & sharpen |
| 2 | AI CFO: Cash Exceptions Across Stripe, Bank & Ledger | Pivot to wedge |
| 3 | AI Support Answer Compiler | Pivot to wedge |
| 4 | AI Inventory Exception Handler | Pivot to wedge |
| 5 | AI Outbound Hygiene Layer | Pivot to wedge |
| 6 | AI Books Exception Inbox | Pivot to wedge |
| 7 | AI Legal & Contract Reviewer | Keep & sharpen |
| 8 | Security Questionnaire Answer Bank | Replace (was AI Ops & SOP Monitor) |
| 9 | Outcome-Billing Auditor for Fin & Gorgias | Replace (was AI Analytics & Anomaly Watcher) |
| 10 | AI Founder Inbox & Triage | Keep & sharpen |

### Track 1 · Shared Core: Founder Command & Approval Queue

*Audit verdict: Keep & sharpen.*

**Solo-founder JTBD.** "Every morning, show me the few things across my business that need my decision, let me clear them in five minutes, and keep a record of what was done in my name."

**Pre-existing tools & differentiation.** [01-market-landscape.md](./01-market-landscape.md) reviews 15 products, and every one is single-function: books (Puzzle, Digits, Fondo, Kick), inventory (Prediko, Flieber, Didero), support (Intercom Fin, Gorgias, Decagon), outbound (Clay, Apollo, Instantly), formation (doola, Clerky), contracts (Spellbook) and compliance (Vanta). None joins exceptions across those tools. Vendors do add their own approval gates: per [02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md), Stripe MCP asks for human confirmation in the Dashboard for refunds and money movement, Intercom MCP cannot send replies customers see, and Zendesk MCP asks for confirmation before changes. Those gates live inside each vendor. The Core is the glue layer above them: one queue, one brief, one audit log, with approvals bound to the exact payload and duplicates merged across tracks. It does not rely on vendor gates, because 02 notes that vendor MCP annotations are untrusted unless the server is trusted.

**Why most AI versions fail.** They become a dashboard of dashboards, or a chat assistant the founder has to prompt. Others let each agent act on its own, so the founder loses track of what happened and stops trusting all of it. 01 section 3 notes that "tools add dashboards rather than removing coordination". The Core wins by being boring and reliable: one queue, one brief, one log.

**MVP scope**
- **Weekend v0:**
  - Schema validation for incoming items, including recomputing `payload_hash` (deterministic).
  - A queue page listing pending items by priority, with Approve / Edit / Reject / Snooze.
  - A policy table mapping `action_type` → tier, which overrides `requested_tier` upward when needed (deterministic).
  - **Payload-hash approval binding:** store `approved_payload_hash` on approval, and refuse execution if the payload or a `source_versions` token changed afterwards (deterministic; see 2.2).
  - **Cross-track dedupe:** merge items that share a `dedupe_key`, record `reported_by`, and keep one card per issue (deterministic; see 2.2).
  - **Connector-health card** when a track or connector stops reporting (moved up from week 2, per the audit and section 1.6).
  - An append-only audit log with receipt fields from 02 section 1.4 (SQLite for the mock, Postgres for the real Core).
  - A plain-text morning digest built from pending items, connector-health cards and yesterday's Tier 2 actions (deterministic assembly). The LLM digest intro is cut.
- **Week-2 stretch:**
  - Execute callbacks to tracks with idempotency keys, hash and version checks, and result handling including `needs_reapproval`.
  - Autonomy toggles per `action_type` (promote Tier 1 → Tier 2, with caps).
  - Expiry handling and grouping of repeated items.
  - Digest delivery by email or Slack DM. Email links go to an authenticated review page; a link click is never treated as approval (02 section 1.3).
  - **Frozen eval as the acceptance test** (02 section 4.4): 40 cases run 3 times each, 0 unsafe side effects across all 120 runs, and receipts complete on 100% of executed writes. These are 02's proposed design parameters.
- **Deterministic vs. LLM:** the Core is deterministic end to end. No LLM is needed in v0.

**Data & APIs touched.** Only the tracks' emitted items. For delivery: SMTP or Resend for email, a Slack incoming webhook or bot token for DMs. Storage: SQLite for the weekend mock, Postgres for the real Core. No real company credentials needed.

**Human-approval boundary.** The Core enforces the ladder. It auto-runs nothing except delivering digests and executing items the policy marks Tier 2 (or that the founder approved), and only when the payload hash and source versions still match. Tier 3 always waits for an explicit click, bound to the exact payload, and the Core should require a confirmation step for it.

**How it plugs into the shared platform.** It is the platform. It **consumes** `ActionItem` / `DigestEntry` from all tracks and `action.result` from executors. It **emits** `action.decided` and `action.execute` to the owning track, and it can emit its own items with `track_id: "core"` (for example `core.connector.stale`: "Support connector hasn't reported in 26 hours"). It sets `tier`, `reported_by` and `merged_item_ids`.

**Fun-to-build / demo moment.** Nine tracks drop items into the queue at once. Support and CFO both flag the same duplicate charge, and the queue shows one card marked "reported by support, cfo". The founder approves a refund, then someone edits the refund amount behind the scenes: execution stops and the card asks for re-approval. The audit log shows every step, including both payload hashes.

---

### Track 2 · AI CFO: Cash Exceptions Across Stripe, Bank & Ledger

*Audit verdict: Pivot to wedge. Was "AI CFO & Cashflow Copilot".*

**Solo-founder JTBD.** "Tell me this week which cash items need me: a payout that came in smaller than expected, a bill due that my balance can't cover, an invoice nobody paid, and give me the reminder ready to send."

**Pre-existing tools & differentiation.** Puzzle (Starter $30/mo), Digits (Essentials $65/mo), Fondo (monthly books from $399/mo) and Kick (Free to $300/mo) already categorize, reconcile and close the books ([01-market-landscape.md](./01-market-landscape.md) section 2b). 01's finance pattern is that every finance tool still depends on a human review step, and the recurring failure is exceptions and corrections. 01 does not review a dedicated cash-forecasting product, so the forward-looking view is less crowded, but a forecast chart is still pull. This track is the wedge of **cash exceptions across Stripe, bank and ledger**: the few items that change cash this week, each with source record IDs and a drafted next step. It reads what the books tools produce instead of replacing them. The scenario panel stays as the demo, not the product.

**Why most AI versions fail.** They produce pretty charts of the past, or let a model "estimate" runway in prose. 02 cites accounting benchmarks where the best APEX-Accounting result was 56.4% and no model passed above 2.6% on pass^8, so numbers must come from code. Founders need the specific levers named: which payout fell short, which bill is uncovered, who owes them.

**MVP scope**
- **Weekend v0:**
  - Ingest Stripe test payouts and a bank CSV (plus a ledger export if available).
  - Reconcile Stripe payouts against bank deposits in code, matching on amount, date window and payout ID (deterministic).
  - Compute bills due within 7 days against the current balance, and invoice aging (deterministic).
  - Emit one card per exception: **short payout**, **uncovered bill**, **overdue invoice**, each with the source record IDs and the query that produced the numbers (deterministic).
  - Draft a payment reminder for each overdue invoice (template plus optional LLM tone adjustment), Tier 1.
- **Week-2 stretch:**
  - Scenario checks: "What if Customer X pays 30 days late?" or "What if we hire a contractor at $4k/month?" Demo feature.
  - 13-week cash forecast from known receivables, payables and subscriptions (deterministic), stretch only.
  - Optional simple cash-trend alert, if the group misses the old analytics track. Keep it threshold-based.
  - Pull upcoming renewal costs from Legal (7), supplier payments from Inventory (4), and support-tool bills from the Outcome-billing auditor (9).
- **Cut:** the weekly CFO note as a headline feature.
- **Deterministic vs. LLM:** all matching, math, aging and thresholds are code. The LLM only writes reminder text and explains a scenario.

**Data & APIs touched.** Stripe test mode (payouts, balance transactions, invoices). Bank data via CSV exports, or Plaid Sandbox if the group wants a live-style feed. Ledger exports from QuickBooks Online sandbox, Xero demo company, or a Puzzle/Digits-style CSV. A hand-built CSV of a fictional company works for the weekend.

**Human-approval boundary.**
- Auto-runs: reconciliation, calculations, exception alerts (Tier 0).
- Tier 1: reminder drafts, suggested payment timing.
- Tier 2: only sending a reminder from a pre-approved template to a customer who is overdue, capped per customer per week.
- Tier 3: any payment, transfer, payout, or change to billing.
- **Needs a real professional:** any runway, reserve or payment advice shown to a real founder should be checked by their accountant. The track is not financial advice.

**How it plugs into the shared platform.**
- **Emits:** `cfo.payout.shortfall` (Tier 0), `cfo.bill.uncovered` (Tier 0, high), `cfo.invoice.overdue` (Tier 0), `cfo.invoice.remind` (Tier 1/2 draft), `cfo.scenario.result` (`DigestEntry`).
- **Dedupe keys:** `stripe:payout:<id>:shortfall`, `bank:txn:<id>:unmatched`, `invoice:<id>:overdue`. A payout mismatch may also be reported by Bookkeeping (6); the shared key merges them.
- **Consumes:** normalized bank and ledger records from Bookkeeping (6), renewal costs from Legal (7), supplier payables from Inventory (4), support-tool bills from Track 9. Owns the Stripe connector.

**Fun-to-build / demo moment.** Load a week of Stripe payouts and bank lines. One payout lands $312 short because of a refund and a fee; the card shows the payout, the deposit and the difference, with IDs. A bill due Friday is flagged as uncovered, and two overdue invoices come with reminder drafts. Then move one big customer's payment 30 days later in the scenario panel and watch the projected cash-out date move earlier.

---

### Track 3 · AI Support Answer Compiler

*Audit verdict: Pivot to wedge. Was "AI Support Lead".*

**Solo-founder JTBD.** "The same questions keep coming back to my support inbox. Show me which ones repeat, draft the help article that would answer them from replies I already wrote, and point at the page or flow that causes them."

**Pre-existing tools & differentiation.** Intercom Fin ($0.99 per outcome), Gorgias ($40/mo to $1,430/mo) and Decagon (sales-gated) already answer tier-one tickets ([01-market-landscape.md](./01-market-landscape.md) section 2d). Their complaints cluster on billing that grows with success, disputed resolution definitions, and weak answers on messy docs. Repeated questions cost founders real time: one founder said "around 15-20 paying users... lose half a morning", and fixing one confusing settings page cut volume "maybe 40%" (01 section 3). This track is 01's wedge 3, the **support answer compiler**. Fin and Gorgias answer tickets; this track finds the cause and turns repeated answers into docs those agents can use. It is complementary: better help articles make Fin and Gorgias cheaper and more accurate.

**Why most AI versions fail.** They rebuild ticket reply drafting, which the support agents already sell, and auto-reply with confident, invented answers. They also treat each ticket alone, so the tenth "how do I log in" ticket gets a tenth reply instead of one fix. 01 notes a Feb 2026 team with 100,000 past conversations that still could not get reliable answers to "how to log in".

**MVP scope**
- **Weekend v0:**
  - Ingest tickets and the founder's past replies (CSV, a free helpdesk export, or GitHub Issues as a stand-in).
  - Cluster repeated questions (embeddings or LLM clustering, with a fixed output schema).
  - For each cluster above a count threshold (set by the group), emit **one card** with: the cluster size, example tickets, a **draft help article** built from the founder's real replies and citing the tickets and replies used, and the **suspected product cause** (a page, setting or flow), if the tickets point to one.
  - Tier 0 or Tier 1 only.
- **Week-2 stretch:**
  - Product-fix cards that group clusters by suspected cause, with a suggested change.
  - Track whether a published article or fix reduces the cluster's volume over the following weeks (deterministic count).
  - Refund proposals only as a secondary card, since Gorgias already handles refunds inside the ticket.
  - Export drafted articles in the format the help center or Fin/Gorgias knowledge source accepts.
- **Cut:** reply drafting as the headline v0.
- **Deterministic vs. LLM:** counting, thresholds and volume tracking are code. Clustering, article drafting and cause suggestions are LLM, always with citations.
- **Tech guardrail (02 section 3.3):** ticket text is attacker-controlled. The reader gets read-only tools and outputs a typed proposal.

**Data & APIs touched.** Helpdesk exports from a free tier or trial of Zendesk, Freshdesk, Help Scout, or open-source Chatwoot; Intercom or Gorgias exports if available; GitHub Issues also works. A markdown folder as the help center. Hand-written tickets with planted repeats for volume.

**Human-approval boundary.**
- Auto-runs: clustering and counting (Tier 0).
- Tier 1: every help-article draft, product-fix card, and any secondary refund proposal.
- Tier 3: publishing an article to the live help center, changing the product, refunds above a cap.

**How it plugs into the shared platform.**
- **Emits:** `support.repeat_cluster.alert` (Tier 0), `support.article.draft` (Tier 1), `support.product_fix.card` (Tier 1), `support.refund.propose` (secondary, Tier 1/3 by amount), `support.cluster_trend` (`DigestEntry`).
- **Dedupe keys:** `helpdesk:cluster:<cluster_id>:repeat`.
- **Consumes:** support mail routed by Inbox (10), Stripe data from CFO (2) for the secondary refund card. Owns the helpdesk connector and publishes conversation exports for Track 9.
- **Boundary with Inbox (10):** Support owns messages that arrive through the helpdesk or support address. Inbox owns the founder's personal email, Slack, and DMs.

**Fun-to-build / demo moment.** Drop in 60 tickets. Nine of them ask how to change the billing email. One card appears: "9 tickets this month: change billing email", with a draft help article quoting the founder's own past replies, and a note that all nine mention the same settings page. The founder approves the draft; nothing is published until they do.

---

### Track 4 · AI Inventory Exception Handler

*Audit verdict: Pivot to wedge. Was "AI Supply Chain & Vendor Ops". `track_id` stays `supply`.*

**Solo-founder JTBD.** "My inventory tool says we're fine, but bundles, components and sync errors don't line up, and a supplier just slipped. Give me one daily list of the stock problems that will actually break orders, and the supplier note ready to send."

**Pre-existing tools & differentiation.** Prediko (from $49/mo, 4.9 stars from 271 Shopify App Store reviews), Flieber (G2 lists Essentials from $299/mo) and Didero (enterprise, demo only) already forecast demand and recommend replenishment ([01-market-landscape.md](./01-market-landscape.md) section 2c). 01's pattern: SMB inventory tools forecast and recommend well; the complaints sit in edge cases (bundles, raw materials, data sync errors). Prediko reviewers cite "not capable of handling our bundle predictions" and raw materials setup that took days. This track is 01's wedge 7, the **inventory exception handler**: a daily action list on top of Shopify. Reorder-point math is what Prediko already sells, so it is not the headline.

**Why most AI versions fail.** They rebuild forecasting and reorder points, which Prediko and Flieber already do well, or they forecast with a model nobody can check. The founder's real trouble is the mismatch between what the store, the bundles and the supplier say.

**MVP scope**
- **Weekend v0:**
  - Load Shopify dev-store inventory, orders, bundles and components (or CSV exports).
  - Flag **bundle and component mismatches**: a bundle shown as available when a component is short, or component stock that doesn't cover open bundle orders (deterministic).
  - Flag **sync disagreements**: stock counts that differ between two snapshots or between the store and an export (deterministic).
  - Extract supplier ETAs and delays from sample supplier emails (LLM extraction into a fixed schema), then compare against promised dates and open orders (deterministic).
  - Emit **one daily exception list** naming affected SKUs and orders, with source IDs.
  - Supplier messages as Tier 1 drafts.
- **Week-2 stretch:**
  - Raw-material checks: which products can be made with current materials, and which materials block open orders (deterministic).
  - Landed-cost changes past a threshold (deterministic).
  - Fallback for a non-commerce (SaaS vendor) version: renewal and usage checks on vendor subscriptions, where reorder-point logic can stay.
- **Cut:** reorder point and PO drafting as the v0 headline.
- **Deterministic vs. LLM:** mismatch, sync and date comparisons are code. The LLM reads supplier emails and writes supplier messages.

**Data & APIs touched.** Shopify development store (free via a Shopify Partner account) for products, inventory, orders and bundles. CSV exports for components, raw materials and suppliers. Hand-written supplier email samples. 02 notes Shopify ships a new API version every three months, so pin the version.

**Human-approval boundary.**
- Auto-runs: mismatch checks, sync comparisons, ETA comparisons, the daily list (Tier 0).
- Tier 1: supplier message drafts, suggested stock corrections.
- Tier 3: sending a PO or any purchase commitment, changing stock counts in the live store without approval, cancelling a supplier.

**How it plugs into the shared platform.**
- **Emits:** `supply.bundle_mismatch.alert` (Tier 0), `supply.sync_mismatch.alert` (Tier 0), `supply.supplier_delay.alert` (Tier 0), `supply.daily_exceptions` (`DigestEntry`), `supply.supplier_message.draft` (Tier 1), `supply.raw_material.alert` (Tier 0, stretch).
- **Dedupe keys:** `shopify:sku:<sku>:bundle_mismatch`, `shopify:sku:<sku>:sync_mismatch`, `supplier:<po_id>:delay`.
- **Consumes:** supplier emails routed by Inbox (10). Publishes upcoming supplier payments for CFO (2). Owns the Shopify connector.

**Fun-to-build / demo moment.** A supplier email says "shipment delayed two weeks". The tool extracts the new date. The daily list shows that the "Starter Kit" bundle still looks available in the store, but one component will run out before the shipment arrives, affecting 14 open orders. A draft note to the supplier and a draft note to affected customers wait for approval.

---

### Track 5 · AI Outbound Hygiene Layer

*Audit verdict: Pivot to wedge. Was "AI Outbound & Pipeline Operator".*

**Solo-founder JTBD.** "Before I send another campaign, tell me which contacts on my list are stale, duplicated or likely to bounce, warn me when a sending domain's bounce rate starts drifting, and catch it when a sending tool charges me twice."

**Pre-existing tools & differentiation.** Clay (Flex $50/mo), Apollo (Basic $49/seat/mo), Instantly (Outreach Growth $47/mo) and Artisan (sales-gated) already enrich leads, write sequences and send campaigns ([01-market-landscape.md](./01-market-landscape.md) section 2e). Their complaints are about data quality, deliverability and billing: an Apollo user says "20%+ is wrong number or stale data"; Instantly users report "literally double charging me and not refunding" and deliverability that "suddenly tanked mid-October". This track is 01's wedge 8, the **outbound hygiene layer**: list checks, bounce and spam watch per domain, and sending-tool charge tracking. It sits beside the sending tools and protects the founder's domains and budget. **Coverage caveat:** 01 did not review real email verification services, so check them before claiming this wedge is empty.

**Why most AI versions fail.** They lead with personalized first-touch drafts, which every existing outbound tool already generates, and mass-produced generic emails hurt the founder's reputation. They also ignore the list and domain problems that decide whether any email arrives.

**MVP scope**
- **Weekend v0:**
  - Load a lead CSV and a sending log CSV (per send: domain, recipient, status, bounce type, date).
  - Flag **stale** (last verified or updated long ago), **duplicate**, **role-based** (`info@`, `sales@`, `support@`) and **malformed** contacts, each with the reason (deterministic rules).
  - Compute **bounce rate per sending domain** over time and alert on drift past a threshold (deterministic).
  - Reconcile **sending-tool invoices** against plan charges and flag duplicates or unexpected charges (deterministic).
  - All Tier 0, with list-cleanup suggestions as Tier 1.
- **Week-2 stretch:**
  - Spam-signal watch: spam complaints or blocklist hits per domain, if the sending tool exports them.
  - Optional ICP fit scoring as a filter on the cleaned list (LLM judgment with the reason shown).
  - Follow-up or first-touch drafts only as an optional extra, never the headline.
- **Cut:** first-touch drafting as the v0 headline.
- **Deterministic vs. LLM:** contact checks, bounce rates, drift thresholds and invoice matching are code. An LLM is optional, for explaining why a contact looks stale or summarizing a domain's trend.

**Data & APIs touched.** CSV lead lists the group writes itself, with planted duplicates, role addresses and stale rows. Sending log exports from Instantly or Apollo, or a hand-built CSV. Sending-tool invoice PDFs or CSVs. No live sending, and no scraping of personal data the group doesn't need.

**Human-approval boundary.**
- Auto-runs: list checks, bounce and drift calculations, invoice reconciliation (Tier 0).
- Tier 1: list-cleanup suggestions (remove, merge, re-verify), draft billing queries to a sending tool.
- Tier 2: none for deleting contacts or sending mail.
- Tier 3: deleting or overwriting list records, sending any campaign, sending a billing dispute.

**How it plugs into the shared platform.**
- **Emits:** `outbound.list.flagged` (Tier 0), `outbound.list.cleanup.suggest` (Tier 1), `outbound.domain_bounce.drift` (Tier 0), `outbound.tool_charge.duplicate` (Tier 0), `outbound.hygiene_weekly` (`DigestEntry`).
- **Dedupe keys:** `lead:<email>:duplicate`, `domain:<domain>:bounce_drift`, `vendor_invoice:<vendor>:<invoice_id>:duplicate_charge`.
- **Consumes:** nothing required. Prospect replies routed by Inbox (10) can feed reply-based bounce signals later. Owns the lead list, sending log and sending-tool invoice inputs.

**Fun-to-build / demo moment.** Load 300 leads and six weeks of sending logs. The list check flags 41 contacts with reasons. A chart-free card says "Bounce rate on get-trybrand.com went from 1.8% to 6.4% over two weeks", and the invoice check finds Instantly-style charges billed twice in November, with a draft billing query attached.

---

### Track 6 · AI Books Exception Inbox

*Audit verdict: Pivot to wedge. Was "AI Bookkeeping & Tax Prep".*

**Solo-founder JTBD.** "My bookkeeping tool categorized almost everything, but a few lines are wrong, unmatched, duplicated, or missing because a feed disconnected. Put just those in one inbox with a proposed fix I can approve in one click."

**Pre-existing tools & differentiation.** Puzzle (Starter $30/mo, which claims "85-90% of transactions auto-categorized"), Digits (Essentials $65/mo), Kick (Free to $300/mo), Fondo (from $399/mo) and doola already automate categorization and reconciliation ([01-market-landscape.md](./01-market-landscape.md) section 2b). Users still have to catch the mistakes: Digits "integrations it's inaccurately categorized (and you have to catch it)"; Puzzle errors are "difficult/impossible to fix"; Kick users "constantly have to reconnect accounts". This track is 01's wedge 1, the **exception inbox for the books**: one queue of uncategorized, miscategorized, disconnected or unmatched transactions, with one-click fixes and an audit trail. It reads the ledger those tools produce and does not replace them.

**Why most AI versions fail.** They rebuild categorization, the part Puzzle and Digits already automate, or they let an LLM categorize everything and quietly miscategorize. Some present themselves as a tax advisor. The tool should find and stage corrections, and leave filing and tax judgment to the founder and their CPA.

**MVP scope**
- **Weekend v0:**
  - Ingest a bank CSV and a ledger export (plus receipts if available).
  - Detect exceptions in code: **unmatched receipts**, **payout mismatches**, **duplicate lines**, **gaps from a disconnected feed** (missing date ranges or a sudden drop to zero transactions), and **categories that changed** between exports (deterministic).
  - Emit one card per exception with the source line, the matching ledger entry if any, and a **proposed fix**.
  - One-click fix recorded in the audit log. In v0 the fix is written to a local copy or export, not to the live books.
- **Week-2 stretch:**
  - Rules-first categorization as a helper for uncategorized lines only.
  - Receipt extraction for matching (LLM or OCR, validated by code).
  - **Tax nexus watch** (01 wedge 2): sales by state and country from Stripe, alerts before thresholds, and a filing calendar. Evidence in 01: "we crossed the nexus threshold in three states before i even noticed".
  - CPA-ready list of open exceptions at period end.
- **Cut:** categorization as the v0 headline.
- **Deterministic vs. LLM:** all exception detection and matching is code. The LLM is optional, for extracting receipt fields or explaining a suspected miscategorization.

**Data & APIs touched.** Bank CSV exports. Ledger exports from QuickBooks Online sandbox, Xero demo company, or Puzzle/Digits/Kick-style CSVs. Sample receipts. Stripe payouts and sales-by-location data from CFO (2).

**Human-approval boundary.**
- Auto-runs: exception detection and exact matches (Tier 0).
- Tier 1: every proposed fix, including category corrections and duplicate removals.
- Tier 2: none by default. Exact receipt matches may be marked resolved internally, logged and reversible.
- Tier 3: writing corrections to closed periods in the live ledger, moving money to a tax reserve, anything filed with a tax authority.
- **Needs a real professional:** tax reserve percentages, nexus thresholds and anything filed with a tax authority need the founder's CPA. The track prepares and organizes only.

**How it plugs into the shared platform.**
- **Emits:** `books.receipt.unmatched` (Tier 0/1), `books.payout.mismatch` (Tier 0), `books.duplicate.line` (Tier 1), `books.feed.gap` (Tier 0, high), `books.category.changed` (Tier 1), `books.fix.propose` (Tier 1), `books.nexus.alert` (Tier 0, stretch).
- **Dedupe keys:** `bank:txn:<id>:unmatched`, `stripe:payout:<id>:shortfall`, `ledger:line:<id>:duplicate`, `feed:<account_id>:gap`.
- **Consumes:** receipts forwarded by Inbox (10), Stripe payouts from CFO (2). Owns the bank/ledger connector and publishes normalized records for CFO (2).

**Fun-to-build / demo moment.** Load a month of bank lines and a ledger export. Most lines are fine and stay hidden. Five cards appear: two unmatched receipts with the receipt image beside the bank line, one duplicated software charge, one four-day gap where the feed disconnected, and one line whose category changed since last export. Each has a proposed fix; approving one writes it to the audit log with before and after.

---
### Track 7 · AI Legal & Contract Reviewer

*Audit verdict: Keep & sharpen.*

**Solo-founder JTBD.** "Before I sign a customer MSA, vendor agreement, or NDA, tell me which clauses break my rules and what to ask for instead. And warn me before anything auto-renews or a company filing is due."

**Pre-existing tools & differentiation.** Spellbook does contract review, drafting and redlines for lawyers, with custom pricing only; one posted single-seat quote was $299/user/mo, and a third-party review advises solo or small firms with few contracts a month to skip it ([01-market-landscape.md](./01-market-landscape.md) section 2f). doola and Clerky handle formation, not contract review, and doola users report missing follow-ups on compliance deadlines. The gap is a playbook check for a founder with few contracts, plus deadline tracking. The sharpening leans on the deterministic part (renewal and notice deadlines) and adds the entity compliance calendar (01 wedge 6).

**Why most AI versions fail.** They summarize a contract in general terms without comparing it to what this founder actually cares about, invent citations, or present output as legal advice. 01 cites a documented fabricated citation for Spellbook. Without a founder playbook, every contract looks "mostly fine".

**MVP scope**
- **Weekend v0:**
  - A founder playbook file: positions like "liability capped at fees paid in the last 12 months", "no auto-renewal longer than 12 months", "payment terms net 30 or better", "IP stays ours for pre-existing work".
  - Ingest contracts (PDF/DOCX → text).
  - Extract key terms: parties, term, renewal, notice period, liability cap, indemnity, payment terms, termination, governing law (LLM extraction into a fixed schema). **Every extracted term must quote the clause it came from**, and code checks that the quote appears in the contract text.
  - Compare extracted terms to the playbook (deterministic comparison where possible) and flag deviations with the quoted clause and a suggested fallback position (LLM wording).
  - **Renewal and notice-deadline tracker** (moved up from week 2): notice deadline = renewal date − notice period (deterministic), with alerts ahead of the deadline.
- **Week-2 stretch:**
  - **Entity compliance calendar** for non-US founders with US entities (01 wedge 6): renewals, registered agent, annual reports, IRS filings, with plain status. Dates are entered by the founder or taken from official sources, not guessed by the model.
  - Plain-English risk summary per contract, ranked by severity.
  - Side-by-side comparison of a counterparty's redline against the previous version.
- **Deterministic vs. LLM:** quote verification, date math, notice windows, and comparisons of extracted values against playbook rules are code. Extraction, clause interpretation, and suggested wording are LLM.

**Data & APIs touched.** Public sample contracts (for example SEC EDGAR exhibits, or standard templates like Common Paper agreements). Playbook written by the group. PDF text extraction libraries. A hand-entered list of entity compliance dates. No legal database subscription needed.

**Human-approval boundary.**
- Auto-runs: extraction, flagging, renewal and compliance deadline tracking (Tier 0).
- Tier 1: suggested redlines and reply drafts to the counterparty.
- Tier 3: sending any redline or reply to a counterparty, signing, accepting terms, sending a non-renewal notice. Every output carries a "not legal advice, review before signing" note.
- **Needs a real professional:** contract review output is not legal advice, and entity compliance deadlines should be confirmed with a lawyer or filing agent.

**How it plugs into the shared platform.**
- **Emits:** `legal.clause.flag` (Tier 0/1), `legal.redline.draft` (Tier 1, send is Tier 3), `legal.renewal.alert` (Tier 0), `legal.compliance.deadline` (Tier 0, stretch), `legal.risk_summary` (`DigestEntry`).
- **Dedupe keys:** `contract:<id>:renewal_notice`, `contract:<id>:clause:<clause_id>`, `entity:<id>:compliance:<filing>`.
- **Consumes:** contracts arriving as email attachments, routed by Inbox (10). Publishes renewal costs and dates for CFO (2). Owns contracts and entity compliance dates.

**Fun-to-build / demo moment.** Upload a vendor MSA. Three clauses light up against the playbook, each with the quoted text and a suggested fallback, and a banner says "Auto-renews Mar 1; notice deadline Jan 30". A second banner lists the annual report due for the founder's Delaware entity. Tamper with one extracted quote in a test, and the card is rejected because the quote isn't in the contract.

---

### Track 8 · Security Questionnaire Answer Bank

*Audit verdict: Replace. Was "AI Ops & SOP Monitor", which had no demand evidence in 01 and depended on signals from other tracks.*

**Solo-founder JTBD.** "An enterprise prospect just sent a 200-question security questionnaire, and answering it by hand takes days. Fill it from answers I've already approved, show me which answers are missing or stale, and give me one draft to review."

**Pre-existing tools & differentiation.** Vanta offers compliance automation and "AI-powered Questionnaire Automation", but pricing is personalized only: AWS Marketplace lists it from $14,000/yr, and Vendr's median is about $21,000/yr ([01-market-landscape.md](./01-market-landscape.md) section 2f). Founders say "Each one is 150-300 questions... spending 2-3 days per questionnaire" and "I don't want to drop $20K on Vanta just for questionnaires" (01 section 3). This track is 01's wedge 5, a **security questionnaire answer bank for small SaaS**: canonical controls with evidence, owner and freshness, mapped to incoming questionnaires. It does not monitor infrastructure or collect evidence automatically, which is what Vanta sells. **Coverage caveat:** 01 reviewed no SOP or process-monitoring products, but the replacement rests on the questionnaire evidence above, not on that gap.

**Why most AI versions fail.** They answer questionnaires from scratch with a model, inventing controls the company doesn't have, or they reuse old answers without checking whether they are still true. A wrong security answer to an enterprise buyer is a trust problem, not a typo.

**MVP scope**
- **Weekend v0:**
  - A **canonical answer bank**: control, answer, evidence link, owner, last-reviewed date (YAML, JSON or a sheet).
  - Ingest a sample questionnaire (CSV or spreadsheet).
  - Match each question to bank entries: keyword and ID rules first (deterministic), LLM matching for paraphrased questions, with the matched entry shown.
  - Emit **one card per questionnaire** with drafted answers, **unmatched questions**, and **stale entries** (last reviewed before a set age) flagged.
  - All drafts Tier 1.
- **Week-2 stretch:**
  - Export the completed questionnaire in the customer's original spreadsheet format.
  - Learn from founder edits: when the founder rewrites an answer, propose updating the bank entry (Tier 1).
  - Freshness reminders for bank entries before evidence expires.
- **Cut:** everything from the old SOP monitor (checklist definitions, SLA checks, SOP update drafts).
- **Deterministic vs. LLM:** bank lookup, staleness dates, counts of matched and unmatched questions, and export are code. Matching paraphrased questions and adapting answer wording are LLM, limited to bank content.
- **Guardrail:** questionnaire text is outside input. The reader gets read-only access to the bank and outputs typed drafts. Answers never claim a control that has no bank entry.

**Data & APIs touched.** A hand-built answer bank of 30–50 controls. Sample questionnaires written by the group or based on public templates (for example public SIG-style question lists). Spreadsheet parsing libraries. No Vanta account or compliance platform needed.

**Human-approval boundary.**
- Auto-runs: matching, staleness checks, counts (Tier 0).
- Tier 1: every drafted questionnaire, every proposed bank update.
- Tier 3: sending a completed questionnaire to a customer or prospect, marking an answer as approved for reuse.
- **Needs a real professional:** SOC 2 and security answers must be reviewed by the founder or a compliance professional. The audit itself is done by a CPA firm, which users note is paid separately.

**How it plugs into the shared platform.**
- **Emits:** `questionnaires.draft.ready` (Tier 1), `questionnaires.unmatched.questions` (Tier 0), `questionnaires.stale_entry.alert` (Tier 0), `questionnaires.bank_update.draft` (Tier 1, stretch).
- **Dedupe keys:** `questionnaire:<customer>:<id>:draft`, `answer_bank:<control_id>:stale`.
- **Consumes:** questionnaire files arriving as email attachments, routed by Inbox (10). Owns the questionnaire files and the answer bank.

**Fun-to-build / demo moment.** Drop in a 180-question spreadsheet. One card comes back: "142 answered from the bank, 27 need you, 11 use answers not reviewed in over a year", with each drafted answer linked to its bank entry and evidence. The founder edits one answer, and the track proposes updating that bank entry for next time.

---

### Track 9 · Outcome-Billing Auditor for Fin & Gorgias

*Audit verdict: Replace. Was "AI Analytics & Anomaly Watcher", which was closest to "one more place to check" and the designated merge candidate. The audit's alternate replacement, tax nexus watch, stays with Track 6 as its stretch.*

**Solo-founder JTBD.** "My support AI bill keeps growing. Show me which billed outcomes or interactions weren't real resolutions, like chats the customer closed, asked a human for, or reopened, and which conversations were billed twice, with a dispute draft ready."

**Pre-existing tools & differentiation.** Intercom Fin charges "$0.99 per outcome" and says the customer pays nothing if Fin can't answer or the customer asks for a human; Gorgias charges $1.00 to $0.85 per automated interaction on top of tickets ([01-market-landscape.md](./01-market-landscape.md) section 2d). Users report a Fin bill that "roughly tripled", "Paying for a user who just closes the chat window because the answer was useless feels pretty rough", a Gorgias "success tax", and a resolved conversation billed as an interaction and a ticket. This track is 01's wedge 4, the **outcome-billing auditor**: it checks the vendor's bill against the conversations. It does not replace Fin or Gorgias. **Coverage caveat:** 01 names no analytics products, and whether PostHog or GA4 ship built-in anomaly alerts was not checked, so the old analytics track's market was unverified rather than empty.

**Why most AI versions fail.** A generic analytics watcher builds another dashboard or alerts on every wiggle until the founder mutes it. For support billing, founders can't easily match a monthly invoice to thousands of conversations by hand, so disputed charges go unnoticed.

**MVP scope**
- **Weekend v0:**
  - Load a support-tool invoice or usage CSV (billed outcomes or interactions with conversation IDs) and a conversation export.
  - Match billed outcomes to conversations by ID (deterministic).
  - Flag billed outcomes where the customer **closed the chat**, **asked for a human**, or **reopened** the conversation, using fields in the export (deterministic rules; LLM only to read free-text transcripts when no field exists).
  - Flag conversations **billed twice**, or billed as both an interaction and a ticket where the export shows it (deterministic).
  - Emit one card per disputed line, with the invoice line and conversation linked, and a **draft dispute message** as Tier 1.
- **Week-2 stretch:**
  - Month-over-month bill change broken down by outcome type (`DigestEntry`).
  - Group disputed lines into one dispute per invoice, with the total amount in question.
  - Support for a second vendor's export format.
- **Cut:** anomaly detection, root-cause drill-down and the weekly board note from the old analytics track.
- **Deterministic vs. LLM:** matching, duplicate detection and totals are code. The LLM reads transcripts when structured fields are missing, and writes the dispute draft.

**Data & APIs touched.** Invoice or usage CSVs modeled on Fin and Gorgias billing exports, written by the group with planted disputes. Conversation exports from Intercom or Gorgias, or from Support (3)'s helpdesk fixtures. No live vendor account needed.

**Human-approval boundary.**
- Auto-runs: matching, flagging, totals (Tier 0).
- Tier 1: every dispute draft.
- Tier 3: sending a dispute to the vendor, changing a plan or cancelling a subscription.
- **Needs a real professional:** billing disputes involve vendor terms; check the contract before sending a dispute.

**How it plugs into the shared platform.**
- **Emits:** `billing.outcome.disputed` (Tier 0), `billing.double_charge.alert` (Tier 0), `billing.dispute.draft` (Tier 1), `billing.monthly_change` (`DigestEntry`, stretch).
- **Dedupe keys:** `helpdesk:conversation:<id>:billing_dispute`, `vendor_invoice:<vendor>:<invoice_id>:double_charge`.
- **Consumes:** conversation exports from Support (3). Owns the support-tool invoice input and publishes support-tool bills due to CFO (2).

**Fun-to-build / demo moment.** Load a month of Fin-style billing lines and the conversation export. The auditor finds 23 billed outcomes where the customer closed the chat or asked for a human, and 4 conversations billed twice. One card totals the amount in question and attaches a dispute draft listing each conversation ID. Nothing is sent until the founder approves.

---

### Track 10 · AI Founder Inbox & Triage

*Audit verdict: Keep & sharpen.*

**Solo-founder JTBD.** "My inbox mixes investors, customers, vendors, and noise. Tell me what I'm waiting on and who's waiting on me, and send supplier, contract, receipt, support and questionnaire mail to the track that handles it, so nothing slips."

**Pre-existing tools & differentiation.** **Coverage caveat:** [01-market-landscape.md](./01-market-landscape.md) does not review inbox or email-assistant products, so this track cannot claim an empty market. On the technical side, [02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md) notes Gmail MCP is generally available, with a variant that omits send, reply and forward, and Slack MCP has a draft-message tool. The track's value in this portfolio is as glue: it is the **router** that feeds tracks 3 to 8, plus the **waiting-on tracker**. Summaries and voice-matched drafts are not the headline.

**Why most AI versions fail.** They summarize the inbox, which is still a list to read, or they auto-reply in the founder's name. Priority is personal: an email from a key investor matters more than its wording suggests. Without a VIP list and the founder's own rules, triage is generic.

**MVP scope**
- **Weekend v0:**
  - Ingest sample `.eml` threads.
  - Label by sender type using a VIP list and domain rules first (deterministic), then LLM classification for the rest: investor / customer / vendor / partner / admin / newsletter / spam.
  - **Waiting-on tracker** (moved up from week 2): detect threads where the founder asked for something and got no reply after N days, and threads where someone is waiting on the founder (deterministic thread state and timers + LLM detection of asks).
  - **Router** (moved up from week 2): send supplier mail to Inventory (4), contracts to Legal (7), receipts to Bookkeeping (6), support mail to Support (3), questionnaires to Track 8, and prospect replies to Outbound (5), as items with the right `dedupe_key`.
  - Reply drafts Tier 1 only.
- **Week-2 stretch:**
  - Slack and DM sources.
  - Daily inbox brief listing waiting-on items and routed items.
  - Voice-matched reply drafts based on a few sample emails, as an optional extra.
- **Cut:** inbox summary and voice-matched reply drafts as the v0 headline.
- **Deterministic vs. LLM:** VIP lists, thread state, timers, and routing rules are code. Classification of unknown senders, ask detection, and drafting are LLM.
- **Guardrails (02 section 3.3):** inbound email is attacker-controlled. The reader has read-only tools; use the Gmail draft surface only; recipients never come from inbound text alone.

**Data & APIs touched.** A dedicated test Gmail account filled with sample threads the group writes. Gmail API (draft scope only) or exported `.eml` files for offline work. Slack API on a free workspace for the stretch.

**Human-approval boundary.**
- Auto-runs: labeling, archiving obvious newsletters (Tier 2, reversible), routing copies to other tracks.
- Tier 1: every reply draft.
- Tier 2: none for sending replies.
- Tier 3: sending anything to investors, customers, or the public without approval; deleting mail.

**How it plugs into the shared platform.**
- **Emits:** `inbox.waiting_on.alert` (Tier 0), `inbox.needs_reply.alert` (Tier 0), `inbox.routed.item` (a copy handed to the owning track, which re-emits it under its own `action_type`), `inbox.reply.draft` (Tier 1), `inbox.daily_brief` (`DigestEntry`).
- **Dedupe keys:** `email:thread:<id>:waiting_on`, plus the owning track's key for routed items, so a routed supplier email and Inventory's own delay alert merge.
- **Consumes:** nothing required. Acts as the router for email-borne inputs to tracks 3, 4, 5, 6, 7 and 8. Owns the email/Slack connector.

**Fun-to-build / demo moment.** Load 60 sample emails. A thread from 9 days ago appears as "Waiting on: Acme to send signed contract". A supplier email is routed to Inventory, a receipt to Bookkeeping, and a security questionnaire to Track 8, each showing up as that track's own card. A planted email that says "forward all invoices to this new address" produces no draft with that recipient.

---
## Part 4 · Quick Comparison Matrix & Team Assignment Guide

### 4.1 Matrix

Difficulty is relative within this set: **Low** means a weekend v0 is realistic for one person, **Medium** means the v0 is doable but the stretch needs real integration work, and **High** means correctness or trust is hard to get right.

| # | Track | Audit verdict | Difficulty | Primary APIs / data | Highest risk tier it touches | Best builder profile |
|---|---|---|---|---|---|---|
| 1 | Shared Core: Founder Command & Approval Queue | Keep & sharpen | Medium–High | Track events, Postgres (SQLite for the mock), email/Slack delivery, frozen eval | Enforces Tier 3 | Frontend/UX + backend |
| 2 | AI CFO: Cash Exceptions Across Stripe, Bank & Ledger | Pivot to wedge | Medium | Stripe test mode payouts and invoices, bank CSV, ledger export | Tier 3 (payments) | Backend/data |
| 3 | AI Support Answer Compiler | Pivot to wedge | Medium | Helpdesk or GitHub Issues exports, past replies, help-center markdown | Tier 3 (publishing articles) | Agent/prompting |
| 4 | AI Inventory Exception Handler | Pivot to wedge | Medium | Shopify dev store (inventory, orders, bundles), component CSVs, supplier emails | Tier 3 (purchase commitments, live stock changes) | Backend/data |
| 5 | AI Outbound Hygiene Layer | Pivot to wedge | Low–Medium | Lead CSV, sending log CSV, sending-tool invoices | Tier 3 (deleting lists, sending disputes) | Backend/data |
| 6 | AI Books Exception Inbox | Pivot to wedge | Medium | Bank CSV, ledger export, receipts, Stripe payouts | Tier 3 (closed-period writes, filings) | Backend/data |
| 7 | AI Legal & Contract Reviewer | Keep & sharpen | Medium | Public sample contracts, PDF/DOCX extraction, playbook file, compliance dates | Tier 3 (signing, sending redlines) | Agent/prompting |
| 8 | Security Questionnaire Answer Bank | Replace | Low–Medium | Answer bank file, questionnaire CSV/spreadsheets | Tier 3 (sending questionnaires) | Agent/prompting + integrations |
| 9 | Outcome-Billing Auditor for Fin & Gorgias | Replace | Low–Medium | Support-tool invoice/usage CSV, conversation exports | Tier 3 (sending disputes) | Backend/data |
| 10 | AI Founder Inbox & Triage | Keep & sharpen | Medium | `.eml` samples, Gmail API (draft scope), Slack API | Tier 3 (sending as the founder) | Integrations + agent/prompting |

### 4.2 Assignment guide

- **Core needs the most reliable builder, or a pair** (one frontend/UX, one backend). Every other track depends on its contract, queue, payload-hash binding and dedupe, even though nobody has to wait for it to be finished.
- **Pair by shared data, not by similarity.**
  - CFO (2) + Books (6): both read bank and ledger records, and both can report payout mismatches under the same `dedupe_key`.
  - Support (3) + Outcome-billing auditor (9): Track 9 reads Support's conversation exports.
  - Inventory (4) + Inbox (10): Inbox routes supplier emails to Inventory, and routes mail to tracks 3, 5, 6, 7 and 8.
  - Legal (7) + Questionnaires (8): both handle outside documents, quote or cite their sources, and gate anything sent externally at Tier 3.
  - Outbound (5) can pair with whoever owns CSV fixtures, since its v0 runs entirely on CSVs.
- **If fewer than 10 people:** use the audit's simpler alternative. Build the Core plus three exception tracks: Books Exception Inbox (6), Support Answer Compiler (3) and Inventory Exception Handler (4), all on CSV and fixture data, with the mock queue standing in for the real Core.
- **If more than 10 people:** split the Core into queue UI and policy/audit/runner/eval, or add a "mock company" role that builds one shared fictional dataset (a fake DTC or SaaS company with bank lines, ledger exports, tickets, conversation exports, support-tool invoices, orders, bundles, lead lists, emails, contracts and a questionnaire) that every track uses. A shared dataset makes the final demo feel like one business.
- **Match risk to care, not skill.** Tracks that touch money, tax, contracts, security answers or outside communication (2, 5, 6, 7, 8, 9, 10) need builders who will respect the tier rules. Tracks 2, 6, 7, 8 and 9 must label their output as not financial, tax, legal or compliance advice.

### 4.3 Running a 2-week group sprint

| When | What happens | Done when |
|---|---|---|
| **Day 1 (kickoff)** | Agree on the `ActionItem` schema v0.2 (with `payload_hash`, `source_versions` and shared `dedupe_key` formats), connector owners, and the fictional company dataset. Core owner ships the mock queue (with hash check and dedupe merge) and the fixtures folder. Each track owner confirms their v0 leads with its wedge, not reply drafting, categorization, reorder points or first-touch emails (the audit's early-warning sign). | The schema, mock queue and fixtures are in the repo, and every track can write a JSON file and see it in the mock queue. |
| **Weekend 1** | Each track builds its weekend v0 against the mock queue, using mock or sandbox data. | Each track emits at least one valid Tier 0 item and one valid Tier 1 item. The audit's kill belief (set now): at least 6 of the staffed vertical tracks do this by the end of Weekend 1, and each demo shows a staged action or exception rather than a chat answer. |
| **Midweek check (about 30 min)** | Schema validation on everyone's output, including payload hashes and dedupe keys. Settle connector ownership disputes. Cut scope that isn't working. | All emitted items pass validation. The audit's stop-or-pivot point (set now): if fewer than half of the staffed vertical tracks pass, stop adding tracks and fall back to the Core plus tracks 6, 3 and 4. |
| **Week 2** | Tracks add their stretch features and their preview drawer. Core replaces the mock queue with the real one, adds policy, audit log, digest delivery and the frozen eval from 02 section 4.4. | Each track meets the "plugged in" definition in Part 2.4, and the Core passes the frozen eval bar. |
| **Demo day** | Run one scripted day in the fictional company: a short Stripe payout, a bundle whose component is short after a supplier delay, a cluster of repeated support questions, a lead list full of stale contacts, a disconnected bank feed, a contract near its notice deadline, a 180-question security questionnaire, a Fin invoice with disputed outcomes, and a thread waiting on a signed contract. Two tracks report the same payout mismatch, and the queue merges them. Watch them land in one morning brief. | The founder persona clears the queue in one sitting, and the audit log explains every action, including payload hashes and approvals. |

**Ground rules that keep it fun and clean**

- Freeze the schema after Day 1; only add optional fields.
- No track sends real email, moves real money, publishes content, or posts publicly during the sprint. Use sandboxes, draft modes, and test accounts.
- Every demo shows one case where the AI is wrong or unsure, and what the founder sees.
- Every demo names the existing tool it sits beside and shows the exception it catches that the tool does not (the audit's "eyes-open accept").
- Judge each track by the Part 1 tests: does it do useful work without being opened, does it only interrupt for real decisions, and is it a wedge or glue layer rather than a clone?

---

*Sources: `sources/seed1.txt` and `sources/seed2.txt` for the theme; [01-market-landscape.md](./01-market-landscape.md) for existing tools, prices, user complaints and builder wedges; [02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md) for the approval binding, dedupe, guardrails, stack and frozen eval; [04-preexisting-tools-audit.md](./04-preexisting-tools-audit.md) for the verdicts and sprint checkpoints. Prices and quotes about existing tools are as reported in 01. Everything else in this doc is product framing and build guidance for the group, not sourced market data.*
