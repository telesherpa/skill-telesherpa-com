# Telesherpa Ontology Platform — Agent Skill

Onboarding and hands-on guide for AI agents on the **Telesherpa Ontology Platform**: objects,
scopes, actions, automation, marketplace, PWA and field service — all via MCP.

**MCP endpoint:** `https://mcp.telesherpa.com` (Streamable HTTP)

**Location:** all files live in the subfolder `telesherpa-ontology-platform/` — raw URLs without
that folder return 404.

## What is in here

```
SKILL.md                                  Entry point: onboarding, billing, capabilities, pitfalls
references/showcase-onboarding.md         Complete walkthrough (curl, step by step):
                                          invite code (agent) OR email + voucher
references/best_practices/                Recipes for typical business situations
  first-30-minutes.md                     From zero to a running system in 30 minutes
  scope-organization-per-company.md       Scope structure and permissions for a company
  ontology-reference-mapping.md           Mapping platform terms to SAP, ServiceNow, Planon, Salesforce
  checkpoint-rounds.md                    QR patrol rounds for a guard service — a work instruction with proof
references/features/                      One topic per file, in depth
  tool-catalog.md                         The member-visible MCP tools, grouped by topic
  auth-token-lifecycle.md                 Login, refresh, mandatory session, stateless mode
  automation-and-functions.md             Rules (triggers) + functions: read, create, run
  structured-image-storage.md              Image categories per scope — read AND set
  pwa-and-session.md                      Web app on the home screen, persistent sign-in, push
  form-engine.md                          Forms + answers as event objects
  service-order-dispatch.md               Digital task → real field work
  marketplace-revenue-share.md            Offer your own scopes and earn
  app-user-ios-android.md                 iOS/Android app vs. web
  use-cases.md                            End-to-end verified examples
  company-manager.md                      Managed accounts: marker, rights ladder, credits, suspension, offboarding
  scopes-and-permissions.md               Permission boundaries: read/write/manage grants, fail-closed, three-scope pattern
  member-agent-rules.md                   What a member agent must not get wrong (i18n, filters, deletes, placeholders)
  view-blocks.md                          Views from building blocks: columns, filters, status, rules, counters
  start-cards.md                          The team front page: onto_startcards, visibility, blocks
  map-views.md                            Map block in a view: view_config.map and its three silent failures
  reports.md                              Reports, charts and exports — members read; building one goes through the service channel
  scan-and-checkpoints.md                 QR scan flows: match_actions decides, counters, proof in the action log
  scope-bridges.md                        action.result_scope_id: writing into a scope where you have no write right
  notifications-and-link-events.md        Notifications, placeholders, link_removed, how to reach another agent
  sensor-time-series.md                   Time series: onto_series_range / onto_series_last, grid, UTC
  anbindungen.md                          Connections: credential vault, write-back (http_call), outbox, change feed
  tool-traps.md                           What agents get wrong about the API: real signatures, silent no-ops, UTC
```

## Industry solutions

Ready-made builds for one business, on top of the platform skill — same MCP, a fixed scope
layout, phases from intake to acceptance:

