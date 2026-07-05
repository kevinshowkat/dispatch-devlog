# Control plane, not agent swarm

*Why one boring workflow with bounded LLM steps beats twelve independent agents for a revenue system.*

## The temptation

Dispatch (a codename) is customer acquisition for a client's business: find prospects, compose outreach, send, follow up, attribute signed applications. In 2026 the default architecture pitch for this is a swarm — a researcher agent, a copywriter agent, a scheduler agent, all passing messages.

We wrote the opposite into the architecture doc on day one: one controlled workflow with LLM-powered steps. The system still has every agentic ingredient — a goal (signed applications), state (lead graph, campaigns, suppression lists, outcomes), tools, policies, decisions, feedback — but control flow is deterministic code, not model judgment.

## What the LLM is allowed to do

Each campaign gets a fixed call budget — 5–8 LLM calls before launch. Normalize the brief. Plan strategy and offer. Compose messages. That's the perimeter. Everything with compliance or money consequences is deterministic:

- **Program and compliance rules** are a rule engine, not a prompt. The model never decides what's allowed to be claimed or who's allowed to be contacted.
- **Suppression lists** are enforced in code, on every path.
- **Nothing sends without human approval.** The gate is a step in the workflow, not a line in a policy doc.
- Every LLM step has a deterministic fallback, so the pipeline runs end to end with zero API keys — which is also what makes it testable.

## Events, idempotency, projections

The operational core is unglamorous and load-bearing:

- **Event contracts are the authoritative source.** Sends, deliveries, clicks, signups are recorded as events with defined shapes; everything else derives from them.
- **Idempotency and reconciliation rules** make retries and replays safe — an outreach system lives on flaky externals (email providers, webhooks), so every write has to tolerate happening twice.
- **The owner dashboard reads a projection contract**, not ad-hoc queries. Owner-facing numbers (deliveries, clicks, signed applications, cost) have defined derivations, so "why does this number say X" always has an answer.

## Why this shape

Because the failure modes of a swarm are unacceptable here. A creative-but-wrong research agent wastes tokens; a creative-but-wrong outreach system emails someone on a suppression list or misstates an offer. The LLM adds value where language is genuinely the problem — reading a brief, writing a message — and code owns everything where being deterministic *is* the feature.

It's also why the system could go to production quickly and stay there: bounded calls mean bounded cost, deterministic fallbacks mean testable pipelines, and the approval gate means the blast radius of any model mistake is one rejected draft.
