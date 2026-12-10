---
name: deal-screening-portfolio-monitoring
description: Use when an agent must set up deal screening and portfolio monitoring on Telesherpa for a family office or a small fund that receives many investment requests directly — one deal record per inbound request, a fixed pipeline (intake, first screening, review, investment check, decision, participation), a rejection that is only possible with a coded reason plus written reasoning, weighted 1–5 criteria scores, deal KPIs (5-year multiple, growth phase, valuation, burn rate and runway, prior investments, risks with mitigation), co-investors per deal, intermediary commission agreements that become due only when a deal actually closes, participation data (amount, stake, date) and an optional portfolio-monitoring module (periodic reports, milestones, follow-on rounds, warning level). Also use when extending or auditing such a workspace.
version: "1.0"
author: Telesherpa
license: MIT
platforms: [linux, macos, windows]
---

# Deal Screening & Portfolio Monitoring (Telesherpa industry solution)

**Location in the repo:** `industry-solutions/deal-screening-portfolio-monitoring/`, next to the
`telesherpa-ontology-platform/` guide and the other industry solutions. Load the platform skill
first (`telesherpa-ontology-platform/SKILL.md`); this skill assumes you can register,
authenticate and call MCP tools.

**Language:** this file is English because agents read it. Answer the customer in
their language. Keep tool names, JSON keys and option values verbatim; option values
are plain English strings with no translation layer. Labels shown to the customer's
people are set in the label language agreed at intake. Tool responses and error texts
may be in the platform language; read the meaning, never translate keys back into a call.

**Who this is for.** Family offices and small funds that are approached directly and
often — founders, advisers, friends of the family, intermediaries. Not large VC funds
with a deal-flow team and their own CRM. The job is: every request gets a record,
every request gets an answer, every "no" has a reason you can analyse later, and the
few "yes" decisions are followed up after the money is paid.

**Reuse, do not copy.** The record-plus-protocol pattern (a form answer saved as its
own `serviceOrder`, linked to the main record with `concerns` and a linkvalue, and a
function that writes back) is the same pattern as
[venue-rental-handover](../../industry-solutions/venue-rental-handover/SKILL.md) and
[maintenance-inspections](../../industry-solutions/maintenance-inspections/SKILL.md).

## Search terms / Also known as

deal flow, deal screening, deal pipeline, investment pipeline, inbound pitches,
pitch triage, family office deal flow, investment committee, IC memo, scoring
model, investment criteria, rejection reasons, declined deals, co-investors,
syndicate, deal introduction, finder's fee, introducer commission, portfolio
monitoring, portfolio reporting, investor reporting, KPI reporting, follow-on
round, runway, Dealflow, Beteiligungsanfragen, Investmentprüfung, Erstsichtung,
Absagegrund, Co-Investor, Tippgeberprovision, Vermittlerprovision,
Beteiligungscontrolling, Portfolio-Monitoring, Family Office.

## Before you claim anything — the checks

**A workspace is not set up because objects exist.** Before any progress or
completion report, run these checks and quote the values you read back.

| # | Check | Query |
|---|---|---|
| 1 | The three scopes exist with the agreed names, and you manage all three | `ontouser_scope_index` (`can_manage_scope` = 1) |
| 2 | `organisation`, `person`, `file` active in master; `serviceOrder`, `file` active in deals | `ontouser_scope_types` per scope (`aktiv`) |
| 3 | The property definitions of [object-model.md](references/object-model.md) exist in the deals scope, bound to `serviceOrder` | `onto_type_show` `serviceOrder` with `scope_id` of the deals scope |
| 4 | Eight forms exist; each has `answer_type` `serviceOrder` and the required fields of [forms-actions.md](references/forms-actions.md) | `list_formdefs`, `show_formdef` |
| 5 | Ten actions exist in the deals scope with the conditions listed | `onto_actiondef_list` |
| 6 | Six functions, five **insert** triggers and the closing trigger exist | `onto_function_index`, `onto_trigger_index` |
| 7 | One real rejection: a submit **without** reasoning is refused (HTTP 400, `rejectionNote` required); a submit with code and reasoning sets the deal to `rejected` with both values | `submit_form_answer`, then `onto_object_show` on the deal |
| 8 | One real closing: participation recorded → deal `participation` with amount, stake, date; the linked commission agreement switches from `agreed` to `due` with the computed amount | `onto_object_show` on deal and agreement after one trigger interval |
| 9 | If the monitoring module is in scope: one report → deal shows `lastReportDate`, `warningLevel`, `nextReportDue`, `followOnRound` | `onto_object_show` on the deal |
| 10 | Views and the start card exist | `onto_interface_index`, `onto_startcard_index` |
| 11 | KPIs: one assessment with all KPI fields, one prior investment, two risks → the deal shows the KPI values and `runwayMonths` = cash ÷ burn (one decimal); the deal has one `priorRoundOf` and two `riskOf` links | `onto_object_show` on the deal after one trigger interval |

