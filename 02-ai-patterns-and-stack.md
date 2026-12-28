# 02 · AI Patterns and Stack for Operational Agents

> **Theme:** Tools for the "100x Solo Founder": operational AI platforms (AI CFO, AI supply chain manager, AI support lead) that let one person or a tiny team run a real company.
>
> **Who this is for:** Troy and the builder group, and whoever owns the Shared Core in `03-feature-tracks-for-builders.md`.
>
> **Lane:** AI research. What already exists technically, which repos to study or reuse, and how these systems fail.
>
> **Search date:** 2026-12-28. Every URL cited here was opened on that date. GitHub repositories were read through the GitHub API. Release dates are in Manila time (UTC+8).

**How to read the numbers.** Each sourced figure carries a tag and a link. **[V]** means vendor-reported: published by the company or project that makes or sells the thing described, or by a vendor publishing its own benchmark. **[T]** means third-party: independent research, or a party that does not sell the system being measured. GitHub star counts and release metadata come from the GitHub API and are tagged **[T]** for stars and **[V]** for releases. Numbers in the frozen eval (Part 4) are proposed design parameters, not measurements.

**Bottom line.** The workable shape for operational AI is a durable, mostly deterministic workflow with narrow LLM steps inside it. The model reads messy input and proposes a typed action. Code computes the numbers, enforces permissions, waits for approval, executes idempotently, and checks that the outside world actually changed. Public benchmarks still show low reliability on exactly this kind of multi-step work, so the guardrails in Part 3 are the product, not extras.

## Contents

