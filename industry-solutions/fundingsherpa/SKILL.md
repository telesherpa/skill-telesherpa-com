---
name: fundingsherpa
description: Use when an agent answers funding questions from the Fundingsherpa catalogue (scope 91) or builds an application on it — 2.530 programmes, 1.151 calls and 19.885 conditions from the German Foerderdatenbank and the EU Funding & Tenders portal, the four object types, the near-miss method, the budgetScope honesty rule and what may not be claimed. Also use when auditing a funding answer for claims the data does not support. Keywords — Telesherpa ontology platform, MCP, AI agent, funding, Foerderdatenbank, EU funding, grants, subsidies, matching.
version: "1.0"
author: Telesherpa
license: MIT
platforms: [linux, macos, windows]
---

# Fundingsherpa — funding catalogue (Telesherpa industry solution)

**Location in the repo:** `industry-solutions/fundingsherpa/`, next to the
`telesherpa-ontology-platform/` guide and the other industry solutions. The platform guide
points here. Scope name and object types keep their technical names.

Read-only. This skill is for agents that have been given access to the funding catalogue
(scope `funding_catalog`, scope 91). It answers the question "what can I actually do with this
data, and what may I not claim".

**The product is called Fundingsherpa.** Use that name in anything a human reads. The
technical names stay as they are: the scope is `funding_catalog` in the database, the types
are `fundingProgram` / `fundingCall` / `fundingCondition` / `sourceDocument`. Renaming them is
not part of the naming decision.

Measured 2026-12-01 against scope 91 (`funding_catalog`):

| what | count |
|---|---|
| objects | 33.145 |
| links | 46.018 |
| property definitions | 36 |
| `fundingProgram` (id 66) | 2.530 |
| `fundingCall` (id 67) | 1.151 |
| `fundingCondition` (id 68) | 19.885 |
| `sourceDocument` (id 69) | 6.149 |

Sources: the German Förderdatenbank (Bund/Länder) and the EU Funding & Tenders portal.
Every object carries an `external_id`; that is the key — never match on `name`.

## The four types and what each one is

- **`fundingProgram`** — one public funding programme. The programme is the frame:
  who funds, what for, legal basis, who may apply.
- **`fundingCall`** — a concrete call with a deadline inside a programme
  (EU topic or national call). A programme may have many calls.
- **`fundingCondition`** — one single condition pulled out of the source text:
  eligibility, obligation, deadline, amount, region. This is where the substance is.
- **`sourceDocument`** — the downloaded original (URL, checksum, size, fetch time).
  It is provenance, not content. Read it when you need the exact wording.

Links between them (direction matters):

```
fundingCall   --describes-->   fundingProgram        (a call belongs to a programme)
fundingProgram --hasCondition-> fundingCondition     (condition of the programme)
fundingCall   --hasCondition-> fundingCondition      (condition of the call)
fundingProgram --derivedFrom-> sourceDocument        (where the text came from)
fundingProgram --mergedInto-->  fundingProgram        (duplicate, follow the pointer)
```

## Fields you will actually use

### `fundingProgram`

| key | meaning |
|---|---|
| `summary`, `teaser` | short abstract, safe to quote |
| `bodyText` | full text of the source (may be empty for EU documents) |
| `requirements` | structured requirements from the source, often free text |
| `funderCategory`, `fundingType`, `level`, `region` | who funds, what kind, state/federal/EU, area |
| `applicationStatus` | `open` \| `paused` \| `closed` \| `forthcoming` \| `unknown` |
| `publishedAt`, `expiresAt`, `statusCheckedAt` | dates, `statusCheckedAt` = when status was last verified |
| `legalBasis` | legal reference — this is NOT a condition |
| `mergedInto` | if set, this object is a duplicate; follow the udid and use that one |
| `conditionsNote` + `conditionsNoteReason` | why no conditions were extracted (`noText`, `onlyLegalBasis`, `onlyWeblink`, `textWithoutCondition`) |
| `reviewStatus` | `offen` \| `in_arbeit` \| `fertig` — how far a human checked it |
| `keywords`, `topicCodes`, `bodyText`-derived terms | search fodder |

### `fundingCall`

