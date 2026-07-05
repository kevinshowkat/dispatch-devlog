<p align="center">
  <img src="media/hero.png" alt="Dispatch — a control plane for AI-assisted customer acquisition" width="820" />
</p>

# Dispatch

**A control plane for AI-assisted customer acquisition**, built for a client. Dispatch is a codename — the real name isn't mine to use. Their business; I build the software.

> In production · revenue-generating · ~73k lines of TypeScript · 570 commits since April 2026

One controlled workflow, not an agent swarm. LLM-powered steps run behind deterministic compliance rules, human approval gates, and suppression lists, with attribution from first touch to signed application. This repo is the engineering devlog; the app itself is private.

## Stack

| Layer | |
|---|---|
| App | Next.js + TypeScript on Vercel. Owner dashboard rebuilt from multi-second aggregate reads to sub-second loads. |
| Data | AWS RDS Postgres behind a Lambda read/write bridge — the app holds no database credentials. Paged read contract with row and byte budgets. |
| LLM | Bounded steps (campaign brief, strategy, composition) with a fixed per-campaign call budget and deterministic fallbacks. Gemini search for prospect discovery. |
| Ops | Event contracts as the authoritative source, idempotency and reconciliation rules, a projection contract for owner-facing metrics, human approval gate before any send. |

## Notes

- [Control plane, not agent swarm](notes/control-plane-not-agent-swarm.md) — why one boring workflow with bounded LLM steps beats twelve independent agents for a revenue system.
- [The bridge is a contract](notes/the-bridge-is-a-contract.md) — how "retry with a smaller limit" became a paged read contract with row and byte budgets.

---

Kevin Showkat · [GitHub](https://github.com/kevinshowkat) · [LinkedIn](https://www.linkedin.com/in/kshowkat/) · [showkatkevin@gmail.com](mailto:showkatkevin@gmail.com)
