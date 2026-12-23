# Recycled Plastic Food-Contact Register (EU 2026/2376)

Standalone Telesherpa industry skill for configuring and operating a compliance and
evidence-chain register for recycled plastic food-contact materials under **Commission
Regulation (EU) 2026/2376** (amending Regulation (EU) 2022/1616, in force since
18 November 2026).

## Why this exists

Regulation (EU) 2026/2376 turns recycled-plastic food-contact documentation into a
continuous B2B chain with hard operational gates:

- **Four chained declarations** (**Part P** for pre-processors, **Part A** for recyclers,
  **Part B** for converters, **Part C** simplified downstream declaration) — no valid
  declaration, no goods-in acceptance (Art. 5a(3), Art. 7(1a)).
- **Live installation status risk:** batches are only compliant if the decontamination
  installation's Union Register status (`RIN`) was `newly registered`, `being established`,
  or `active` at manufacture (Art. 4(8)). Recyclers that miss the 6-month confirmation
  switch to `inactive` automatically after 30 working days (Art. 26a(1)(b)).
- **Cumulative 1% (w/w) additive budget** across all subsequent Declaration C stages per
  plastic part (Art. 29(4), Annex III Part C 2.4.4).
- **Customs release condition** for 13 CN code lines covering rPET waste, resin, bottles,
  sheets/films, packaging, and tableware/kitchenware (Art. 5a(7), Annex I Table 6).
- **Tight transition deadlines:** **18 February 2027** (legacy A/B templates expire) and
  **18 May 2027** (grace period without P/C expires), plus a **10-working-day** authority
  production deadline and **5-year** batch record retention.

## Who it is for

- **Self-service operators:** pre-processors, recyclers, converters, food packers, and
  importers of recycled plastic food-contact materials in the EU, EEA, and Switzerland
  (EU export).
- **Optional multi-client use:** compliance consultants operating one isolated scope per
  client.

## Included files

- `SKILL.md` — complete step-by-step configuration and operating instructions via `mcp.telesherpa.com`.
- `cn-codes-annex-i-table-6.csv` — starter CSV with all 13 customs CN code lines (Annex I Table 6), ready for `upload_staging_csv`.
- `polymer-types.csv` — starter CSV with all 9 Annex III polymer codes and ISO 12418-2:2012 PET thresholds, ready for `upload_staging_csv`.

## How it works with Telesherpa

You bring your own AI agent connected to `mcp.telesherpa.com`. Telesherpa provides:

1. **Isolated scopes** for working data, external supplier form intake, and 5-year
   read-only archiving.
2. **Seven typed entities** (`businessOperator`, `decontaminationInstallation`,
   `plasticBatch`, `complianceDeclaration`, `finishedProduct`, `customsShipment`,
   `serviceOrder`) linked into a verifiable evidence graph (`onto_object_graph`).
3. **Simple, agent-driven RIN checks** at goods-in and every 6 months against the EU Food
   & Feed Information Portal (`statusCheckedAt` + `sourceUrl`) — no external connector
   setup needed.
4. **Supplier web forms** for collecting Declarations P/A/B/C and signed PDFs without
   exposing internal formulations.
5. **10-working-day authority export** (JSON/CSV tables + linked PDFs) with named human
   QA sign-off.

## Quick start

1. Connect your AI agent to `mcp.telesherpa.com` and load `telesherpa-ontology-platform`.
2. Load `SKILL.md` from `industry-solutions/recycled-plastic-food-contact-register/`.
3. Let your agent create the scope, object properties, links, supplier web form, triggers,
   and start cards, import the two starter CSVs via `upload_staging_csv`, and run the
   8-point verification checklist.
4. Onboard your active suppliers, RINs, and declarations ahead of **18 February 2027** and
   **18 May 2027**.

## Boundary

Telesherpa manages the compliance data model, evidence chain, checks, and audit trail.
Official EU register filings (Art. 24a), laboratory testing, customs declarations, and
binding legal sign-offs remain with your team and responsible experts.