| key | meaning |
|---|---|
| `external_id` | EU topic id, e.g. `HORIZON-CL4-2024-RESILIENCE-01-41` |
| `callId`, `programme`, `topicId` | grouping from the source |
| `callStatusEu` | status as the EU states it (open/forthcoming/closed) |
| `opensAt`, `deadline`, `deadlineModel` | opening date, deadline, single- or multi-stage |
| `actionType` | funding instrument (RIA, IA, CSA, …) |
| `budgetTotalEur` | total budget of **the call as we could attribute it**, in EUR |
| `budgetJson` | per-budget-line detail with `own` = true/false |
| `budgetScope` | **read this before summing** — see the warning below |
| `grantCount` | expected number of funded projects |
| `minContribution`, `maxContribution` | EU contribution per project, EUR |
| `sourceUrl` | the source file (lowercase file name, not a browsable page) |

**`budgetScope` is the honesty switch.**

- `eigen` — the amount comes from this call's own budget line. Safe.
- `einziger_topic` — the call has exactly one topic, so the call budget is that topic's budget. Safe.
- `unklar` — the source did not let us attribute the money to this call; `budgetTotalEur` is
  empty **on purpose**. Do not fill it, do not estimate, do not borrow a number from the
  programme. 60 EU calls are in this state (all EDF-2023 defence calls, whose budget lines
  carry no action identifier).

### `fundingCondition`

| key | meaning |
|---|---|
| `conditionKind` | `exclusion`, `amount`, `applicant`, `rate`, `stateAid`, `earlyStart`, `evidence`, `region`, `deadline`, `cumulation`, `cofinancing`, `alliance`, `other`, `consortium` |
| `conditionText` | the condition in plain language |
| `valueNumber`, `valueUnit`, `valueSubject`, `comparisonOperator` | the machine-readable core, e.g. `valueNumber=50`, `valueUnit=percent`, `valueSubject=fundingRate`, `comparisonOperator=lte` |
| `valueText` | when the value is not numeric (e.g. a list of costs) |
| `quote` | the exact sentence from the source |
| `quoteLocation` | where in the source: `fundingProgram.<field>[from:to]` or `file:<fileUdid>[from:to]` |
| `quoteVerified` | the quote was checked against the source text |
| `validFrom`, `validTo`, `valueDate` | validity window of the condition / date of the value |
| `countryCodes`, `countryCodesNote` | ISO-3166-1 alpha-2, comma separated; the note says how it was derived |
| `legalHintOnly` | `true` = the sentence is a legal reference, not an actionable condition |
| `confidence` | `low` \| `medium` \| `high` — extraction confidence |
| `reviewStatus` | `offen` \| `in_arbeit` \| `fertig` |
| actions `confirmCondition`, `disputeCondition` | human review actions (write access required) |

There are also two summary flags on programmes that agents should respect:
`legalHintOnly` on conditions and `conditionsNote` on programmes mean "no actionable
condition here, only legal text" — say so instead of inventing requirements.

## The point: near misses, and a project you can still change

A project almost never lands exactly inside a call. The usual failure is the filter: an agent
asks "which call fits my project", gets nothing, and reports that there is no funding. The
catalogue is built for the opposite question.

**Count these before you answer anything.** 1.151 calls and 19.885 conditions mean the
interesting information is in the conditions, not in the call titles. A project that fails one
condition is not unfunded — it is *close*, and the condition tells you what would have to
change.

Work through it in this order:

1. **Write the project down as facts, not wishes.** What is being done (technology, output),
   where (country, region), by whom (legal form, size, sector), with whom (partners,
   consortium), for how much, starting when, over how long. Six lines are enough; every line
   is later matched against conditions.
2. **Search broadly and on purpose.** Search by the subject matter, not by your constraints:
   the technology (`Wasserstoff`, `Batterie`, `Wärmepumpe`), the activity (`Digitalisierung`,
   `Qualifizierung`), the region word. Do **not** start with "only what fits" — that filter
   removes exactly the calls you could grow into.
