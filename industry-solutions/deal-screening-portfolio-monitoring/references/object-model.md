# Object model — deal screening and portfolio monitoring

## 1. Scopes

| Scope name | Purpose | Holds | Who works here |
|---|---|---|---|
| `<company>_master` | master data | applicants, co-investors, intermediaries (`organisation`), contact people (`person`) | managers write |
| `<company>_deals` | the pipeline | every `serviceOrder` record (deals and the records around them), property definitions, actions, functions, triggers, manager views; `result_scope_id` of all form actions | reviewers and decision-makers |
| `<company>_team` | the door | the six forms, team views, start cards | everybody who works the pipeline |

Rules:

- Names: `a-z0-9_`, max 30 characters. Create with `ontouser_scope_create`.
- The scope is the lock. A grant is per scope, not per row; a view filter hides
  nothing from someone who can read the scope.
- Links run across scopes: a deal in `_deals` links to an `organisation` in `_master`.

## 2. Types

| Scope | Types to activate (`ontouser_scope_types_set` — the list **replaces** the selection) |
|---|---|
| `_master` | `organisation`, `person`, `file` |
| `_deals` | `serviceOrder`, `file` |

All types are platform catalogue types; a member does not create types. There is no
`deal` type: a deal and every record around it is a `serviceOrder`, told apart by the
property `orderKind`. `serviceOrder` is not an event type (`is_event` 0 on its links).
Country is a property (`country`), never a type.

## 3. Properties on `organisation` (master)

Already on the type, do not redefine: `name`, `country`, `kind`.

| Key | Value type | Purpose |
|---|---|---|
| `orgRole` | options `company` / `coInvestor` / `intermediary` / `ownFund` | what this organisation is to the customer |
| `typicalTicket` | float | usual ticket of a co-investor |

## 4. Properties on `serviceOrder` (deals scope)

Create with `onto_property_def_create`, `scope_id` = deals scope, `type_ids` = the
id of `serviceOrder` (read it with `onto_type_show`). Already on the type and used
here, not redefined: `orderStatus` (`open` / `inProgress` / `done`), `description`,
`assignedTo`, `priority`, `task`.

### Record kind and pipeline

| Key | Value type | Values / purpose |
|---|---|---|
| `orderKind` | options | `deal` / `assessment` / `rejection` / `participation` / `commissionAgreement` / `coInvestorApproach` / `monitoringReport` / `priorRound` / `risk` |
| `dealStage` | options | `intake` / `firstScreening` / `review` / `investmentCheck` / `decision` / `participation` / `rejected` |
| `receivedDate` | date | when the request came in |
| `dealSource` | options | `direct` / `intermediary` / `network` / `event` / `other` |
| `sector` | string | sector as the applicant states it |
| `country` | string | country of the applicant (property, not a type) |
| `askAmount` | float | amount asked |

### Criteria (on assessment records, copied to the deal)

| Key | Value type | Purpose |
|---|---|---|
| `scoreTeam`, `scoreMarket`, `scoreBusinessModel`, `scoreGovernance`, `scoreTicketSize`, `scoreStrategyFit` | int, min 1, max 5 | the six standard criteria |
| `weightedScore` | float | written by `ds_apply_assessment` |
| `reviewNote` | string | assessment note; also used for agreement terms and report notes |

### Deal KPIs (entered with the assessment, copied to the deal)

One block of single values per deal. They are entered once in the assessment form
and copied to the deal by `ds_apply_kpis`, so the pipeline list reads one row per deal.
A newer assessment overwrites the values on the deal; the older assessment record keeps
its own copy.

| Key | Value type | Purpose |
|---|---|---|
| `expectedMultiple5y` | float | expected multiple on the invested capital after 5 years (e.g. `6.5`) |
| `growthPhase` | options | `preSeed` / `seed` / `seriesA` / `seriesBPlus` / `growth` / `mature` |
| `activity` | string | what the company does, in one or two sentences (the industry stays in `sector`) |
| `usps` | string | unique selling points |
| `teamTrackRecord` | string | team achievements and track record (earlier exits, relevant positions) |
| `preMoney` | float | pre-money valuation, currency of the customer |
| `postMoney` | float | post-money valuation — entered, not computed |
| `dealStructure` | options | possible transaction: `newShares` / `secondary` / `convertible` / `loan` / `other` |
| `dealStructureNote` | string | optional detail on the structure; stays on the assessment record |
| `burnRateMonthly` | float | monthly burn in € |
| `cashBalance` | float | cash on hand in € |
| `runwayMonths` | float | **computed** by `ds_apply_kpis`: `cashBalance / burnRateMonthly`, one decimal, `0` if burn is 0. The same key is used by the optional monitoring report, where it is entered by hand |

### Prior investments (one record per earlier investment, `orderKind=priorRound`)

Amount and investor are separate fields, so the amounts can be added up and the
investors counted.

| Key | Value type | Purpose |
|---|---|---|
| `priorRoundLabel` | string | e.g. `Seed 2025` |
| `priorRoundDate` | date | closing of that round |
| `priorInvestmentAmount` | float | amount of this investment |
| `priorInvestorName` | string | who invested; link the record to an `organisation` in master with linkvalue `investor` if the investor is already kept there |