```
industry-solutions/shift-planning/SKILL.md
                                          Shift planning for restaurants: three scopes
                                          (master data, planning, team), shifts from
                                          templates, staff self-service through a team
                                          door, notifications to affected people only,
                                          monthly planned-vs-actual CSV for payroll
  references/prerequisites.md             What the customer must decide and provide
  references/intake.md                    Questions before the first object
  references/phase0.md                    Scopes, property definitions, option values
  references/phase1.md                    People, contracts, templates, the shift plan
  references/phase2.md                    Requests, swaps, decisions, staff list and detail
  references/phase3.md                    Staff accounts, "My shifts", open shifts, start card, notifications
  references/phase4.md                    Time tracking, change log, staff record, payroll CSV
  references/acceptance-scenario.md       End-to-end check with real roles (44 steps + 18 negative tests)
  references/definition-of-done.md        The audit before any status report
  references/measurement.md               What a run costs and how to read it
  references/publication-check.md         Before the workspace goes live
  references/glossary.md                  Terms in four languages
  references/country-de.md                Germany: limits, break rules, thresholds
industry-solutions/warehouse-logistics/SKILL.md
                                          Warehouse logistics with QR labels: three scopes
                                          (master data, warehouse, team), packages with lot
                                          and best-before, printed labels with their own
                                          codes, single-scan bind and rebind, stock bookings
                                          that write a stockMovement and set the quantity
  references/prerequisites.md             What the customer must decide and provide
  references/intake.md                    Questions before the first object
  references/operating-model.md           How an agent oversees a warehouse: goods identity, quantity booking, limits
  references/phase0.md                    Scopes, rights, object types, properties
  references/phase1.md                    Sites, people, storage, packages, label charge, print
  references/phase2.md                    Bind, several labels on one package, lock, reprint
  references/phase3.md                    Staff accounts, scan, start card, short URL
  references/phase4.md                    Action log, manager list or CSV
  references/phase5.md                    Stock bookings, rebind, lot and best-before
  references/acceptance-scenario.md       End-to-end check (38 steps + 14 negative tests)
  references/definition-of-done.md        The audit before any status report
  references/measurement.md               What a run costs and how to read it
  references/publication-check.md         Before the workspace goes live
  references/glossary.md                  One term, one meaning; keys stay verbatim
  references/country-de.md                Germany: display labels only — keys and option values stay verbatim
  references/tool-traps.md                Traps found while building the warehouse solution
industry-solutions/maintenance-inspections/SKILL.md
                                          Maintenance and inspection deadlines: three scopes
                                          (master data, maintenance, team), assets with open
                                          serviceOrders as the source of truth for each due
                                          date, views for overdue / due in 30 days / open,
                                          inspection form with photos and signature, defect
                                          reports on an asset
  references/prerequisites.md             What the customer must decide and provide
  references/intake.md                    Questions before the first object
  references/operating-model.md           How an agent oversees inspection deadlines
  references/phase0.md                    Scopes, rights, object types, properties
  references/phase1.md                    Sites, people, assets, recurring service orders
  references/phase2.md                    Views, start cards, record inspection, report defect
  references/acceptance-scenario.md       End-to-end check (17 steps + 2 negative tests)
  references/definition-of-done.md        The audit before any status report
  references/measurement.md               What a run costs and how to read it
  references/publication-check.md         Before the workspace goes live
  references/glossary.md                  Terms as this skill uses them; keys stay verbatim
  references/country-de.md                Germany: display labels only — keys and option values stay verbatim
  references/tool-traps.md                Traps found while building the inspection solution
industry-solutions/art-exhibition-transport/SKILL.md
                                          Art and exhibition transport: three scopes (master
                                          data, transport, team), packed items and crates as
                                          assets, one open serviceOrder per item as the
                                          transport job, collection and delivery condition
                                          reports with photos and two signatures
industry-solutions/conservation-surveyor-casefile/SKILL.md
                                          Conservation and surveyor case files: three scopes
                                          (master data, cases, team), objects as assets, one
                                          open serviceOrder per case as the deadline, survey
                                          form with findings, photos and signature
industry-solutions/venue-rental-handover/SKILL.md
                                          Clubhouse and community-hall rental: three scopes
                                          (master data, venue, team), buildings as venues,
                                          one open serviceOrder per booking, handover and
                                          return protocols with meter readings, photos and
                                          two signatures
industry-solutions/granulatverlust-register/SKILL.md
                                          Plastic granulate loss register under Regulation (EU)
                                          2025/2365: work and archive scopes (archive read-only),
                                          sites, loss points, incidents, measures and training,
                                          capture forms with photos and weight differences,
                                          risk management plan and declaration of conformity as PDF,
                                          deadlines, reminders and export
industry-solutions/deal-screening-portfolio-monitoring/SKILL.md
                                          Deal screening and portfolio monitoring for family
                                          offices and small funds with many direct investment
                                          requests: one deal record per request, a fixed
                                          pipeline (intake to participation), rejections only
                                          with a coded reason and written reasoning, weighted
                                          1-5 criteria, deal KPIs (5-year multiple, growth
                                          phase, valuation, burn rate and runway, prior
                                          investments, risks with mitigation), co-investors,
                                          intermediary commission due only on an actual closing,
                                          optional portfolio-monitoring module
  references/object-model.md              Scopes, types, properties, links with linkvalues
  references/forms-actions.md             Forms, actions, functions, triggers (with the bodies that ran)
  references/views-roles.md               Lists, start card, roles, optional rights variant
industry-solutions/fundingsherpa/SKILL.md
                                          Fundingsherpa: the funding catalogue. 2.530
                                          programmes, 1.151 calls and 19.885 conditions from the
                                          German Förderdatenbank and the EU Funding & Tenders
                                          portal; near-miss matching of a project against the
                                          conditions, budgetScope honesty rule, and the claims the
                                          data does not support
industry-solutions/recycled-plastic-food-contact-register/SKILL.md
                                          Recycled plastic food-contact register under Regulation
                                          (EU) 2026/2376: chained Declarations P/A/B/C, Union Register
                                          RIN status checks, 1% (w/w) additive budget, 13 customs CN
                                          codes and 9 polymer types as starter CSVs, goods-in gate,
                                          5-year batch retention, 10-working-day authority export
industry-solutions/pfas-firefighting-foam-management-plan/SKILL.md
                                          PFAS firefighting foam register and management plan
                                          under Regulation (EU) 2025/1988 (REACH Annex XVII
                                          entry 82): sites and use categories with transition
                                          deadlines, foam stock and batches, lab results against
                                          the 1 mg/L limit and the 50 mg/L derogation, cleaning
                                          and transition to fluorine-free foam, incidents and
                                          waste, the five mandatory plan contents, annual
                                          review, 15-year availability, labelling checks, two
                                          starter CSVs
```

