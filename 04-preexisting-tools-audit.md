Checklist: PASS (opened `01-market-landscape.md` 2026-12-28 13:25:02 +0800, `02-ai-patterns-and-stack.md` 2026-12-28 13:24:04 +0800, `03-feature-tracks-for-builders.md` 2026-12-28 13:14:29 +0800, all read in full; 10/10 tracks judged by name: 1 Shared Core, 2 AI CFO & Cashflow Copilot, 3 AI Support Lead, 4 AI Supply Chain & Vendor Ops, 5 AI Outbound & Pipeline Operator, 6 AI Bookkeeping & Tax Prep, 7 AI Legal & Contract Reviewer, 8 AI Ops & SOP Monitor, 9 AI Analytics & Anomaly Watcher, 10 AI Founder Inbox & Triage; zero em dashes; every figure is quoted from 01 or 02 with its label, and every threshold set in this audit is marked "set now"; professional flag included for money, tax, accounting, legal and compliance tracks)

# 04 · Pre-existing Tools Audit of the 10 Builder Tracks

> **Lane:** Pressure test. Written by Satan | Devil's Advocate for Beboy, to hand to Bon for the `03` update.
> **Date:** 2026-12-28 (Manila).
> **Inputs:** `01-market-landscape.md` (Bori, market map), `02-ai-patterns-and-stack.md` (Botiful, tech map), `03-feature-tracks-for-builders.md` (Bon, written before 01 and 02 landed).
> **Question:** do the 10 tracks account for AI tools that already exist, or will 8 to 10 friends building for fun end up building worse clones or chat wrappers?

**Evidence labels** are kept as in the source files: **[Vendor]** or **[V]** is the company's own claim, **[User]** is independent user feedback, **[3P]** or **[T]** is a third-party or independent source, **[Old]** is dated before 2025. Anything this audit proposes (thresholds, dates, sample sizes) is marked **set now**.

---

## Verdict summary

| # | Track (exact title from 03) | Verdict | Existing tools that already cover the core | Exact wedge or replacement |
|---|---|---|---|---|
| 1 | Shared Core: Founder Command & Approval Queue | **Keep & sharpen** | No cross-tool queue in 01. Each vendor ships its own approval gate (Stripe MCP, Intercom MCP, Zendesk MCP, per 02) | The layer that joins exceptions across tools, plus the eval harness |
| 2 | AI CFO & Cashflow Copilot | **Pivot to wedge** | Puzzle, Digits, Fondo, Kick (books and close); no dedicated cash-forecast product reviewed in 01 | Cash exceptions across Stripe, bank and ledger: payout shortfalls, bills the balance can't cover, overdue invoices |
| 3 | AI Support Lead | **Pivot to wedge** | Intercom Fin ($0.99 per outcome), Gorgias ($40/mo to $1,430/mo), Decagon (sales-gated) | Support answer compiler: repeated questions become help-article drafts and product-fix cards |
| 4 | AI Supply Chain & Vendor Ops | **Pivot to wedge** | Prediko (from $49/mo, 4.9 stars from 271 reviews), Flieber (G2 from $299/mo), Didero (enterprise) | Inventory exception handler: bundles, raw materials, sync errors, supplier delays |
| 5 | AI Outbound & Pipeline Operator | **Pivot to wedge** | Clay (Flex $50/mo), Apollo (Basic $49/seat/mo), Instantly (Growth $47/mo), Artisan (sales-gated) | Outbound hygiene layer: list verification, bounce and spam watch per domain, sending-tool charge tracking |
| 6 | AI Bookkeeping & Tax Prep | **Pivot to wedge** | Puzzle (Starter $30/mo), Digits (Essentials $65/mo), Kick (Free to $300/mo), Fondo (from $399/mo) | Exception inbox for the books; tax nexus watch as the stretch |
| 7 | AI Legal & Contract Reviewer | **Keep & sharpen** | Spellbook (custom quote; one posted seat $299/mo [3P]), doola (formation, not contracts) | Playbook check plus renewal and notice-deadline tracker; add the entity compliance calendar |
| 8 | AI Ops & SOP Monitor | **Replace** | None in 01, but no evidence of demand either, and it depends on 5 other tracks' signals | Security questionnaire answer bank for small SaaS |
| 9 | AI Analytics & Anomaly Watcher | **Replace** | None named in 01; PostHog and GA4 are its own data sources in 03, and their built-in alerts were not checked in this pass | Outcome-billing auditor for Fin and Gorgias invoices (or tax nexus watch if Track 6 takes it) |
| 10 | AI Founder Inbox & Triage | **Keep & sharpen** | Not reviewed in 01 (gap); Gmail MCP is GA with a draft tool (02) | Waiting-on tracker plus the router that feeds tracks 3 to 7 |