"Everything is set up" is not a status. Name the line that is missing.

## Status

| Field | Content |
|---|---|
| Basis | Built and run end-to-end in a test workspace on **2026-12-10** (Europe/Berlin): scopes, property definitions, eight forms, ten actions, six functions, six triggers, seven views, one start card; one deal rejected with reason, one deal closed with commission due and a monitoring report, one deal closed with a weighted score. |
| Measured | Form validation refuses a rejection without reasoning (HTTP 400). Form widget keys in camelCase that equal the property keys pass through trigger placeholders (`{rejectionCode}`, `{investedAmount}` …). A form submitted with `status=sent` fires the **insert** triggers; update triggers with `changed` on the same fields did **not** fire for that submit. `{linked:concerns:commissionFor:udid}` on the deal resolves the agreement that links **to** the deal. Function arithmetic (`*`, `/`, `+`, `round`) and `field` on the target object work. |
| KPI test | One deal with a complete assessment (cash 1 800 000 ÷ burn 150 000 → `runwayMonths` 12; weighted score 4.1), one prior investment, two risks (medium, high): all values and links read back from the deal. |
| Not measured | How the views render rows in the browser (definitions were saved and read back). Row actions on the lists. A second account (reviewer or decision-maker) working through the forms. **The optional multi-scope rights variant** ([views-roles.md](references/views-roles.md) §4) was described only, not built or tested. |
| Industry | Family offices, private investors and small funds with direct inbound requests. |

## Goal

Every inbound request is one `serviceOrder` with `orderKind=deal` in the deals
scope, linked to the applicant (`organisation` in master) and, if there is one, to
the intermediary who brought it. The deal moves through the stages
`intake → firstScreening → review → investmentCheck → decision` and ends either
`rejected` or `participation`.

Everything that happens to a deal is its own record (`serviceOrder`, linked back to
the deal): assessments with six weighted criteria scores, the rejection with a coded
reason and written reasoning, co-investors with contact, ticket and approach status,
the intermediary's commission agreement, the participation, and the monitoring
reports. Functions copy the decisive values back onto the deal, so the lists read
one row per deal.

| Step | What the user does | What the platform does |
|---|---|---|
| Intake | agent or manager creates the deal, attaches pitch deck / concept as files | — |
| Screening and review | **Move to next stage** (select) | sets `dealStage` |
| Assessment | **Record assessment** (form, six scores + note + KPI block) | weighted score, KPIs and computed runway on the deal |
| Prior investments | **Add prior investment** (form; one per earlier investment: round, date, amount, investor) | linked record, amount and investor in separate fields |
| Risks | **Add risk** (form; one per risk: risk, mitigation, level) | linked record, listable by level |
| Reject — at any stage | **Reject with reason** (form, code + reasoning required) | deal `rejected`, code and reasoning on the deal |
| Co-investors | **Add co-investor**, later **Update approach status** | one record per co-investor and deal |
| Intermediary | **Add commission agreement** (form) | agreement `agreed` |
| Closing | **Record participation** (form, only at `decision`) | deal `participation`; agreement → `due` with amount |
| After closing (optional) | **Record monitoring report** (form) | last report, warning level, next due date on the deal |

## The portfolio-monitoring module is optional — you decide per customer