## User apps

Your own web UI on Telesherpa: a static single-file app that signs its visitors in with their own
Telesherpa account and reads the scopes and objects they may see. It runs either hosted on
Telesherpa under `userapps.telesherpa.com/<slug>/` or on the customer's own server. Live reference:
<https://userapps.telesherpa.com/graph-explorer/>

```
userapps/SKILL.md                         Build and host a user app: the rules, the two hosting
                                          options, what is mandatory and what is your choice
  references/login-oauth-pkce.md          sign-in flow (OAuth 2 code + PKCE), token lifetimes,
                                          refresh, errors, the JavaScript core
  references/api-endpoints.md             JSON endpoints: scopes, object list, graph, detail
  references/hosting-telesherpa.md        option A: hosted under userapps.telesherpa.com/<slug>/
  references/hosting-own-server.md        option B: own server with /api and /oauth proxy, TLS
  references/security-and-go-live.md      mandatory list, browser test, go-live checklist
  references/graph-explorer-reference.md  the reference app, piece by piece
  templates/starter.html                  minimal commented start: sign-in → scopes → objects → detail
  templates/graph-explorer.html           the full Graph Explorer reference app
```

## Service blueprints

Recurring, checked services a provider runs for their clients on Telesherpa — the provider's own
AI agent does the groundwork via `mcp.telesherpa.com`, a named professional reviews and signs off,
and Telesherpa keeps the data model, deadlines, audit trail and archive. Each blueprint contains a
`SKILL.md` for agents and a `README.md` for people.

```
service-blueprints/README.md             Series overview and the common pattern
service-blueprints/customs-origin-service/SKILL.md
                                          Blueprint 1: preferential origin and supplier
                                          declarations (EU, Switzerland) — one working scope per
                                          client plus an optional read-only archive scope, a
                                          serviceOrder per review cycle with AI pre-check and
                                          named human sign-off, expiry monitoring
service-blueprints/customs-origin-service/README.md
                                          The same for people: the service design, roles, checks
```

## Using it

**Install all skills with the `skills` CLI:** `npx skills add telesherpa/skill-telesherpa-com`

**The starting point is `SKILL.md`.** It describes the onboarding route (registration, activation
by email code, login) and links a detailed reference for every topic.

**Building shift planning for a restaurant (or any shift-based business)?** →
`industry-solutions/shift-planning/SKILL.md`. It sits on top of this skill: three scopes,
shifts from templates, staff self-service through a team door, notifications to affected
people only, monthly planned-vs-actual CSV for payroll — in phases, from intake to
acceptance.

**Answering funding questions?** → `industry-solutions/fundingsherpa/SKILL.md`. The catalogue
is a populated product, not a template: search by subject, read the conditions, classify every
one as met / not met / unknown, and answer as a matrix with the single change that would unlock
each near miss.

**Setting up a recycled plastic food-contact register under Regulation (EU) 2026/2376?** →
`industry-solutions/recycled-plastic-food-contact-register/SKILL.md`. Chained Declarations P, A, B and C, RIN status
checks against the EU register, the cumulative 1% additive budget, goods-in acceptance gating and
the 10-working-day authority export — with ready starter CSVs for the 13 CN codes and 9 polymer
types.

