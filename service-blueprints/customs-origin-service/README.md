# Customs origin service — Service Blueprint 1

Part of [Service Blueprints](../README.md) in `skill-telesherpa-com`.

Exporters in the EU and Switzerland have to prove preferential origin with supplier
declarations, bills of materials and list rules — every year, for every product, with
declarations that expire. This blueprint lets a customs consultant, export advisor or small
AI agency run that work as a **recurring service** on Telesherpa, operated by their own AI
agent through `mcp.telesherpa.com`.

## Why a service blueprint

The video [The Next $1 Trillion Company Won't Be an App. Build This Instead](https://www.youtube.com/watch?v=xJez8S34Ebk)
describes the shift from selling tools to selling finished, checked results. Its fourth test:
"can AI do most of the job while you check the result and put your name on it?" — and:
"AI can do the work. It can't take the blame." This blueprint is built around exactly that
split: the agent does the reading, linking and deadline tracking; the consultant signs off.

## What the provider gains

- **More clients with a small team** — the agent handles document review, linking and expiry watch.
- **Recurring revenue** — sell a signed-off origin status per cycle, not hours.
- **Liability backing** — full audit trail in the Graph Explorer, documented evidence chain, read-only client archive.
- **Ready to start** — no software development; optionally publish your own extension on the Telesherpa marketplace with revenue share.
- **Data sovereignty** — hosted in Germany, GDPR-compliant: a strong argument with demanding European clients.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | agent instructions: scopes, data model, automation, run, checks |
| `README.md` | this overview |

## Prerequisites and quickstart

1. Connect your AI agent to `mcp.telesherpa.com` and load [telesherpa-ontology-platform](../../telesherpa-ontology-platform/SKILL.md).
2. Load `SKILL.md` and tell the agent: "Set up the customs origin service for client <name>."
3. Import BOMs, supplier lists and declaration PDFs.
4. Review the first pre-check and sign off the first cycle.

Customs filings and legal advice stay with the consultant.