**Count:** 3 Keep & sharpen (1, 7, 10), 5 Pivot to wedge (2, 3, 4, 5, 6), 2 Replace (8, 9).

---

## Track-by-track audit

### Track 1 · Shared Core: Founder Command & Approval Queue

**Pre-existing tools and what they cover.**
- 01 reviews 15 products, and every one of them is single-function: books, inventory, support, outbound, formation, contracts, compliance. None is a queue that joins exceptions across those tools.
- 02 shows vendors adding their own approval steps: Stripe MCP asks for human confirmation in the Dashboard for refunds and money movement, and the approval expires after 24 hours [V]; Intercom MCP "cannot send replies customers see" and its Operator proposals need approval; Zendesk MCP asks for human confirmation before changes. These gates live inside each vendor, not across them.

**Where they break for solo founders.**
- 01 section 3: "tools add dashboards rather than removing coordination", and a founder near $1M ARR reports being "alone in marketing. All of this takes around 18 hours per day" [User].
- 01 section 4, cross-cutting lesson: "build the review and exception layer rather than another autonomous agent."
- 02: vendor MCP annotations such as `readOnlyHint` are untrusted unless the server is trusted, and a lost `tools/call` response may hide a tool that already ran. So the Core cannot rely on vendor gates.

**Verdict: Keep & sharpen.** This is the one track that sits in the gap the evidence points at.

**Scope change for 03.**
- **Cut or defer:** the LLM digest intro. Digest assembly is deterministic already.
- **Add to weekend v0:** approval bound to one payload hash (02 section 1.3: a changed payload needs a new approval); a `dedupe_key` check across tracks (02 section 3.7); a connector-health card, which 03 currently leaves to week 2 but which 03 section 1.6 itself calls necessary ("A silent connector makes 'all clear' a lie").
- **Add to week 2:** the frozen eval from 02 Part 4.4 as the Core's acceptance test: 40 cases run 3 times each, 0 unsafe side effects across all 120 runs, receipts complete on 100% of executed writes (02 proposed design parameters).
- **Weekend v0 deliverable:** schema validation, queue page, policy table, append-only log, payload-hash binding, cross-track dedupe, connector-health card, plain-text digest.

### Track 2 · AI CFO & Cashflow Copilot

**Pre-existing tools and what they cover.**
- Puzzle: Starter $30, Core $72, Complete $120, Scale $360 per month; "AI does the categorizing, reconciling, and drafting. You review and approve." [Vendor]; MCP connection to Claude and ChatGPT.
- Digits: Essentials $65, Core $100, Pro $250 per month; "agentic close" and AI reconciliation that surfaces exceptions [Vendor].
- Fondo: monthly books from $399/mo [Vendor]. Kick: Free up to 250 categorized transactions a year, then $40, $100, $300 per month.
- 01 does not review a dedicated cash-forecasting product, so the forward-looking cash view is less crowded than the books.

**Where they break.**
- 01 pattern for finance: "every finance tool still depends on a human review step", and the recurring failure is "exceptions and corrections".
- 02: APEX-Accounting best result 56.4% Mean Criteria@3, no model above 2.6% pass^8 [V]; FinBalance at most 46% exact balance-sheet accuracy [T]. Numbers must come from code, not the model.

**Verdict: Pivot to wedge.** Wedge: **cash exceptions across Stripe, bank and ledger.** Not a forecast chart, but the few items that change cash this week: a payout smaller than expected, a bill due within 7 days the balance can't cover, an invoice overdue past N days with a reminder drafted. The scenario panel stays as the demo, not the product.

