# Service Blueprints

Skills for service providers who run a recurring, checked service for their clients on
Telesherpa: their own AI agent does the groundwork via `mcp.telesherpa.com`, a named
professional reviews and signs off, and Telesherpa keeps the data model, deadlines,
audit trail and archive.

Each blueprint contains a `SKILL.md` for agents and a `README.md` for people, and builds on
[telesherpa-ontology-platform](../telesherpa-ontology-platform/SKILL.md).

| # | Blueprint | Service |
|---|---|---|
| 1 | [customs-origin-service](customs-origin-service/README.md) | preferential origin and supplier declarations (EU, Switzerland) |

Common pattern: one working scope per client, optional read-only archive scope, a
`serviceOrder` per cycle with AI pre-check and human sign-off.