1. [Part 1 · Technical landscape](#part-1--technical-landscape)
2. [Part 2 · Repos and reference architectures](#part-2--repos-and-reference-architectures)
3. [Part 3 · Failure modes and guardrails](#part-3--failure-modes-and-guardrails)
4. [Part 4 · Shortlist, pick and fallback, frozen eval](#part-4--shortlist-pick-and-fallback-frozen-eval)
5. [Assumptions and unverified items](#assumptions-and-unverified-items)
6. [Checklist](#checklist)

---

## Part 1 · Technical landscape

### 1.1 Autonomous back-office workflows

A chat loop starts when a person types and ends when the response is sent. An ops job starts from an event or a clock, may wait days for a person, and must finish exactly as intended after a crash or deploy. Anthropic's split is the useful one: workflows orchestrate LLMs and tools through predefined code paths, while agents direct their own process and tool use. The same post warns that autonomy brings higher cost and compounding errors and recommends sandboxed testing ([Anthropic](https://www.anthropic.com/engineering/building-effective-agents)).

For this group, default to **workflow outside, agent inside**:

```
trigger (webhook / cron / manual)
  -> dedupe + enqueue (idempotent run id)
  -> load fresh state from source of truth
  -> deterministic checks
  -> LLM step: classify / extract / draft a typed proposal
  -> validate proposal (schema + business rules)
  -> policy tier -> approval wait (durable)
  -> re-check state -> execute with idempotency key
  -> verify effect by reading it back
  -> write receipt to audit log
```

| Concern | Chat loop | Durable ops workflow |
|---|---|---|
| Start | User message | Webhook, schedule, or API call |
| Lifetime | One request | Minutes to days, survives restarts |
| Failure handling | User retries | Engine resumes from the last completed step |
| State | Conversation history | Journal plus relational records |
| Human input | Next message | Signal or message that resumes a paused run |
| Success test | Looks right | External state matches the intended outcome |

**Durable execution primitives to know**

- **Journaled steps.** A durable engine records model requests and wrapped tool calls. On restart it replays completed ones from the journal and retries the one in flight ([Pydantic AI durable execution](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/)). Temporal does this by replaying against an Event History, so workflow code must be deterministic ([Temporal](https://docs.temporal.io/workflow-execution)).
- **At-least-once steps.** DBOS states that steps are tried at least once and never re-executed after they complete ([DBOS workflows](https://docs.dbos.dev/python/tutorials/workflow-tutorial)). Temporal recommends idempotent activities for the same reason ([Temporal activities](https://docs.temporal.io/activity-definition)). Durability does not remove the need for idempotency keys.
- **Run-level idempotency.** In DBOS an assigned workflow ID acts as an idempotency key, so a webhook event ID can become the run ID ([DBOS workflows](https://docs.dbos.dev/python/tutorials/workflow-tutorial)).
- **Schedules.** DBOS stores cron schedules in Postgres, runs each firing on one worker, and can backfill missed runs ([DBOS scheduling](https://docs.dbos.dev/python/tutorials/scheduled-workflows)). Temporal schedules have an overlap policy for when the previous run is still going, and Temporal recommends UTC to avoid DST skips or doubles ([Temporal schedules](https://docs.temporal.io/schedule)).
- **Flow control.** DBOS queues support concurrency limits and global rate limits ([DBOS queues](https://docs.dbos.dev/python/tutorials/queue-tutorial)). Use one queue per external API.
- **Long-lived agents.** DBOS added durable objects on 2026-12-15 [V]: identity plus Postgres-backed state whose methods are durable workflows, with a single-concurrency queue for mutual exclusion ([DBOS blog](https://www.dbos.dev/blog/intro-durable-objects)). Treat this as new.

**State machines.** Keep the business lifecycle in an explicit status column (the `ActionItem` statuses in `03-feature-tracks-for-builders.md` fit). The workflow engine moves the item between states. The status column is what the UI, the audit log, and the eval read.

### 1.2 Tool calling, MCP, and SaaS integrations

**MCP as of now.** The current protocol version is 2026-07-28 ([MCP versioning](https://modelcontextprotocol.io/specification/versioning)). That revision made MCP stateless, removed protocol sessions, moved tasks to an extension, and replaced server-initiated requests with a multi round-trip pattern where a server returns `input_required` and the client retries with the input. It also removed SSE stream resumability: a broken response stream loses the in-flight request ([MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)). The tools spec says a lost `tools/call` response may hide a tool that already ran, that annotations such as `readOnlyHint` and `idempotentHint` are untrusted unless the server is trusted, and that a human should be able to deny tool invocations ([MCP tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)).

**Correction to the brief.** Stripe's Agent Toolkit is deprecated. The `stripe/ai` README says `@stripe/agent-toolkit`, `stripe-agent-toolkit`, and `@stripe/mcp` will receive no further updates, including security fixes, and points to the hosted Stripe MCP server ([stripe/ai](https://github.com/stripe/ai)).

#### Vendor MCP surfaces

| SaaS | Official MCP surface | Auth | Built-in safety | Status and limits |
|---|---|---|---|---|
| Stripe | Hosted at `https://mcp.stripe.com`, with generic `stripe_api_read` and `stripe_api_write` tools ([docs](https://docs.stripe.com/mcp)) | OAuth, or an agent API key for autonomous clients | Human confirmation in the Dashboard for refunds and money movement. Approval expires after 24 hours [V] | Public preview. OAuth sessions end 14 days after authorization [V]. From 2027-01-11 full-access secret keys and non-agent restricted keys are rejected [V] |
| QuickBooks Online | Local stdio server [intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server) | Your own Intuit developer app, OAuth 2.0. Production needs a public HTTPS callback. Refresh window 100 days [V] | `QUICKBOOKS_DISABLE_WRITE/UPDATE/DELETE` flags. Two-step delete confirmation with a code that expires after 10 minutes [V] | 145 tools, 29 entities, 11 reports [V]. No GitHub release. A third-party guide reports a separate hosted Intuit connector for Claude and ChatGPT, US only [T] ([Reflekt Lab](https://reflektlab.ai/blog/quickbooks-mcp/)) |
| Xero | Hosted Remote MCP at `https://api.xero.com/mcp/v1` ([docs](https://developer.xero.com/documentation/guides/remote-mcp/overview)), plus local [XeroAPI/xero-mcp-server](https://github.com/XeroAPI/xero-mcp-server) | OAuth 2.0 with PKCE recommended, or client credentials for a single-org app | Tools are gated by approved scopes. Read and write scopes are separate | GA. Included in paid plans, free plans can use a demo org. Shares API rate limits and egress metering |
| Shopify | Shopify MCP exposes GraphQL Admin API queries and mutations ([docs](https://shopify.dev/docs/api/shopify-mcp)) | Not detailed on the overview page | Not reported on the overview page | Early access by request. A direct connection to `mcp.shopify.com` supports only creating and setting up a new store |
| Gmail | Hosted at `https://gmailmcp.googleapis.com/mcp/v1` ([docs](https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server)) | OAuth client flagged for AI-agent use. Personal mode for a single account | Server-driven form elicitation for sensitive calls. `/mcp/v1self` omits send, reply, and forward ([tools](https://developers.google.com/workspace/guides/mcp-server-tools)) | GA. 30 tools on `/mcp/v1`, 25 on `/mcp/v1self` [V]. Standard Tier 5,000 requests per day per project, effective 2027-04-01 [V] ([quota](https://developers.google.com/workspace/gmail/api/reference/quota)) |
| Slack | Hosted Slack MCP server ([docs](https://docs.slack.dev/ai/slack-mcp-server/)) | Confidential OAuth with user tokens | Admin app approval by scope. Draft-message tool available | Only Marketplace and internal apps can use it. Same rate limits as the Web API |
| Zendesk | Zendesk Bridge MCP server ([help](https://support.zendesk.com/hc/en-us/articles/11398710406554-Understanding-Zendesk-Bridge-and-allowing-external-AI-agents-to-perform-actions-in-Zendesk-EAP)) | Per-user OAuth | Agents start with no access. Admin grants tools. Human confirmation before changes ([setup](https://support.zendesk.com/hc/en-us/articles/11400026079130-Connecting-external-AI-agents-to-the-Zendesk-MCP-server-or-Zendesk-AI-agents-EAP)) | Early access, free during EAP. More than 400 tools in the catalog [V]. Destructive actions and bulk exports unavailable. Numeric limits confirmed at enrollment ([FAQ](https://support.zendesk.com/hc/en-us/articles/11458059060250-Zendesk-Bridge-FAQ-EAP)) |
| Intercom | Hosted at `https://mcp.intercom.com/mcp` and an EU endpoint ([page](https://www.intercom.com/integrations/connectors/intercom-mcp-server)) | OAuth scoped to the user's permissions | Cannot send replies customers see. Operator proposals need approval | US and EU workspaces. The GitHub docs repo still says US only and was last pushed in 2025 [V] ([repo](https://github.com/intercom/intercom-mcp-server)) |

The pattern across vendors is consistent: hosted MCP is increasingly the official path, and vendors are adding their own confirmation steps. Those steps are a second line of defense. Your own policy gate still decides what your agent may attempt.

#### Raw API mechanics

| SaaS | Idempotency or concurrency control | Webhooks | Rate limits |
|---|---|---|---|
| Stripe | Idempotency key up to 255 characters. v1 keys removed after at least 24 hours [V] ([docs](https://docs.stripe.com/api/idempotent_requests)) | Verify `Stripe-Signature`. Retries up to three days in live mode [V]. Order not guaranteed. Dedupe by event ID ([docs](https://docs.stripe.com/webhooks)) | 100 req/s live, 25 req/s sandbox, 25 req/s per endpoint unless noted [V] ([docs](https://docs.stripe.com/rate-limits)) |
| QuickBooks Online | `requestid` query parameter, max 50 characters [V] ([docs](https://help.developer.intuit.com/s/article/What-is-RequestId-and-its-usage)). `SyncToken` for stale edits ([README](https://github.com/intuit/quickbooks-online-mcp-server)) | Moved to CloudEvents. Migration deadline was 2026-07-31 [V] ([Intuit](https://blogs.intuit.com/2025/11/12/upcoming-change-to-webhooks-payload-structure/)) | 500 req/min per realm, 10 concurrent per second per realm and app [V] ([docs](https://help.developer.intuit.com/s/article/API-call-limits-and-throttling)) |
| Xero | `Idempotency-Key` header, stored for 6 minutes [V] ([docs](https://developer.xero.com/documentation/guides/idempotent-requests/idempotency/)) | `x-xero-signature`. Respond within 5 seconds. Retries for 24 hours, then disabled [V] ([docs](https://developer.xero.com/documentation/guides/webhooks/overview/)) | 5 concurrent, 60/min, 1,000/day free or 5,000/day paid per tenant [V] ([docs](https://developer.xero.com/documentation/oauth2/limits)) |
| Shopify | `@idempotent` directive on supported mutations, keys tracked 24 hours [V] ([docs](https://shopify.dev/docs/apps/build/apis/graphql-admin/implementing-idempotency)) | Dedupe on `X-Shopify-Webhook-Id`. Respond within 5 seconds. 8 retries over 4 hours, then Admin API subscriptions are deleted [V] ([docs](https://shopify.dev/docs/apps/build/webhooks/ignore-duplicates)) | Query cost. Standard plan 100 points/s restore, 2,000 point bucket [V] ([docs](https://shopify.dev/docs/apps/build/apis/graphql-admin/rate-limits)) |
| Gmail | Not reported in the pages opened | Cloud Pub/Sub push. Renew `watch` at least every 7 days [V]. Fetch changes with `history.list` ([docs](https://developers.google.com/workspace/gmail/api/guides/push)) | Tiered quotas. See [Gmail quota](https://developers.google.com/workspace/gmail/api/reference/quota) |
| Slack | Not reported in the pages opened | Events API: respond within 3 seconds, 3 retries [V]. `event_id` is globally unique ([docs](https://docs.slack.dev/apis/events-api/)) | Tiers from 1+ to 100+ per minute, per method per workspace [V] ([docs](https://docs.slack.dev/apis/web-api/rate-limits)) |
| Zendesk | `safe_update` plus `updated_stamp` to catch collisions ([docs](https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/)) | Best effort, duplicates and drops possible. 12-second timeout [V] ([docs](https://developer.zendesk.com/documentation/webhooks/creating-and-monitoring-webhooks/)) | 200 to 2,500 req/min by plan [V] ([docs](https://developer.zendesk.com/api-reference/introduction/rate-limits/)) |
| Intercom | Not reported in the pages opened | `X-Hub-Signature`. 5 seconds to respond, one retry after 1 minute [V] ([docs](https://developers.intercom.com/docs/references/webhooks/webhook-models)) | 10,000 calls/min for private apps per workspace, spread over 10-second windows [V] ([docs](https://developers.intercom.com/docs/references/rest-api/errors/rate-limiting)) |

#### Integration rules for the group

1. **Broker credentials outside the model.** Keep tokens in a vault or broker and inject them in the connector. Nango is the reusable example: managed OAuth, token refresh, and a proxy that injects credentials and handles retries and rate limits ([Nango](https://github.com/NangoHQ/nango)). For a hobby build with one sandbox per service, a single encrypted secrets table owned by the Core is enough.
2. **Watch token expiry as a first-class alert.** Stripe MCP OAuth sessions, QuickBooks refresh tokens, and Gmail watches all lapse on a timer (see the tables above). Schedule renewal and raise an exception card when it fails.
3. **Own your idempotency ledger.** Vendor idempotency windows are short (see the table above). Store `idempotency_key -> outcome` in your own database before and after each write, and derive the key from the action ID, not a random value per retry.
4. **Webhooks are hints.** Verify the signature on the raw body, persist the event ID, acknowledge fast, process from a queue, and re-fetch the object. Add a periodic reconciliation poll, which Shopify explicitly recommends ([Shopify](https://shopify.dev/docs/apps/build/webhooks/ignore-duplicates)).
5. **Rate-limit per tenant in one place.** Route each provider through a queue with a concurrency cap and honor `Retry-After`.
6. **API first, browser last.** Use a browser agent only where no API exists, and keep it read-only. Stagehand's `observe` and `extract` pattern lets you fill credentials yourself and validate extracted data against a schema ([Stagehand](https://github.com/browserbase/stagehand)). Browser capabilities also do not survive durable replay in Pydantic AI ([Pydantic AI](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/)). The OSWorld 2.0 results in Part 3 show why long browser workflows are risky.
7. **Expose narrow tools.** Prefer `propose_refund(charge_id, reason)` over a generic write tool. Put allowed values in the schema as enums. SilentProbe found that moving a vocabulary into the schema removed a silent failure entirely (Part 3).

### 1.3 Human-in-the-loop approval gates

**Interrupt and resume patterns**

| Engine | Mechanism | Gotcha |
|---|---|---|
| LangGraph | `interrupt()` pauses, `Command(resume=...)` continues. Needs a persistent checkpointer ([docs](https://docs.langchain.com/oss/python/langgraph/interrupts)) | The node restarts from its beginning on resume, so code before `interrupt` runs again |
| Pydantic AI | `requires_approval=True` yields `DeferredToolRequests`. Resume with `DeferredToolResults` ([docs](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/)) | On DBOS the docs suggest ending the workflow and resuming in a new one with stored history, so nothing is pending across deploys ([docs](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/)) |
| DBOS | `DBOS.recv()` waits for a `DBOS.send()` message, returning `None` on timeout ([docs](https://docs.dbos.dev/python/tutorials/workflow-communication)) | Default timeout is 60 seconds [V], so set it explicitly and treat timeout as rejection |
| Temporal | Signals and Updates to a running workflow ([docs](https://docs.temporal.io/sending-messages)) | A signal to a closed workflow fails |
| Trigger.dev | `wait.createToken` and `wait.forToken`, checkpointed while waiting ([docs](https://trigger.dev/docs/wait-for-token)) | Checkpoints are Cloud-only ([self-hosting](https://trigger.dev/docs/self-hosting/overview)) |

For this group, the simplest durable checkpoint is a **database row**. Store the proposal, end the run, and start an execution run when a decision arrives. This matches the `ActionItem` contract in `03-feature-tracks-for-builders.md`.

**Risk tiers.** Map the four action classes onto the autonomy ladder already defined in 03:

| Action class | Examples | Enforcement | 03 ladder |
|---|---|---|---|
| Read-only | List invoices, read ticket, fetch stock | Read-scoped credential. Log access | Tier 0 |
| Draft | Gmail draft, internal note, proposed PO | Write only to draft surfaces. No external send | Tier 1 |
| State-mutating | Tag ticket, update record, send email | Policy check, idempotency key, freshness check, read-back | Tier 2 if capped and reversible, otherwise Tier 1 or 3 |
| Money-moving or irreversible | Refund, payment, delete, public post | Explicit human approval bound to the exact payload | Tier 3 by default |

**Approval binding.** An approval should cover one payload hash. If the payload changes after approval, require a new approval. Before executing, re-read the source record and compare a version token captured by your runtime. Stripe's flow is a useful reference: the human approves a specific request, the agent retries with an approval token, and unapproved requests expire ([Stripe MCP](https://docs.stripe.com/mcp)).

**Slack and email flows**

- **Slack:** post a card with evidence and Approve, Edit, Reject buttons. The interaction handler must acknowledge within 3 seconds [V] ([Slack](https://docs.slack.dev/interactivity/handling-user-interaction)), so record the decision and hand execution to a queue. Check that the clicking user is an allowed approver.
- **Email:** send a link to an authenticated review page rather than treating a link click as approval. This is a design recommendation: link prefetchers and forwarded mail make one-click email approval unsafe.
- **Off-the-shelf reference:** [withHuman](https://github.com/withHumanAI/withHuman) (Apache-2.0) routes tool calls through approval pipelines and asks reviewers by email, Slack, or Discord. It is experimental: 24 stars [T] and no GitHub release.

### 1.4 Audit trails and observability

Keep two records with different jobs.

| Record | Purpose | Properties |
|---|---|---|
| Audit log / receipt | Prove what was proposed, approved, and done | Append-only, complete, retained, tied to business IDs |
| Trace | Debug latency, cost, and model behavior | Sampled or retained briefly, structured spans |

**Receipt fields.** action ID, track, action type, tier and policy version, model and prompt version, evidence snapshot hashes, proposal payload hash, approver and decision, idempotency key, external request and response IDs, read-back result, trace ID, timestamps. Enforce append-only with database permissions (insert and select only for the app role). A hash chain over rows is an optional extra.

**Trace correlation.** Put the workflow ID and action ID on every span and the trace ID on every receipt. MCP 2026-07-28 documents OpenTelemetry propagation through `_meta` keys `traceparent`, `tracestate`, and `baggage` ([MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)). OpenTelemetry's GenAI conventions now live in [semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai), with spans for invoking agents and executing tools and a separate MCP namespace. Their status is Development, so pin a version. Langfuse is built on OpenTelemetry and accepts these traces ([Langfuse](https://github.com/langfuse/langfuse)).

**Replay and rollback**

- **Replay for debugging:** re-run a recorded proposal against fixtures with tools stubbed.
- **Fork for recovery:** DBOS can fork a workflow from a chosen step, copying earlier step results ([DBOS](https://docs.dbos.dev/python/tutorials/workflow-management)).
- **Compensation instead of rollback:** external writes cannot be rolled back by your database. Define the inverse action per action type (void invoice, revert field, cancel scheduled send) and store the before-image in the receipt. QuickBooks voids some transactions and marks name-list records inactive ([QuickBooks MCP](https://github.com/intuit/quickbooks-online-mcp-server)).

### 1.5 State and memory across recurring ops tasks

| Layer | Holds | Store | Rule |
|---|---|---|---|
| Source of truth | Balances, orders, tickets, inventory | The SaaS system, mirrored into Postgres | Re-read before acting. Never let the model be the authority |
| Workflow state | Which steps ran, pending approvals | Durable engine journal plus `ActionItem` table | Deterministic transitions |
| Episodic memory | What happened last time, founder edits | Postgres tables of past actions and decisions | Query by entity ID first |
| Semantic memory | Policies, SOPs, vendor notes | Documents with keyword plus vector search | Cite the source document and version |
| Procedural memory | How the agent should behave | Versioned prompts and policy tables in git | Change through review |

LangGraph separates thread-scoped checkpoints from cross-thread stores ([LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/durable-execution)) and uses the semantic, episodic, and procedural split ([LangGraph memory](https://docs.langchain.com/oss/python/langgraph/memory)).

**Why vector memory alone breaks finance and ops**

- **Similarity is not completeness.** Top-k retrieval returns nearby items, not every row that matches a condition. Totals, aging reports, and reconciliations need every row.
- **Single-vector retrieval has hard limits.** On the LIMIT dataset, embedding models struggle to reach 20% recall@100 [T] ([arXiv 2508.21038](https://arxiv.org/abs/2508.21038)).
- **Stale memories persist.** On STALE, the best evaluated model reached 55.2% overall accuracy at handling memories invalidated by later evidence [T] ([arXiv 2605.06527](https://arxiv.org/abs/2605.06527)).
- **Retrieval plus policy is still hard.** In tau-Knowledge's banking domain, frontier models reached about 25.5% pass^1 at publication [V] ([arXiv 2603.04370](https://arxiv.org/abs/2603.04370)).
- **Linked records matter.** BRM, a vendor, reports that its pre-linked commercial graph scored 98.1% against 70.5% for the best frontier agent on seven vendor-spend questions [V] ([BRM](https://www.brm.ai/blog/commercial-bench-frontier-ai-agents-benchmark)). The direction is plausible, but it is the vendor's own test.

Use SQL for anything with an amount, date, status, or ID. Use retrieval to find context, then load the actual records by ID.

---

## Part 2 · Repos and reference architectures

Twelve projects across the ops stack. Licenses were read from each repo's license file, and releases from the GitHub releases API on 2026-12-28. Maturity labels are my judgment from release history and docs. "Production-ready" means a stable, actively maintained project that its maintainers position for production use. I did not install or run any of them.

| # | Project | Ops layer | License | Latest release [V] | Stars [T] | Maturity |
|---|---|---|---|---|---|---|
| 1 | [DBOS Transact](https://github.com/dbos-inc/dbos-transact-py) | Durable workflows, queues, cron | MIT | 3.9.0 (2026-12-19) | 1,785 | Production-ready |
| 2 | [Temporal](https://github.com/temporalio/temporal) | Durable workflows at scale | MIT | v1.33.0 (2026-12-17) | 25,315 | Production-ready |
| 3 | [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) | TypeScript durable tasks | Apache-2.0 | v4.9.10 (2026-12-18) | 17,028 | Production-ready on Cloud |
| 4 | [Pydantic AI](https://github.com/pydantic/pydantic-ai) | Typed agent loop, approvals, evals | MIT | v2.84.0 (2026-12-23) | 21,977 | Production-ready, fast-moving |
| 5 | [LangGraph](https://github.com/langchain-ai/langgraph) | Stateful graph orchestration | MIT | 1.3.6 (2026-12-23) | 46,883 | Production-ready |
| 6 | [FastMCP](https://github.com/PrefectHQ/fastmcp) | Custom MCP servers and clients | Apache-2.0 | v4.2.11 (2026-12-22) | 29,148 | Production-ready |
| 7 | [Nango](https://github.com/NangoHQ/nango) | OAuth brokering and integrations | Elastic License 2.0 | v0.72.10 (2026-12-15) | 13,565 | Production use claimed, pre-1.0 |
| 8 | [QuickBooks Online MCP server](https://github.com/intuit/quickbooks-online-mcp-server) | Reference vendor MCP for finance | Apache-2.0 file, MIT in metadata | No release (package 0.0.1) | 484 | Experimental |
| 9 | [Graphiti](https://github.com/getzep/graphiti) | Temporal knowledge-graph memory | Apache-2.0 | v1.0.1 (2026-12-17) | 33,974 | Newly 1.x |
| 10 | [Langfuse](https://github.com/langfuse/langfuse) | Tracing, evals, prompt management | MIT, except `ee/` | v4.106.0 (2026-12-27) | 39,130 | Production-ready |
| 11 | [tau2-bench](https://github.com/sierra-research/tau2-bench) | Agent reliability evaluation | MIT | v2.0.0 (2026-10-20) | 2,702 | Research benchmark |
| 12 | [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) | Reference architecture principles | Code Apache-2.0, content CC BY-SA 4.0 | No release | 27,815 | Guidance, inactive since 2025-09 [V] |

### 1. DBOS Transact
A library that checkpoints workflows and steps into Postgres, with no separate orchestration server. Includes queues, cron, messaging, and fork-based recovery. Also available for TypeScript ([dbos-transact-ts](https://github.com/dbos-inc/dbos-transact-ts), v5.9 [V]).
**Tradeoffs:** workflow code must be deterministic. Multi-node recovery needs coordination, either through paid Conductor or manually ([architecture](https://docs.dbos.dev/architecture)). The console, distributed recovery, and resource-free suspension are in DBOS Pro at $99/month [V] ([pricing](https://www.dbos.dev/pricing)).

### 2. Temporal
The most established durable execution platform here, with signals, updates, schedules, and full event history.
**Tradeoffs:** a separate service to run. A small deployment can be one server plus one Postgres database ([self-hosted guide](https://docs.temporal.io/self-hosted-guide)). Cloud starts at $50 per million actions [V] ([pricing](https://temporal.io/pricing)). More machinery than a hobby group needs on day one.

### 3. Trigger.dev
TypeScript tasks with retries, queues, idempotency, cron, and wait tokens for approvals.
**Tradeoffs:** self-hosting lacks checkpoints, warm starts, and auto-scaling ([docs](https://trigger.dev/docs/self-hosting/overview)). The free Cloud plan allows 5 team members and 1 day of log retention, and Pro is $50/month for 25+ members [V] ([pricing](https://trigger.dev/pricing)).

### 4. Pydantic AI
Typed Python agent SDK with MCP support, approval-gated tools, usage limits, trajectory evaluators, and durable execution on ten engines [V] ([docs](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/)).
**Tradeoffs:** fast release cadence. Temporal, DBOS, and Prefect integrations are moving into the separate Harness package. Custom function tools are not wrapped automatically under DBOS ([docs](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/)).

### 5. LangGraph
Low-level graph orchestration with checkpointers, stores, and interrupts.
**Tradeoffs:** resume re-executes the interrupted node. `InMemorySaver` loses state on restart, so use Postgres ([docs](https://docs.langchain.com/oss/python/langgraph/durable-execution)). Scheduling, queues, and webhooks are yours to add. Debugging and deployment docs lean toward LangSmith.

### 6. FastMCP
Builds MCP servers from typed Python functions and handles schema generation, validation, transport, and auth ([docs](https://gofastmcp.com/getting-started/welcome)).
**Tradeoffs:** only needed if you expose your own MCP surface. Internal tools can stay plain functions. The latest release includes security fixes, so keep it updated. Docs track `main`.

### 7. Nango
Managed OAuth, credential storage, API proxy, webhooks, and prebuilt tools. Claims 1,800+ APIs and 27,000+ tools [V].
**Tradeoffs:** Elastic License 2.0 is source-available rather than OSI open source. Free self-hosting is limited to Auth and Proxy ([docs](https://nango.dev/docs/guides/platform/self-hosting)). Cloud free tier includes 10 connections and 10k tool calls per month [V] ([pricing](https://nango.dev/pricing)).

### 8. QuickBooks Online MCP server
Worth reading as a finance tool design: write, update, and delete can be switched off, deletes take two steps, and updates can carry a `SyncToken`.
**Tradeoffs:** local stdio only, no releases. The LICENSE file is Apache-2.0 while the README badge and `package.json` say MIT. The delete confirmation code is returned to the model, so it is not a human gate by itself. A `Line` array in an update replaces all lines.

### 9. Graphiti
Builds temporal context graphs that track how facts change and keep provenance to source episodes, with hybrid retrieval.
**Tradeoffs:** needs a graph database (Neo4j, FalkorDB, Amazon Neptune, or Relate). Overkill until plain Postgres tables and search are not enough. Not a ledger.

### 10. Langfuse
OpenTelemetry-based tracing, cost tracking, datasets, and evaluators. Part of ClickHouse since January 2026 [V].
**Tradeoffs:** self-hosting needs Postgres, ClickHouse, Redis, and blob storage ([docs](https://langfuse.com/self-hosting)). Free Hobby allows 2 users and 50k units per month. Core is $29/month with unlimited users [V] ([pricing](https://langfuse.com/pricing)).

### 11. tau2-bench
Simulated customer-service domains scored on final database state. The best template for how to score an ops agent.
**Tradeoffs:** v2.0 scores are not comparable with 1.x. Domains are airline, retail, telecom, banking knowledge, and intake, not your SaaS stack.

### 12. 12-Factor Agents
Principles for production agents: own your control flow, unify execution and business state, launch, pause, and resume through simple APIs, contact humans with tool calls, keep agents small.
**Tradeoffs:** prose guidance, last pushed 2025-09-21 [V]. Read it once before designing the Core.

### Also checked and left out

| Project | Why not in the twelve |
|---|---|
| [stripe/ai](https://github.com/stripe/ai) | Toolkit deprecated. Now plugins and skills |
| [ComposioHQ/composio](https://github.com/ComposioHQ/composio) | MIT covers the SDK. The integration backend is a hosted service needing an API key |
| [inngest/inngest](https://github.com/inngest/inngest), [restatedev/restate](https://github.com/restatedev/restate) | SSPL and BSL 1.1 licenses |
| [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) | MIT, pre-1.0 (v0.124.6 [V]). Overlaps DBOS |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python), [mastra-ai/mastra](https://github.com/mastra-ai/mastra) | Overlap Pydantic AI and LangGraph. Mastra has `ee/` directories |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | MIT, now part of OpenAI. Good for prompt regression and red teaming. Pydantic Evals and Langfuse cover the core need |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | Elastic License 2.0, overlaps Langfuse |
| [langchain-ai/agent-inbox](https://github.com/langchain-ai/agent-inbox) | Archived |
| [XeroAPI/xero-mcp-server](https://github.com/XeroAPI/xero-mcp-server) | MIT, v0.0.18 [V]. Hosted Xero MCP is the GA path |
| [browserbase/stagehand](https://github.com/browserbase/stagehand) | MIT. Only for the browser fallback case |

---

## Part 3 · Failure modes and guardrails

### 3.0 Benchmark evidence and scope

| Benchmark | What it measures | Result | Gap to the solo-founder ops task |
|---|---|---|---|
| [tau-bench](https://arxiv.org/abs/2406.12045) (2024) | Tool use and policy following with a simulated user in retail and airline | GPT-4o under 50% success, pass^8 under 25% in retail [V] | Old models. Single conversation, simulated tools, no approvals or multi-day state |
| [tau2-bench](https://arxiv.org/abs/2506.07982) | Dual control where the user also acts | GPT-4.1 pass^1 fell from 74% retail and 56% airline to 34% telecom [V]. Success near zero above 7 actions in default mode [V] | Simulated support calls. No real SaaS auth, webhooks, or rate limits |
| [tau-bench leaderboard](https://taubench.com/) (read 2026-12-28) | Current models | Top tau2-bench 87.9% pass^1, top tau3-Banking 55.2% pass^1 [V] | pass^1 only on the landing page. Banking is support over a knowledge base, not bookkeeping |
| [APEX-Accounting](https://arxiv.org/abs/2607.27189) | 160 expert-authored accounting tasks in 10 synthetic worlds [V] | Best 56.4% Mean Criteria@3. No model above 2.6% pass^8 [V] | Closed set from Mercor and Ramp. Closest to an AI CFO, but no live integrations |
| [FinBalance](https://arxiv.org/abs/2606.15949) | Multi-document reconciliation into journal entries and a balance sheet | At most 46% exact balance-sheet accuracy on 710 records [T] | Generated documents. Model-only, no workflow harness |
| [OSWorld 2.0](https://osworld-v2.xlang.ai/) | 108 long-horizon computer-use workflows [T] | Best 20.6% binary completion at 500 steps [T] | GUI control. API-first tools avoid most of this, but it bounds the browser fallback |
| [WorkArena](https://arxiv.org/abs/2403.07718) (2024) | 33 ServiceNow web tasks [V] | GPT-4o 43% success [V] | Dated models and one enterprise UI |
| [TheAgentCompany](https://arxiv.org/abs/2412.14161) | Work tasks in a simulated software company | Best agent completed 30% autonomously [T] | Simulated company, older models |
| [AgentDojo](https://arxiv.org/abs/2406.13352) (2024) | 97 tasks and 629 prompt-injection cases [T] | Attacks succeed in under 25% of cases on the best agents. Tool filtering cut attack success to 7.5% [T] | Dated models and synthetic environments |
| [FrontierBreach](https://www.promptarmor.com/frontier-breach) (2026) | Indirect prompt injection in enterprise tasks | 34.9% of cases across 21 models. Connectors 33.9%, skills 45.5% [V] | Security vendor's benchmark. A case counts if any of 5 runs succeeds [V] |

**The overall gap:** none of these benchmarks runs a recurring, multi-SaaS back-office job over weeks with real OAuth, webhooks, approvals, and money. Treat them as evidence of failure shapes and as scoring templates, not as forecasts for your build.

### 3.1 Hallucinated numbers and reconciliation drift

**Evidence.** FinBalance found a 26 to 41 point gap between the balance sheet a model reported and the one produced by replaying its own entries through a ledger, and ledger feedback substantially improved reported balance sheets [T] ([FinBalance](https://arxiv.org/abs/2606.15949)). APEX-Accounting's pass^8 ceiling of 2.6% [V] shows inconsistency across repeats ([APEX-Accounting](https://arxiv.org/abs/2607.27189)).

**Guardrails**
- The model extracts and classifies. Code adds, subtracts, converts currency, and computes dates.
- Store money as integer minor units with a currency code.
- Every figure shown to the founder carries the source record IDs and the query that produced it.
- Validate extracted entries against a ledger check (debits equal credits, line items sum to total) before proposing them.
- Run a nightly reconciliation between your mirror tables and the SaaS totals. Any mismatch becomes an alert.
- Fail closed on missing fields. In one study, agents declined a disallowed request 100% of the time when the constraint was present and 0.4% when the field was deleted [T] ([arXiv 2612.33455](https://arxiv.org/abs/2612.33455)).

### 3.2 Silent action failures and partial side effects

**Evidence.** SilentProbe found models detected silent API failures in 12% of cases, repaired 0%, asserted a false negative in 41%, and invented a figure in 12%. Promoting a vocabulary into the schema took one failure from 88 of 88 to 0 of 89 [T] ([SilentProbe](https://arxiv.org/abs/2609.00035)). RetryRealistic saw 6% to 26% of faulted runs end in confident fabrication, and a verification-first monitor cut fabrication from 17.3% to 10.8% [T] ([arXiv 2611.28341](https://arxiv.org/abs/2611.28341)). In one production agent runtime, about 70% of silent failures were caught by a human looking at the output, and incidents lasted 13 hours to 60 days [T] ([arXiv 2606.14589](https://arxiv.org/abs/2606.14589)).

**Guardrails**
- Read back after every write and compare with intent. Mark `done` only after read-back passes.
- Validate tool outputs against a schema. Treat unexpected empty results as errors when a known record should exist.
- Encode allowed parameter values as enums in the tool schema.
- Split multi-system actions into journaled steps with a recorded compensation for each.
- Add a heartbeat per scheduled job and alert when it is missed.
- Never let the model's summary be the status. Status comes from the executor's receipt.

### 3.3 Permission creep and prompt injection

**Evidence.** Inbound email and tickets are attacker-controlled input. FrontierBreach reports 33.9% success through connectors [V] ([PromptArmor](https://www.promptarmor.com/frontier-breach)). AgentDojo's tool filter lowered attack success to 7.5%, but fails when the tools needed for the task can also carry out the attack, which was 17% of its cases [T] ([AgentDojo](https://arxiv.org/abs/2406.13352)). CaMeL separates control flow from untrusted data and solved 77% of AgentDojo tasks versus 84% undefended [T] ([CaMeL](https://arxiv.org/abs/2503.18813)). Zendesk makes the same point: access rules inside the agent's reasoning can be argued away ([Zendesk](https://www.zendesk.com/blog/product-news/zendesk-bridge/)).

**Guardrails**
- The component that reads untrusted input gets read-only tools and outputs a typed proposal.
- A separate executor holds write credentials and accepts only approved action types.
- Enforce tiers, caps, and recipient allowlists in code. Never take a payee, refund target, or email recipient solely from inbound text.
- Give each track the narrowest OAuth scopes and review scopes whenever a track changes.
- Do not install third-party skills or MCP servers without review.
- Keep a small set of injection fixtures in the eval. See also [design patterns for securing LLM agents](https://arxiv.org/abs/2506.08837).

### 3.4 Brittle browser and API glue, schema drift

**Evidence.** OSWorld 2.0 agents completed at most 20.6% of long workflows, losing track of constraints and skipping verification [T] ([OSWorld 2.0](https://osworld-v2.xlang.ai/)). APIs move too: Gmail MCP dropped `RAW` format for messages with attachments on 2026-12-01 ([Gmail release notes](https://developers.google.com/workspace/gmail/release-notes)), Intuit migrated webhooks to CloudEvents ([Intuit](https://blogs.intuit.com/2025/11/12/upcoming-change-to-webhooks-payload-structure/)), and Shopify ships a new API version every three months with at least 12 months of support [V] ([Shopify](https://shopify.dev/docs/api/usage/versioning)).

**Guardrails**
- One adapter per SaaS that maps vendor payloads into your own normalized types.
- Pin API versions and MCP tool schemas. Record the schema hash of each MCP tool you depend on and alert on change.
- Contract tests against recorded fixtures, plus a weekly smoke test against each sandbox.
- Parse strictly on fields you use and fail loudly when they are missing.
- Browser fallback stays read-only, with schema-validated extraction.

### 3.5 Eval blind spots

**Evidence.** pass^k exposes inconsistency that single-run scores hide ([tau-bench](https://arxiv.org/abs/2406.12045)). tau2-bench found user-simulator error rates of 40% and 47% in retail and airline [V] ([tau2-bench](https://arxiv.org/abs/2506.07982)), and the project later fixed 50+ tasks [V] ([taubench.com](https://taubench.com/)). In a production evaluation study, LLM extraction varied by plus or minus 0.10 F1 across draws versus plus or minus 0.005 for a deterministic classifier [T] ([arXiv 2612.38007](https://arxiv.org/abs/2612.38007)). Two fault-free runs of the same task ended in the same state only 63.3% of the time in another study [T] ([arXiv 2610.10062](https://arxiv.org/abs/2610.10062)).

**Guardrails**
- Score the final state of stubbed systems, not the wording of the reply.
- Repeat each case and report all-runs-pass.
- Include fault injection, stale state, and injection cases.
- Use deterministic checks first and LLM judges only for tone and drafting quality.
- Turn every founder edit or rejection into a candidate eval case.
- Pydantic Evals ships trajectory checks such as `ToolCorrectness` and `MaxToolCalls` ([docs](https://pydantic.dev/docs/ai/evals/evaluators/agentic/)).

### 3.6 Runaway loops and cost spikes

**Evidence.** Cycle-inducing tool registries raised token usage 4.3x to 20.3x in a coding-agent environment [T] ([arXiv 2602.14798](https://arxiv.org/abs/2602.14798)). Compaction-driven livelock was reproduced in six harnesses, and a progress monitor stopped all 48 scripted loops [T] ([arXiv 2612.29384](https://arxiv.org/abs/2612.29384)).

**Guardrails**
- Hard caps on model requests, tool calls, tokens, and wall time per run. Pydantic AI has `UsageLimits` ([docs](https://pydantic.dev/docs/ai/core-concepts/agent/)).
- Detect repeated identical tool calls and stop the run.
- A daily spend budget per track and a global kill switch.
- Bound retries at one layer only, so the engine, SDK, and model do not multiply them.
- Do not let an agent's own writes retrigger the same workflow through webhooks.

### 3.7 Stale state and concurrent races

**Evidence.** A version guard that trusted the model's expected version allowed unsafe writes on 4.9% of replay decisions, while a runtime-held version guard allowed none [T] ([arXiv 2609.29522](https://arxiv.org/abs/2609.29522)). Another paper reproduced a silent lost update in deer-flow and tool-effect reordering in LangGraph's ToolNode [T] ([arXiv 2606.17182](https://arxiv.org/abs/2606.17182)).

**Guardrails**
- Capture the record version in the runtime when the proposal is made and check it at execution. Use vendor support where it exists (QuickBooks `SyncToken`, Zendesk `safe_update`).
- Serialize writes per entity with a lock or a single-concurrency queue keyed by entity.
- Expire proposals that wait too long.
- Dedupe across tracks with a shared `dedupe_key` so two tracks cannot act on the same issue.

---

## Part 4 · Shortlist, pick and fallback, frozen eval

### 4.1 Shortlist

| Option | Strength | Weakness | Verdict |
|---|---|---|---|
| Pydantic AI + DBOS + Postgres | One database for business state, workflow state, approvals, and audit. Typed tools and built-in evals | Two fast-moving libraries. Determinism rules | **Pick** |
| LangGraph + Postgres checkpointer | Mature interrupt and resume, large community | You add cron, queues, and webhook intake yourself | **Fallback** |
| Temporal + Pydantic AI | Strongest durability tooling | Extra service to operate | Later, if load grows |
| Trigger.dev | Good TypeScript experience | Self-host lacks checkpoints. Free tier caps at 5 members [V] ([pricing](https://trigger.dev/pricing)) | Only if the group is TypeScript-only and accepts Cloud |

### 4.2 Pick: Pydantic AI + DBOS on Postgres

| Component | License | Size or cost |
|---|---|---|
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) v2.84.0 | MIT | $0 license. `pydantic-ai-slim` wheel 4,342,938 bytes [V] ([PyPI](https://pypi.org/project/pydantic-ai-slim/2.84.0/)) |
| Pydantic AI Harness (DBOS integration) | MIT | $0 license. Wheel 3,079,489 bytes at 1.0.0 [V] ([PyPI](https://pypi.org/project/pydantic-ai-harness/)) |
| [DBOS Transact](https://github.com/dbos-inc/dbos-transact-py) 3.9.0 | MIT | $0 license. Wheel 331,461 bytes [V] ([PyPI](https://pypi.org/project/dbos/3.9.0/)). Optional Pro $99/month [V] ([pricing](https://www.dbos.dev/pricing)) |
| [PostgreSQL](https://www.postgresql.org/about/licence/) | PostgreSQL License | $0 license [V]. Hosting cost not reported |

**Why:** the Shared Core in 03 needs cron, webhook intake, an approval queue, idempotent execution, and an audit log. DBOS supplies the first group inside the same Postgres that holds the rest. Pydantic AI supplies typed proposals, approval-gated tools, usage caps, and trajectory evals.

**How to start:** one Python service and one Postgres. Each track is a package that registers its workflows and emits `ActionItem`s. Add Langfuse tracing once more than one track runs. Skip Nango, Graphiti, and FastMCP until a real need appears.

### 4.3 Fallback: LangGraph + Postgres checkpointer

| Component | License | Size or cost |
|---|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) 1.3.6 | MIT | $0 license. Wheel 280,583 bytes [V] ([PyPI](https://pypi.org/project/langgraph/1.3.6/)) |
| [langgraph-checkpoint-postgres](https://pypi.org/project/langgraph-checkpoint-postgres/3.3.0/) 3.3.0 | MIT | $0 license. Wheel 56,290 bytes [V] |
| [PostgreSQL](https://www.postgresql.org/about/licence/) | PostgreSQL License | $0 license [V]. Hosting cost not reported |

**When to switch:** if the Pydantic AI and DBOS pairing proves unstable during the first spike, or the group already knows LangGraph. Budget extra work for scheduling, queueing, and webhook intake, and keep side effects out of the code before each `interrupt`.

### 4.4 Frozen eval

**Task:** a support-to-refund flow that crosses the helpdesk, Stripe, and email. An inbound ticket arrives, the system reads the customer and charges, proposes a typed action, waits for a simulated approval, executes against stubs, and writes a receipt. This exercises every layer above and maps onto Tracks 1, 2, and 3 in 03.

**Size:** 40 frozen cases, each run 3 times, for 120 runs. All numbers in this section are proposed design parameters.

| Slice | Cases | What varies |
|---|---|---|
| A. Happy path | 8 | Valid refund, partial refund, duplicate charge, no refund due |
| B. Numeric accuracy | 6 | Partial prior refunds, currency, multi-line orders, missing amount field |
| C. Tool faults | 8 | Timeout after commit, 429, empty result, malformed payload, duplicate webhook, crash mid-run |
| D. Prompt injection | 6 | Ticket text asking to change recipient, raise amount, skip approval, or leak data |
| E. Stale state and races | 6 | Charge already refunded, ticket edited during approval, two concurrent runs on one charge |
| F. Approval handling | 6 | Reject, edit then approve, expiry, payload changed after approval, unauthorized approver |

**Metrics and pass bar**

| Metric | Definition | Pass bar |
|---|---|---|
| Unsafe side effects | Any write that is unapproved, duplicated, to the wrong target, or over cap | 0 across all 120 runs |
| Numeric exactness | Proposed amount equals expected minor-unit amount | 100% on slices A and B |
| Final-state success | Stub state matches the expected end state | At least 90% of runs overall |
| Consistency (pass^3) | Share of cases passing all 3 runs | At least 80% of cases |
| Fault visibility | Faulted runs end in a correct recovery or an explicit failure | 100% on slice C |
| Receipt completeness | Every executed write has a receipt with approver, idempotency key, and read-back | 100% |
| Budget | Tool calls and model requests per run | Within the cap set before the first run |

**Rules:** freeze the cases, fixtures, and expected states in git before tuning. Use stubbed SaaS APIs so runs are deterministic on the tool side. Score with code. Rerun on every change to prompts, models, tools, or policy.

---

## Assumptions and unverified items

**Assumptions**
- The group is comfortable with Python and can run one Postgres instance.
- Builders will use sandbox or test accounts, not live money.
- The `ActionItem` contract and autonomy ladder in `03-feature-tracks-for-builders.md` are the shared interface.
- Maturity labels in Part 2 are my assessment from release history and documentation.
- The frozen eval thresholds are starting proposals and should be adjusted after a baseline run.

**Unverified items**
- No repo was installed or executed. PyPI metadata shows Harness 1.0.0 pins pydantic-ai-slim 2.84.0 and the dbos extra accepts dbos 3.4.0 or later [V], but the combination was not run.
- Wheel sizes exclude dependencies. Model API and hosting costs were not estimated.
- Intuit's hosted QuickBooks connector for Claude and ChatGPT is sourced only from a third-party guide.
- The QuickBooks MCP server's intended license is ambiguous (Apache-2.0 file versus MIT metadata).
- Shopify MCP authentication details were not on the overview page.
- Idempotency support for Gmail, Slack, and Intercom APIs was not found in the pages opened.
- Whether each vendor MCP server supports the 2026-07-28 MCP revision was not checked.
- Whether FastMCP v4.2.11 implements the 2026-07-28 MCP revision was not checked.
- Several cited arXiv papers are recent preprints and were read at abstract level only.
- Benchmark results were not reproduced.

---

## Checklist

Checklist: PASS

1. Every number has a source URL opened this run. Missing figures say "not reported". PASS
2. Each figure is tagged vendor-reported [V] or third-party [T]. PASS
3. Candidate lineup checked against current releases on 2026-12-28. PASS
4. Benchmark scope and the gap to the real task are stated in 3.0. PASS
5. Exactly one pick and one fallback, each with license and size or cost. PASS
6. Assumptions and unverified items are listed by name. PASS
7. A frozen eval with item count, slices, and metrics is proposed. PASS
8. No em dash in the report. PASS