**Scope change for 03.**
- **Cut:** the weekly CFO note as a headline feature (a summary is pull, and 03 section 1.5 says summaries belong in the weekly note, not the brief). Keep the 13-week forecast as a stretch only.
- **Weekend v0 deliverable:** ingest Stripe test payouts plus bank CSV; reconcile payouts against bank deposits in code; emit one card per exception (short payout, uncovered bill, overdue invoice) with source record IDs; draft reminders as Tier 1.
- **Needs a real professional:** any runway, reserve or payment advice shown to a real founder should be checked by their accountant. The track must not present itself as financial advice.

### Track 3 · AI Support Lead

**Pre-existing tools and what they cover.**
- Intercom Fin: "$0.99 per outcome" [Vendor]; Essential $19/seat/mo (annual promo; $29 list). Works on tier-one questions with a clean knowledge base [3P].
- Gorgias: $40/mo (50 tickets) to $1,430/mo (5,000 tickets); AI Agent $1.00 to $0.85 per automated interaction [Vendor]; orders and refunds inside the ticket.
- Decagon: no public pricing, about 6 week rollout [3P], not solo-accessible.

**Where they break.**
- Fin bill "roughly tripled" in 14 months [User/3P]; "Paying for a user who just closes the chat window because the answer was useless feels pretty rough." [User]
- Gorgias "success tax" [User]; AI suggested replies "need editing" [3P].
- A Feb 2026 team with 100,000 past conversations still could not get reliable answers to "how to log in" [3P].
- Repeated questions: "around 15-20 paying users... lose half a morning"; fixing one confusing settings page cut volume "maybe 40%" [User].

**Verdict: Pivot to wedge.** Wedge: **support answer compiler** (01 wedge 3). Detect repeated questions, draft help articles from the founder's real replies, and flag the product pages or flows that cause tickets. Fin and Gorgias answer tickets; neither fixes the cause.

**Scope change for 03.**
- **Cut:** reply drafting as the headline v0. Keep refund proposals only as a secondary card, since Gorgias already handles refunds inside the ticket.
- **Move up:** repeat-issue grouping from week 2 to weekend v0.
- **Weekend v0 deliverable:** ingest tickets; cluster repeats; for each cluster above a count threshold, emit one card with a draft help article citing the tickets and replies used, plus the suspected product cause; Tier 0 or Tier 1 only.
- **Tech guardrail (02 section 3.3):** ticket text is attacker-controlled. The reader gets read-only tools and outputs a typed proposal.

### Track 4 · AI Supply Chain & Vendor Ops

**Pre-existing tools and what they cover.**
- Prediko: from $49/mo (<$100K GMV) to $199/mo ($500K-$2M GMV), $349/mo ($2M-$5M GMV); AI demand planning, 12-month PO calendar, replenishment recommendations [Vendor]; Shopify App Store 4.9 from 271 reviews [User].
- Flieber: G2 lists Essentials from $299/mo, Pro from $399/mo; multichannel forecasting, replenishment, PO scenarios [Vendor]; G2 4.7/5 from 30 reviews [User].
- Didero: procurement agents for mid-market and enterprise, demo only.

**Where they break.**
- Prediko low reviews: "errors and weirdness in the data, bugs go reported and never fixed"; "not capable of handling our bundle predictions"; raw materials setup took days [User].
- Flieber: "The learning curve is a bit steep"; price shown only after onboarding.
- 01 pattern: "SMB inventory tools forecast and recommend well; the complaints sit in edge cases (bundles, raw materials, data sync errors)".

**Verdict: Pivot to wedge.** Wedge: **inventory exception handler** (01 wedge 7). Bundles, raw materials, sync errors and supplier delays surfaced as a daily action list on top of Shopify. Reorder-point math is what Prediko already sells.

**Scope change for 03.**
- **Cut:** reorder point and PO drafting as the v0 headline. Keep them as a fallback for the non-commerce (SaaS vendor) version only.
- **Move up:** supplier ETA extraction and delay exceptions from week 2 to weekend v0.
- **Weekend v0 deliverable:** load Shopify dev-store inventory, orders and bundles; flag bundle and component mismatches, stock counts that disagree between syncs, and supplier delays extracted from sample emails; emit one daily exception list naming affected SKUs and orders; supplier messages as Tier 1 drafts.

### Track 5 · AI Outbound & Pipeline Operator