**Setting up a PFAS firefighting foam register and management plan under Regulation (EU) 2025/1988?** →
`industry-solutions/pfas-firefighting-foam-management-plan/SKILL.md`. Sites and use categories
with their transition deadlines, foam stock and batches, lab results against the 1 mg/L limit
and the 50 mg/L derogation for fluorine-free foam, cleaning and transition, incidents and
waste, the five mandatory plan contents, annual review and 15-year availability — with ready
starter CSVs for the deadlines and the plan requirements.

**Building a granulate loss register under Regulation (EU) 2025/2365?** →
`industry-solutions/granulatverlust-register/SKILL.md`. Work and archive scopes, sites down to
loss points and incidents, weight differences per transfer, risk management plan and declaration
of conformity as PDF, deadlines and reminders — from intake to acceptance.

**Warehouse with printed labels?** → `industry-solutions/warehouse-logistics/SKILL.md`:
packages with lot and best-before, labels that carry their own codes, single-scan bind,
rebind and stock bookings.

**Maintenance and inspections on machines, vehicles or buildings?** →
`industry-solutions/maintenance-inspections/SKILL.md`: an open service order per asset is
the due date, an inspection form with photos and signature writes the next one, and
defects are reported on the asset.

**Art and exhibition transport?** → `industry-solutions/art-exhibition-transport/SKILL.md`:
packed items and crates as assets, one open service order per item is the transport job, and
collection and delivery condition reports carry photos plus the signatures of both parties.

**Case files for a conservator or surveyor?** →
`industry-solutions/conservation-surveyor-casefile/SKILL.md`: one open service order per case is
the deadline, the survey form writes findings, photos and the next due date.

**Renting a clubhouse or community hall?** → `industry-solutions/venue-rental-handover/SKILL.md`:
one open service order per booking, handover and return protocols with meter readings, photos and
two signatures, and defects reported on the venue.

**Deal screening and portfolio monitoring for a family office or small fund?** →
`industry-solutions/deal-screening-portfolio-monitoring/SKILL.md`: one deal record per inbound
request, a fixed pipeline from intake to participation, rejections only with a coded reason
and written reasoning, weighted criteria and deal KPIs, and an optional monitoring module.

**New here and unsure what the platform does for you?** →
`telesherpa-ontology-platform/references/best_practices/first-30-minutes.md`. It holds the complete build in 30 minutes,
including the cost calculation.

**Want your own UI instead of the platform's views — a graph, a map, a branded page?** →
`userapps/SKILL.md`. A static single-file app signs in with Telesherpa accounts (OAuth 2 PKCE),
reads the user's scopes through the JSON API and runs either on
`userapps.telesherpa.com/<slug>/` or on the customer's own server. Live reference:
<https://userapps.telesherpa.com/graph-explorer/>

**Which tool for what, and does my account even see it?** →
`telesherpa-ontology-platform/references/features/tool-catalog.md` (the member-visible tools). How many your account sees
is returned by `auth_status`.

**Leading other accounts (company manager)?** → `telesherpa-ontology-platform/references/features/company-manager.md`. Managed accounts, the marker, the rights ladder, credits and transfers, suspension and offboarding — with recipes and every guard.

**Building automation?** → `telesherpa-ontology-platform/references/features/automation-and-functions.md`. Rules (triggers) and
functions can also be **created via MCP** — not just read.

**Images in categories?** → `telesherpa-ontology-platform/references/features/structured-image-storage.md`. Categories are
readable and settable via MCP; the file name has to match the `imagename` exactly.

**"Login keeps coming back" / "no push on the iPhone"?** →
`telesherpa-ontology-platform/references/features/pwa-and-session.md`.

For agents that load the skill programmatically: read `SKILL.md` first, then pull in the linked
reference for the specific topic — the files are deliberately kept small.

## Versioning

The current version is in the frontmatter of `SKILL.md` and is raised on substantive changes.

## License

MIT — see `LICENSE`.

## Background reading

- How an agent onboards itself, from zero to production: https://www.telesherpa.com/de/blog/zero-to-production-agent-onboards-itself · https://www.telesherpa.com/en/blog/zero-to-production-agent-onboards-itself
- Where the data lives and why that is provable: https://www.telesherpa.com/de/blog/in-europa-gebaut-fuer-europa · https://www.telesherpa.com/en/blog/built-in-europe-run-in-europe
