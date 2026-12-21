---
name: customs-origin-service
description: Use when an agent sets up or runs a recurring customs preferential-origin service on Telesherpa for a service provider (customs consultant, export advisor or small AI agency) — one working scope per client plus an optional read-only archive scope, objects for client, finished products, bill-of-materials positions, suppliers, supplier declarations and origin rules, a serviceOrder per review cycle with AI pre-check and named human sign-off, and expiry monitoring of long-term supplier declarations. Also use when extending or auditing such a workspace.
version: "0.1"
author: Telesherpa
license: MIT
platforms: [linux, macos, windows]
---

# Customs origin service (Telesherpa service blueprint 1)

**Location in the repo:** `service-blueprints/customs-origin-service/` — the first
blueprint of the series [Service Blueprints](../README.md).
Load the platform skill first ([telesherpa-ontology-platform](../../telesherpa-ontology-platform/SKILL.md));
this skill assumes you can register, authenticate and call MCP tools on `mcp.telesherpa.com`.

**Who runs this:** a service provider who sells a *verified result* — "your preferential
origin is documented and signed off" — to exporting clients on a recurring basis. The
provider brings their own AI agent; Telesherpa holds the data model, the evidence chain,
the deadlines, the audit trail and the sign-off. Telesherpa does not supply the AI.

**Language:** this file is English because agents read it. Answer the provider and their
clients in their language. Keep tool names, JSON keys and option values verbatim.

## Search terms / Also known as

preferential origin, supplier declaration, long-term supplier declaration, origin
calculation, EUR.1, REX, origin declaration on invoice, PEM convention, customs
consultant software, Lieferantenerklärung, Langzeit-Lieferantenerklärung,
Präferenzkalkulation, Warenursprung, Ursprungsnachweis, Zollberater.

## Legal frame (reference only — the human consultant decides)

| Topic | Rule | Source |
|---|---|---|
| Supplier declarations (EU) | Implementing Regulation (EU) 2015/2447, Art. 61 ff.; wording in Annex 22-15 (single) and 22-16 (long-term) | Regulation; zoll.de |
| Long-term supplier declaration | Validity up to 24 months from the start date; supplies older than 12 months need a single declaration | zoll.de, "Langzeit-Lieferantenerklärung" |
| Record keeping | Union Customs Code Art. 51: at least three years for customs controls; national rules may require longer | Regulation (EU) 952/2013 |
| Switzerland / PEM | Revised PEM rules in force since 1 Jan 2025; since 1 Jan 2026 only the revised rules apply where an FTA refers dynamically to PEM | BAZG, "Revidiertes PEM-Übereinkommen" |

Store these as `originRule` objects with a `sourceUrl`; never hard-code a legal value
into a trigger without the consultant confirming it at intake.

## Architecture: one client, one scope

| Scope | Content | Rights |
|---|---|---|
| `<client>-origin` (working) | all objects below, open serviceOrders | provider team write; client optional read |
| `<client>-origin-archive` (optional) | signed-off review cycles, copies of reports and declarations | read-only after transfer |

Create scopes with `ontouser_scope_create`; set rights with `ontouser_team_set_scope_rights`
and `ontouser_team_set_write_scope`. Never mix two clients in one scope.

## Data model

| Type | Key properties |
|---|---|
| `clientCompany` | name, country, EORI, REX number (if any), contact role |
| `finishedProduct` | article number, HS/CN code, target markets/agreements, `calcStatus` (`open` / `preferential` / `nonPreferential`), ex-works price |
| `bomPosition` | quantity, value, HS code, `originStatus` (`originating` / `nonOriginating` / `unknown`) |
| `supplier` | company name, country, business contact (role mailbox) |
| `supplierDeclaration` | `declarationKind` (`single` / `longTerm`), `validFrom`, `validTo`, covered agreements/countries, uploaded original PDF, `reviewStatus` (`unchecked` / `valid` / `deficient` / `expired`) |
| `originRule` | agreement, HS heading, list rule text, `sourceUrl` |
| `serviceOrder` | `orderKind` (`originReview` / `declarationRenewal`), period, `dueDate`, `orderStatus` (`open` / `closed`), AI pre-check report, findings, `signedOffBy`, `signedOffAt`, `result` (`approved` / `rejected`), decision reason |

Typed links (create definitions with `onto_link_create_def`, instances with `onto_object_create_link`):
`finishedProduct —hasPosition→ bomPosition`, `bomPosition —suppliedBy→ supplier`,
`bomPosition —provenBy→ supplierDeclaration`, `finishedProduct —governedBy→ originRule`,
`serviceOrder —concerns→ finishedProduct | supplierDeclaration`, `clientCompany —owns→ finishedProduct`.

Types and properties: `onto_property_def_create`, `onto_type_show` to read back.

## Automation

- **Expiry watch:** trigger (`onto_trigger_create`) plus function (`onto_function_create`)
  that opens a `serviceOrder` with `orderKind=declarationRenewal` 60 days before
  `validTo` and notifies the consultant again at 30 days (`ontouser_notification_send`).
- **Gap watch:** when a `bomPosition` has no valid `provenBy` link, or a BOM changes,
  open an `originReview` order for the product.
- **Views:** overdue orders, declarations expiring from `{today}` to `{today+60}`,
  products with `calcStatus=open` (`onto_interface_create_def`, start cards via `onto_startcard_save`).

## Recurring run (end to end via MCP)

1. **Onboarding:** create scopes, `clientCompany`, `originRule` objects agreed with the consultant.
2. **Import:** BOMs and supplier lists via `onto_import_analyze` / `onto_import_run_source`
   (or `upload_staging_csv`); attach declaration PDFs with `upload_file_to_object`;
   read them back with `get_document` / `onto_file_structured`.
3. **AI pre-check (provider's own agent):** compare declaration content with BOM positions
   (supplier, goods, period, agreements), set `reviewStatus`, link the evidence chain,
   write the pre-check report and findings into the open `serviceOrder` (`onto_object_update`).
   Inspect the chain with `onto_object_graph`.
4. **Human sign-off:** the named consultant reviews the exceptions, sets `result`,
   `signedOffBy`, `signedOffAt`, decision reason, and adds a signed comment
   (`onto_object_addcomment`). Only then `orderStatus=closed`. The agent never signs off.
5. **Report and archive:** export the review report (`onto_report_csv` / `onto_report_json`),
   copy the signed cycle into the archive scope.
6. **Monitoring:** expiry and gap watch keep running until the next cycle.

## Boundary

| In Telesherpa | Outside Telesherpa |
|---|---|
| data model, evidence chain, deadlines, AI pre-check results, audit trail, sign-off record, archive | customs filings (ATLAS, Passar/e-dec), issuing EUR.1 or origin declarations, binding legal advice, professional liability of the consultant |

## Before you claim anything — the checks

| # | Check | Query |
|---|---|---|
| 1 | Both scopes exist per client, you are manager | `ontouser_scope_index` |
| 2 | Types carry the properties above | `onto_type_show` |
| 3 | Link definitions exist | `onto_link_index` |
| 4 | Trigger and function present | `onto_trigger_index`, `onto_function_index` |
| 5 | One product shows a complete chain to a declaration PDF | `onto_object_graph` |
| 6 | One closed order shows a named human sign-off and a comment | `onto_object_show` |

A status message quotes the read-back values; "everything is set up" is not a status.