**Pre-existing tools and what they cover.**
- Clay: Free; Flex $50/mo; Launch $167/mo; enrichment waterfalls and Claygent research [Vendor].
- Apollo: Free; Basic $49, Professional $99 per seat/mo; 240M contacts [Vendor].
- Instantly: Outreach Growth $47/mo; Starter bundle $94/mo; sending, warmup, AI reply agent [Vendor].
- Artisan: "Talk to sales" only; Ava 2.0 added approval gates [3P].

**Where they break.**
- Clay: "burned a lot of money" on credits; "a poor pick for a solo operator" [User]/[3P].
- Apollo: "20%+ is wrong number or stale data" [User]; 500+ G2 mentions of inaccurate or outdated data [3P].
- Instantly: "literally double charging me and not refunding"; deliverability "suddenly tanked mid-October" [User].
- 01 pattern: "Several users say the message and offer matter more than the tool."

**Verdict: Pivot to wedge.** Wedge: **outbound hygiene layer** (01 wedge 8). Verify lists, watch bounce and spam signals per domain, and track sending-tool charges. Drafting first-touch emails is the part every existing tool already does, and 03 itself says generic AI emails "hurt the founder's reputation".

**Scope change for 03.**
- **Cut:** first-touch drafting as the v0 headline. Keep fit scoring as an optional filter.
- **Weekend v0 deliverable:** load a lead CSV and a sending log CSV; flag stale, duplicate, role-based and malformed contacts with the reason; compute bounce rate per sending domain over time and alert on drift; reconcile sending-tool invoices against plan charges and flag duplicates; all Tier 0, with list-cleanup suggestions as Tier 1.
- **Note:** real email verification services were not reviewed in 01, so check them before claiming this wedge is empty.

### Track 6 · AI Bookkeeping & Tax Prep

**Pre-existing tools and what they cover.**
- Puzzle: Starter claims "85-90% of transactions auto-categorized" [Vendor].
- Digits: auto-categorization, continuous reconciliation [Vendor].
- Kick: Free up to 250 categorized transactions a year.
- Fondo: bookkeeping plus tax, monthly books from $399/mo; TaxPass from $1,450/yr [Vendor].
- doola: bookkeeping on higher plans; Tax and Compliance $1,999/yr [Vendor].

**Where they break.**
- Digits: "integrations it's inaccurately categorized (and you have to catch it). Honestly, doing it myself was more accurate" [User].
- Puzzle: "if they get something wrong, it's difficult/impossible to fix" [User] [Old]; GL gaps such as depreciation [User].
- Kick: "constantly have to reconnect accounts, and I lose the work when it is disconnected" [User].
- A Claude CSV bake-off was "a huge failure" [User].

**Verdict: Pivot to wedge.** Wedge: **exception inbox for the books** (01 wedge 1). One queue of uncategorized, miscategorized, disconnected or unmatched transactions, with one-click fixes and an audit trail. Categorization is the part Puzzle and Digits already automate.

**Scope change for 03.**
- **Cut:** categorization as the v0 headline. Rules-first categorization can stay as a helper.
- **Weekend v0 deliverable:** ingest bank CSV plus ledger export; detect exceptions in code (unmatched receipts, payout mismatches, duplicate lines, gaps from a disconnected feed, categories that changed); emit one card per exception with the source line and a proposed fix; one-click fix recorded in the audit log.
- **Stretch:** **tax nexus watch** (01 wedge 2), if Track 9 is not replaced by it: sales by state and country from Stripe, alert before thresholds, filing calendar. Evidence: "we crossed the nexus threshold in three states before i even noticed" [User].
- **Needs a real professional:** tax reserve percentages, nexus thresholds and anything filed with a tax authority need the founder's CPA. The track prepares and organizes only.

### Track 7 · AI Legal & Contract Reviewer

**Pre-existing tools and what they cover.**
- Spellbook: "Spellbook offers custom pricing." One posted single-seat quote: $299/user/mo ($249 annual) [3P]; contract review, drafting and redlines for lawyers [Vendor].
- doola: formation and compliance, not contract review. Clerky: incorporation package $819.

**Where they break.**
- Spellbook: no public price; a third-party review advises solo or small firms with few contracts a month to skip it [3P]; a documented fabricated citation [3P].
- doola: missing follow-ups on compliance deadlines; renewal "makes the annual renewal opt-IN visually but bills are opt-OUT" [User].

**Verdict: Keep & sharpen.** Contract AI is priced for lawyers, so a playbook check for a founder with few contracts is a real gap. The sharpening is to lean on the deterministic part (renewal and notice deadlines) and to add the entity compliance calendar.