Deal KPIs (see [object-model.md](references/object-model.md)) are always part of the assessment. Participation data (amount, stake, closing date, instrument) is always part of the
build. The **monitoring module** (monitoring form, `ds_record_monitoring`,
`ds_apply_monitoring`, its trigger, the portfolio view's report columns) is optional.
**You, the agent, decide per customer whether to leave it out**, based on the intake:

- Leave it out if the customer holds very few positions, receives reporting through
  another channel they want to keep, or only wants screening.
- Build it if the customer wants periodic figures, milestones, follow-on rounds or
  early warning signs in one place.

Write the decision and its reason into your run log and your report to the customer.
Leaving the module out removes nothing else: the participation record and the
commission logic do not depend on it.

## Intake (before the first object)

Ask and write down:

1. Company slug for the scope names (`a-z0-9_`, max 30 characters).
2. Who reviews and who decides (names and e-mail addresses of the accounts).
3. Criteria: keep the standard six (team, market, business model, conflicts of
   interest / governance, ticket size, strategy fit) or change them; the weights
   (standard below) — they must add up to 100.
4. Rejection codes: keep the standard list or adjust it before the first rejection.
5. Typical ticket size and currency (amounts are stored as numbers in that currency).
6. Intermediaries: do they exist, and what is the usual commission basis
   (amount invested, total round, fixed fee) and payment term in days.
7. Portfolio monitoring: in or out (see above); if in, the reporting rhythm.
8. Label language.
9. Currency and amount unit for valuation, burn rate and cash (the KPI fields hold plain numbers).
10. Do intermediaries or a separate decision-maker need their own access? If yes, offer the untested variant in [views-roles.md](references/views-roles.md) §4 and say it is untested.

Do not invent types or links. If a required catalogue type is missing, stop and file
`ontouser_service_request`.

## Standard criteria weights

| Criterion | Property | Weight |
|---|---|---|
| Team | `scoreTeam` | 25 |
| Market | `scoreMarket` | 20 |
| Business model | `scoreBusinessModel` | 20 |
| Conflicts of interest / governance | `scoreGovernance` | 15 |
| Ticket size | `scoreTicketSize` | 10 |
| Strategy fit | `scoreStrategyFit` | 10 |

Weighted score = Σ(score × weight) / 100, rounded to two decimals (range 1–5). The
weights live in the body of the function `ds_apply_assessment`; to change them,
update that function (`onto_function_update`) — there is no separate weights record.
These weights are a starting point; set the customer's own at intake.

## Stop rules

| Condition | Action |
|---|---|
| 3 consecutive failed attempts at the same step | Stop and report: tool and arguments without secrets, expected result, actual result. |
| A required type or link is missing | Stop and file `ontouser_service_request`. Do not substitute. |
| A rejection without code or reasoning | Never write `dealStage=rejected` directly; always go through the rejection form. |
| Anything that would message founders, intermediaries or co-investors | Ask the human first. This build sends nothing. |
| An intermediary must see "their" deals, or reviewer and decision-maker must be separated | Not part of the basic build. An **untested** multi-scope variant after the shift-planning pattern is in [views-roles.md](references/views-roles.md) §4 — say so to the customer. Never grant read rights on the deals scope as a workaround. |
| You are about to report completion | Run the checks above and quote the values. |

### Report shape — use this, every time

```
| Check | Value read back |
|---|---|
| scopes                | 3 — …_master, …_deals, …_team |
| property definitions  | n on serviceOrder (deals), 2 on organisation (master) |
| forms / actions       | 8 forms; 10 actions |
| functions / triggers  | 6 functions; 5 insert triggers + ds_on_closing_commission_due |
| sample rejection      | deal … rejected; rejectionCode …; rejectionNote "…" |
| sample closing        | deal … participation; investedAmount …; agreement … due, commissionAmount … |
| KPI sample            | deal …; runwayMonths …; 1 prior investment; 2 risks |
| monitoring module     | in / out — reason … ; last report … ; warningLevel … |
| views / start card    | … |
```

## Reference files

- [object-model.md](references/object-model.md) — scopes, types, properties, links
- [forms-actions.md](references/forms-actions.md) — forms, actions, functions, triggers (with the bodies that ran)
- [views-roles.md](references/views-roles.md) — lists, start card, roles and what the platform does not do