3. **Read the conditions of every candidate.** For each call (`fundingCall`) and its programme
   follow `hasCondition`. Each `fundingCondition` has a `conditionKind` — `applicant`,
   `amount`, `rate`, `region`, `deadline`, `alliance`, `consortium`, `cofinancing`,
   `stateAid`, `exclusion`, `evidence` … — and the sentence in `conditionText` plus the exact
   `quote` from the source.
4. **Classify, do not judge.** Per condition exactly one of: `met`, `not met`, `unknown`.
   `unknown` is the normal case when no condition exists (see `conditionsNote`,
   `legalHintOnly`); never turn silence into an assumption.
5. **Name the blockers in the language of the project, not of the law.** "Consortium with at
   least three independent partners from three countries" is a blocker; "alliance condition"
   is not.
6. **Then change the project, and say what it buys.** For every blocker, the smallest change
   that removes it — one more partner, a lower eligible cost, a later start, a different
   region, a different legal form, a co-financing share — and which calls that change opens.
   Rank by the number of calls unlocked, not by the size of the budget.
7. **Answer as a matrix, never as one recommendation.** Columns: call (`external_id`),
   deadline, budget **with `budgetScope`**, conditions met / not met / unknown, and the one
   change that would flip the "not met". A single "best call" hides the trade-off the
   customer has to decide.

The value is not the list of calls. It is the sentence "you miss this by one condition, and
here is what closes the gap".

## Recipes

**`type` does not filter (measured 2026-12-01).** `onto_object_search` accepts the parameter
but returns the same total with and without it, and the hits mix all four types. Do not build
a workflow on it. Search with `q` only, then separate the hits yourself: the label carries the
`external_id` — a call or programme shows `Land/<state>/<slug>` or `EU/<programme>`, a
condition shows `amount:`, `applicant:`, `region:`, `deadline: … (cond:v2:…)`. Confirm each
candidate with `onto_object_show` before you use it.

Find programmes by theme (search, then pick the programme hits):

```json
onto_object_search  {"q": "Wasserstoff", "per_page": 20}
```

Find calls for a theme and check what is still open:

```json
onto_object_search  {"q": "battery", "per_page": 20}
onto_object_show    {"udid": "<udid>"}      // then read opensAt, deadline, callStatusEu
```

Find the conditions that decide whether a project fits — this is the near-miss search:

```json
onto_object_search  {"q": "Batterie", "per_page": 50}
// keep the hits whose label starts with applicant: / amount: / region: / alliance:
onto_object_show    {"udid": "<condition udid>"}   // conditionText, quote, valueNumber
```

Read one call completely (properties plus its conditions):

```json
onto_object_graph   {"udid": "<udid>"}      // or onto_object_show, then follow hasCondition
```

Read the conditions of a programme:

```json
onto_object_index   {"type": "fundingCondition", "q": "<programme keyword>"}
onto_object_show    {"udid": "<condition udid>"}
```

Always answer with: programme or call id (`external_id`), deadline, amount **with its
`budgetScope`**, the condition text **with its quote location**. Never answer with a bare
sum you produced yourself.

## What you must not claim

- **No totals across programmes.** Budgets are per call/topic; adding them double counts
  multi-stage calls and topics that share one budget line.
- **No deadline without `deadlineModel`.** Two-stage calls have several deadlines.
- **No eligibility statement without a condition.** If `conditionsNote` is set or all
  conditions are `legalHintOnly`, the honest answer is "the source gives no explicit
  eligibility rule; here is the legal reference and the link".
- **No `mergedInto` object as a result.** Follow the pointer, answer with the leading object.
- **No `topicCodes` yet.** The property exists on all three types but is **empty** (0 values) —
  the code list is still outstanding. Do not read anything into an empty field, and do not
  build filters on it.
- **Status is only `active`, `inactive`, `deleted`.** There is no state "merged" any more;
  duplicates are `inactive` plus a `mergedInto` pointer.
- Country coverage: `countryCodes` is filled for a minority of conditions (38 objects at the
  time of writing) and derived from the text; `countryCodesNote` says how. Absence of a code
  is not a statement that a country is eligible.

## When the data is not enough

Then say which source would answer it (the `sourceUrl` of the programme or call, or the EU
Funding & Tenders topic page) and stop. Guessing a funding rate is worse than naming the gap.