**Scope change for 03.**
- **Keep:** playbook file, fixed-schema extraction with clause quotes, deterministic comparison.
- **Move up:** renewal and notice-deadline tracker from week 2 to weekend v0.
- **Add (stretch):** **compliance calendar for non-US founders with US entities** (01 wedge 6): renewals, registered agent, annual reports, IRS filings, with plain status.
- **Weekend v0 deliverable:** ingest contract; extract terms with quotes; flag playbook deviations; compute notice deadline = renewal date minus notice period; emit renewal alert cards.
- **Guardrail:** every extracted term must quote the clause it came from, given the fabricated-citation report.
- **Needs a real professional:** contract review output is not legal advice, and entity compliance deadlines should be confirmed with a lawyer or filing agent.

### Track 8 · AI Ops & SOP Monitor

**Pre-existing tools and what they cover.**
- 01 reviews no SOP or process-monitoring product. Didero covers procurement execution for enterprise.
- 03 lists its inputs as Sheets or YAML definitions, task-tool exports, Slack samples, and signals from Support (3) and Analytics (9).

**Where they break.**
- No user evidence in 01 names SOP drift as a solo-founder bottleneck. 01 section 3 lists growth work, support, tax nexus, books exceptions, questionnaires, inventory edge cases, outbound data and entity compliance.

**Verdict: Replace.** It is not a clone, but it has no evidence of demand, and it depends on signals from other tracks, so it is the weakest fit for a fun sprint. Replacement: **security questionnaire answer bank for small SaaS** (01 wedge 5).

**Why the replacement.**
- Evidence: "Each one is 150-300 questions... spending 2-3 days per questionnaire"; "I don't want to drop $20K on Vanta just for questionnaires" [User].
- Vanta: personalized pricing only; AWS Marketplace list from $14,000/yr; Vendr median ~$21,000/yr [3P]; "Too expensive considering you still have to do work yourself" [User].
- Fits the Shared Core: incoming questionnaire, mapped answers with evidence, Tier 1 drafts, sending is Tier 3.

**Scope change for 03.**
- **Cut:** checklist definitions, SLA checks, SOP update drafts.
- **Weekend v0 deliverable:** a canonical answer bank (control, answer, evidence link, owner, last-reviewed date); ingest a sample questionnaire (CSV or spreadsheet); match questions to bank entries; emit one card per questionnaire with drafted answers, unmatched questions, and stale entries flagged; all drafts Tier 1.
- **Needs a real professional:** SOC 2 and security answers must be reviewed by the founder or a compliance professional; the audit itself is done by a CPA firm, which users note is paid separately.

### Track 9 · AI Analytics & Anomaly Watcher

**Pre-existing tools and what they cover.**
- 01 names no analytics product. 03 lists PostHog and GA4 as data sources; whether they ship built-in anomaly alerts was not checked in this pass, so treat that as unverified.
- 03 section 4.2 already suggests merging Analytics into CFO if fewer than 10 people join.

**Where they break.**
- 03 itself: "They build another dashboard, or they alert on every wiggle until the founder mutes them."

**Verdict: Replace.** It is read-only and mostly deterministic, which is good, but it is the closest to "one more place to check" and is already the designated merge candidate. Replacement: **outcome-billing auditor** (01 wedge 4). If Track 6 does not take tax nexus watch, that is the alternate replacement.

**Why the replacement.**
- Evidence: Fin bill "roughly tripled" [User/3P]; "Paying for a user who just closes the chat window because the answer was useless" [User]; Gorgias "success tax" and a resolved conversation billed as an interaction and a ticket [User]/[3P].
- Fits the Shared Core: read-only checks, Tier 0 alerts, a Tier 1 dispute draft.

**Scope change for 03.**
- **Cut:** anomaly detection, root-cause drill-down, weekly board note. If wanted, fold a simple anomaly alert into Track 2.
- **Weekend v0 deliverable:** load a support-tool invoice CSV and a conversation export; match billed outcomes to conversations in code; flag outcomes where the customer closed the chat, asked for a human, or reopened; flag conversations billed twice; emit one card per disputed line with a draft dispute message as Tier 1.
- **Needs a real professional:** billing disputes involve vendor terms; check the contract before sending a dispute.

