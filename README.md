# 100x Solo Founder — Operational AI Knowledge Base

A shared research and build-planning knowledge base for an 8–10 person builder group exploring **Operational AI platforms for the "100x Solo Founder"** — specifically the **cross-tool exception layer** that existing single-vendor AI tools leave broken or overcharge for.

## What's Inside

1. **[01-market-landscape.md](./01-market-landscape.md)** — *Market & Founder Reality*
   - Breakdown of the seed theses (`foundingteams.ai/rfs`, `superframeworks.com`, and Emily Bennett's May 2026 a16z speedrun post).
   - 15 verified operational AI tools across 5 core functions (Finance, Supply Chain/Ops, Support/CX, Sales/Outbound, Legal/Compliance), separating what genuinely works from complaint and vaporware zones.
   - Real operational bottlenecks at $500K–$5M ARR and the sharpest build wedges.

2. **[02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md)** — *Technical Architecture & OSS Stack*
   - Core pattern: **workflow outside, agent inside** (durable workflows + narrow LLM proposals + deterministic math/policy + idempotent execution + external state readback).
   - Live MCP/connector map (including Stripe's hosted MCP server at `https://mcp.stripe.com`, QuickBooks, Xero, Shopify, Zendesk, Gmail/Slack, Intercom).
   - 12 open-source repos/references, 7 operational AI failure modes with guardrails, recommended stack (**Pydantic AI + DBOS Transact on PostgreSQL**, with a **LangGraph + Postgres** fallback), and a 40-case frozen eval spec.

3. **[03-feature-tracks-for-builders.md](./03-feature-tracks-for-builders.md)** — *Product Contract & 10 Differentiated Builder Tracks*
   - Tier 0–3 autonomy ladder, exception-first cards, and the shared `ActionItem` (v0.2) contract with payload-hash approval binding and cross-track deduplication.
   - 10 modular feature tracks audited against pre-existing AI tools (each synced as a claimable [GitHub Issue](https://github.com/Troy-LL/100x-solo-founder-kb/issues)):
     1. Shared Core: Founder Command & Approval Queue
     2. AI CFO: Cash Exceptions Across Stripe, Bank & Ledger
     3. AI Support Answer Compiler
     4. AI Inventory Exception Handler
     5. AI Outbound Hygiene Layer
     6. AI Books Exception Inbox
     7. AI Legal & Contract Reviewer
     8. Security Questionnaire Answer Bank
     9. Outcome-Billing Auditor for Fin & Gorgias
     10. AI Founder Inbox & Triage

4. **[04-preexisting-tools-audit.md](./04-preexisting-tools-audit.md)** — *Devil's Advocate Audit Against Existing AI Tools*
   - Track-by-track pressure test against the 15 incumbents in `01-market-landscape.md` (3 kept & sharpened, 5 pivoted to unsolved wedges, 2 replaced) plus portfolio sprint gates and kill criteria.

## How to Use This Repo

1. Skim **01-market-landscape.md** and **04-preexisting-tools-audit.md** to see what already exists and where incumbents break.
2. Read **Parts 1–2 of 03-feature-tracks-for-builders.md** to align on the shared `ActionItem` contract and autonomy tiers.
3. Claim one of the 10 tracks in **[Issues](https://github.com/Troy-LL/100x-solo-founder-kb/issues)** (one owner per track).
4. Use **02-ai-patterns-and-stack.md** for the shared stack, MCP connectors, and safety guardrails before writing code.