### Risks (one record per risk, `orderKind=risk`)

| Key | Value type | Purpose |
|---|---|---|
| `riskText` | string | the risk |
| `mitigationText` | string | how it is mitigated |
| `riskLevel` | options | `low` / `medium` / `high` |

Several risks per deal are several records. Do not put risks in one text field —
they could not be listed or filtered by level.

### Rejection (on the rejection record, copied to the deal)

| Key | Value type | Purpose |
|---|---|---|
| `rejectionCode` | options | `noStrategyFit` / `ticketSizeMismatch` / `teamConcerns` / `marketTooSmall` / `businessModelUnproven` / `governanceConflict` / `valuationTooHigh` / `tooEarly` / `outsideRegion` / `noCapacity` / `other` |
| `rejectionNote` | string | written reasoning, required |
| `decidedAt` | date | date of the decision |

The code list is fixed so rejections can be counted per reason; adjust it at intake,
before the first rejection, and never rename a code once it has been used.

### Participation (on the participation record, copied to the deal)

| Key | Value type | Purpose |
|---|---|---|
| `investedAmount` | float | amount invested by the customer |
| `stakePercent` | float | stake in percent |
| `closingDate` | date | closing date |
| `instrument` | options | `equity` / `convertible` / `loan` / `other` |

### Co-investor (one record per co-investor and deal)

| Key | Value type | Purpose |
|---|---|---|
| `contactName` | string | contact person at the co-investor |
| `coInvestorTicket` | float | ticket this co-investor considers for this deal |
| `approachStatus` | options | `identified` / `contacted` / `interested` / `committed` / `declined` |

### Commission agreement (one record per intermediary and deal)

| Key | Value type | Purpose |
|---|---|---|
| `commissionRate` | float | percent |
| `commissionBasis` | options | `investedAmount` / `roundSize` / `fixedFee` |
| `commissionAmount` | float | computed at closing for `investedAmount`; entered by hand for `roundSize` or `fixedFee` |
| `commissionDueDays` | int | payment term in days after closing |
| `commissionStatus` | options | `agreed` / `due` / `paid` / `void` |

### Monitoring (optional module; on the report, partly copied to the deal)

| Key | Value type | Purpose |
|---|---|---|
| `reportPeriod` | string | e.g. `2026-Q4` |
| `reportDate` | date | date of the report |
| `revenue` | float | revenue in the period |
| `runwayMonths` | float | cash runway in months |
| `headcount` | int | headcount |
| `followOnRound` | options | `none` / `planned` / `raising` / `closed` |
| `warningLevel` | options | `green` / `amber` / `red` |
| `nextReportDue` | date | when the next report is due |
| `lastReportDate` | date | on the deal: date of the last report |

## 5. Links

All links use existing platform link types; confirm with `onto_link_index`.
`concerns` is bidirectional; its verb and counter-verb are both `concerns`. The
linkvalue on the edge says what the relation means.

| Link | Verb / counter-verb | From → to | Linkvalue | Set by |
|---|---|---|---|---|
| `concerns` | concerns / concerns | deal → applicant `organisation` | `ofCompany` | agent at intake (`onto_object_create_link`) |
| `concerns` | concerns / concerns | deal → intermediary `organisation` | `introducedBy` | agent at intake |
| `concerns` | concerns / concerns | assessment, rejection, participation, monitoring report → deal | `ofDeal` | the form action |
| `concerns` | concerns / concerns | commission agreement → deal | `commissionFor` | the form action |
| `concerns` | concerns / concerns | prior-investment record → deal | `priorRoundOf` | the form action |
| `concerns` | concerns / concerns | prior-investment record → investor `organisation` (optional) | `investor` | agent after the form |
| `concerns` | concerns / concerns | risk record → deal | `riskOf` | the form action |
| `concerns` | concerns / concerns | commission agreement → intermediary `organisation` | `toIntermediary` | agent after the form |
| `concerns` | concerns / concerns | co-investor record → deal | `coInvestorFor` | the form action |
| `concerns` | concerns / concerns | co-investor record → co-investor `organisation` | `coInvestor` | agent after the form |
| `actsFor` | actsFor / representedBy | `person` → `organisation` | — | agent, for contact people in master (link type exists; not exercised in the test build) |
| `hasfile` | hasFile / belongsTo | deal → `file` | — | `upload_file_to_object` (pitch deck, concept) |

**Why distinct linkvalues.** The commission trigger finds the agreement from the deal
with `{linked:concerns:commissionFor:udid}`. If the agreement used `ofDeal` like the
other records, that placeholder would also match assessments and reports. Keep one
linkvalue per record kind that a trigger must find.

## 6. Documents

Pitch deck, concept paper and later report documents are files on the deal:
`upload_file_to_object` with `udid` = the deal, `type` = `document`. The deal's
`files` list shows them (`onto_object_show`). The monitoring form also has a
`documents` widget (`reportfiles`) for files sent with a report (saved in the formdef; the test report was submitted without a file).