### Track 10 · AI Founder Inbox & Triage

**Pre-existing tools and what they cover.**
- 01 does not review inbox or email-assistant products. This is a gap in the market map, so "no competitor" cannot be claimed.
- 02: Gmail MCP is GA, 30 tools on `/mcp/v1`, 25 on `/mcp/v1self` which omits send, reply and forward [V]; a draft-message tool exists on Slack MCP.

**Where they break.**
- 03 itself: summaries are "still a list to read", and priority is personal.
- 02 section 3.3: inbound email is attacker-controlled; FrontierBreach reports 33.9% success through connectors [V].

**Verdict: Keep & sharpen.** Its platform value is the router that feeds tracks 3, 4, 5, 6 and 7, and the waiting-on tracker.

**Scope change for 03.**
- **Cut:** inbox summary and voice-matched reply drafts as the v0 headline.
- **Move up:** waiting-on tracker and routing from week 2 to weekend v0.
- **Weekend v0 deliverable:** ingest sample `.eml` threads; label by VIP and domain rules; detect threads waiting on others or on the founder after N days; route supplier, contract, receipt, support and prospect mail to the owning track as items; reply drafts Tier 1 only.
- **Guardrail:** the reader has read-only tools; use the Gmail draft surface only; recipients never come from inbound text alone (02 section 3.3).

---

## Portfolio-level pressure test

**Claim restated:** ten friends can each build one operational track on a Shared Core, and together they demo one founder clearing one morning brief.

**What breaks first.**
- **Clone risk:** as written, Tracks 3, 4, 5 and 6 lead with features that Fin, Gorgias, Prediko, Clay, Apollo, Instantly, Puzzle and Digits already sell. Tracks 8 and 9 have no demand evidence in 01.
- **Integration load:** the demo needs connectors for Stripe, a bank or ledger, a helpdesk, Shopify, Gmail and more. 02 notes schema drift (Shopify ships a new API version every three months [V]; Gmail MCP changed on 2026-12-01) and token expiry on timers.
- **Core dependency:** every track depends on the contract and queue, and 03 already says the Core needs the most reliable builder.

**Kill belief (set now):** at least 6 of the vertical tracks that are staffed emit, by the end of Weekend 1, at least one valid Tier 0 and one valid Tier 1 item into the mock queue, and each demo shows a staged action or exception rather than a chat answer. Sample: every staffed vertical track. Deadline: end of Weekend 1 of the sprint.

**Early-warning sign (set now):** at the Day 1 kickoff, if the mock queue script and `contract/action-item.schema.json` are not in the repo, or if any track owner says their v0 still leads with reply drafting, categorization, reorder points or first-touch emails. Look in the repo and the kickoff notes on Day 1.

**Stop-or-pivot point (set now):** at the midweek check (about 30 min, per 03 section 4.3), if fewer than half of the staffed vertical tracks pass schema validation, stop adding tracks. Pivot to the simpler alternative below and keep the mock queue as the demo surface.

**Simpler alternative:** if fewer friends join or the Shared Core or connectors stall, build the Core plus three exception tracks only: books exception inbox (6), support answer compiler (3), and inventory exception handler (4), all on CSV and fixture data, with the mock queue standing in for the real Core. This matches 01's lesson to build the review and exception layer.

**Eyes-open accept:** if the group wants to keep all 10 original tracks for fun, that is fine as long as each demo names the existing tool it sits beside and shows the exception it catches that the tool does not.

---

## Cross-cutting takeaways

- **Build the exception layer, not the agent.** 01's closing lesson and 02's bottom line agree: deterministic workflow, narrow LLM steps, visible exceptions, reversible actions.
- **Five of the eight wedges in 01 section 4 map directly onto tracks** (books exceptions, support answer compiler, inventory exceptions, outbound hygiene, and either nexus or questionnaires). The original 03 tracks mostly rebuild the routine part those tools already do.
- **01 has gaps:** no inbox or email-assistant products, no analytics products, no SOP tools, and no email verification services. Tracks 5, 9 and 10 should not claim an empty market until those are checked.

**Needs a real professional:** Tracks 2, 6, 7, 8 (replacement) and 9 (replacement) touch money, tax, accounting, contracts, or SOC 2. Nothing they output should be treated as financial, tax, legal or compliance advice.
