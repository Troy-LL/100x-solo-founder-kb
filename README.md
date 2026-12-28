# 100x Solo Founder — Operational AI Knowledge Base

A shared research and build-planning knowledge base for an 8–10 person builder group exploring **Operational AI platforms for the "100x Solo Founder"** (AI CFO, AI supply chain manager, AI support lead, and adjacent back-office operators that let one person or a tiny team run a multi-million-dollar company).

## What's Inside

1. **[01-market-landscape.md](./01-market-landscape.md)** — *Market & Founder Reality*
   - Breakdown of the seed theses (`foundingteams.ai/rfs`, `superframeworks.com`, and Emily Bennett's May 2026 a16z speedrun post).
   - 15 verified operational AI tools across 5 core functions (Finance, Supply Chain/Ops, Support/CX, Sales/Outbound, Legal/Compliance), separating what genuinely works from complaint and vaporware zones.
   - Real operational bottlenecks at $500K–$5M ARR and the sharpest build wedges.

2. **[02-ai-patterns-and-stack.md](./02-ai-patterns-and-stack.md)** — *Technical Architecture & OSS Stack*
   - Core pattern: **workflow outside, agent inside** (durable workflows + narrow LLM proposals + deterministic math/policy + idempotent execution + external state readback).
   - Current MCP/connector map (including Stripe's hosted MCP server at `https://mcp.stripe.com`, QuickBooks, Xero, Shopify, Zendesk, Gmail/Slack, Intercom).
   - 12 open-source repos/references, 7 operational AI failure modes with concrete guardrails, recommended stack (**Pydantic AI + DBOS Transact on PostgreSQL**, with a **LangGraph + Postgres** fallback), and a 40-case frozen eval spec.

3. **[03-feature-tracks-for-builders.md](./03-feature-tracks-for-builders.md)** — *Product Contract & 10 Builder Tracks*
   - What separates real operational AI from gimmick wrappers (Tier 0–3 autonomy ladder, exception-first cards, daily digest + single Approval Queue).
   - Standard `ActionItem` / `DigestEntry` JSON contract so 8–10 friends can build in parallel from Day 1 against a mock queue.
   - 10 modular feature tracks (Shared Core + 9 vertical operators), each with weekend v0 scope, week-2 MVP scope, sandbox APIs, human-approval boundary, and a 30-second demo moment, plus a Day 1–Demo Day sprint plan.

## How to Use This Repo

1. Skim **01-market-landscape.md** for real pain points and where existing tools break.
2. Read **Part 1–2 of 03-feature-tracks-for-builders.md** to align on the shared `ActionItem` contract and autonomy tiers.
3. Pick one of the **10 tracks** in **03-feature-tracks-for-builders.md** (one owner per track).
4. Use **02-ai-patterns-and-stack.md** for the shared stack, MCP connectors, and safety guardrails before writing code.
