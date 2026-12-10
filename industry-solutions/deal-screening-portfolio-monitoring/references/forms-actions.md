# Forms, actions, functions and triggers — deal screening

Placeholders: `<deals>` = id of the deals scope, `<team>` = id of the team scope,
`<form …>` = form udid returned by `onto_formdef_create`. Keep them in your run log,
not in public text.

## 0. Rules that were measured for this build

- Every form has `answer_type` `serviceOrder` and lives in the team scope
  (`onto_formdef_create` with `scope_id` = `<team>` and the full `formdef`).
- **Widget keys equal the property keys** (camelCase, e.g. `rejectionCode`,
  `investedAmount`). The values land on the record under those keys and pass into
  trigger placeholders as `{rejectionCode}`, `{investedAmount}`.
- Form date fields: widget `datepicker` with `mode: date`, value `YYYY-MM-DD`.
- Each form fixes `orderKind` (and `orderStatus`) with a one-option select, and the
  action sets the same values in `action.props`.
- A required field that is missing makes `submit_form_answer` answer HTTP 400 with
  the field name — nothing is stored. That is how "no rejection without reasoning" is
  enforced.
- Actions: create each with **exactly one** scope in `body.scopes` (`<deals>`); add
  `<team>` in a second save if the buttons must show there. `result_scope_id` =
  `<deals>`; `assignedTo` = `{current_user_email}` is required with it. Condition
  operator for "not equal" is `ne`.
- `links: [{"type":"concerns","linkvalue":"…"}]` without `to` links the new record to
  the object the button ran on.
- Opening a form action creates an empty draft. `submit_form_answer` with
  `status: "sent"` fires the **insert** triggers below. Update triggers with
  `changed` on the same fields did not fire on that submit — use insert triggers.
- Rules run through the queue (about one minute); read the deal back after that, do
  not submit twice.

## 1. Stage moves — `ds_advance_stage`

```json
{"object_types":["serviceOrder"],"scopes":[<deals>],"roles":["member"],
 "condition":{"props":[{"key":"orderKind","op":"eq","value":"deal"},
   {"key":"dealStage","op":"ne","value":"rejected"},
   {"key":"dealStage","op":"ne","value":"participation"}],
   "message":"Only open deals can move"},
 "prompts":[{"key":"nextStage","label":"Next stage","type":"select","required":true,"persist":false,
   "options":[{"value":"firstScreening","label":"First screening"},{"value":"review","label":"Review"},
              {"value":"investmentCheck","label":"Investment check"},{"value":"decision","label":"Decision"}]}],
 "action":{"type":"update","props":{"dealStage":"{nextStage}","orderStatus":"inProgress"},
   "require_scope_write":<deals>}}
```

`rejected` and `participation` are deliberately not in the select: those two stages
are only reached through their forms.

## 2. Form actions

All eight follow one body shape; only key, form, condition, `props` and linkvalue differ:

```json
{"object_types":["serviceOrder"],"scopes":[<deals>],"roles":["member"],
 "condition":{"props":[ …see table… ],"message":"…"},
 "action":{"type":"form_answer","name":"Rejection {now}","form":"<form ds_reject_deal>",
   "result_scope_id":<deals>,"assignedTo":"{current_user_email}",
   "props":{"orderKind":"rejection","orderStatus":"done","assignedTo":"{current_user_email}"},
   "links":[{"type":"concerns","linkvalue":"ofDeal"}]}}
```

| Action key | Label | Form | Condition (all on the deal) | `props` | Linkvalue |
|---|---|---|---|---|---|
| `ds_record_assessment` | Record assessment | `ds_assessment` | `orderKind` eq `deal`; `dealStage` ne `rejected`, ne `participation` | `orderKind=assessment`, `orderStatus=done` | `ofDeal` |
| `ds_reject_deal` | Reject with reason | `ds_reject_deal` | same — rejection is possible from `intake` on | `orderKind=rejection`, `orderStatus=done` | `ofDeal` |
| `ds_add_coinvestor` | Add co-investor | `ds_coinvestor` | `orderKind` eq `deal`; `dealStage` ne `rejected` | `orderKind=coInvestorApproach`, `orderStatus=open` | `coInvestorFor` |
| `ds_add_commission` | Add commission agreement | `ds_commission_agreement` | open deal (as assessment) | `orderKind=commissionAgreement`, `commissionStatus=agreed`, `orderStatus=open` | `commissionFor` |
| `ds_add_prior_round` | Add prior investment | `ds_prior_round` | `orderKind` eq `deal` (any stage) | `orderKind=priorRound`, `orderStatus=done` | `priorRoundOf` |
| `ds_add_risk` | Add risk | `ds_risk` | `orderKind` eq `deal` (any stage) | `orderKind=risk`, `orderStatus=done` | `riskOf` |
| `ds_record_participation` | Record participation | `ds_participation` | `orderKind` eq `deal`; `dealStage` eq `decision` | `orderKind=participation`, `orderStatus=done` | `ofDeal` |
| `ds_record_monitoring` *(optional module)* | Record monitoring report | `ds_monitoring_report` | `orderKind` eq `deal`; `dealStage` eq `participation` | `orderKind=monitoringReport`, `orderStatus=done` | `ofDeal` |

Every `props` also carries `assignedTo={current_user_email}`.

After `ds_add_coinvestor` and `ds_add_commission`, link the new record to the
organisation in master: `onto_object_create_link` `concerns`, linkvalue `coInvestor`
or `toIntermediary`.

### `ds_set_approach_status`

Update action on the co-investor record (`orderKind` eq `coInvestorApproach`), select
prompt `newStatus` (`contacted` / `interested` / `committed` / `declined`),
`action: {"type":"update","props":{"approachStatus":"{newStatus}"},"require_scope_write":<deals>}`.

## 3. Forms

All: `answer_type` `serviceOrder`, team scope, plus `orderKind` (one-option select)
and `orderStatus` (one-option select) as in §0.

| Form | Fields (key · widget · required) |
|---|---|
| `ds_reject_deal` | `rejectionCode` · select (the code list) · yes; `rejectionNote` · textarea · yes; `decidedAt` · datepicker date · yes |
| `ds_assessment` | `scoreTeam`, `scoreMarket`, `scoreBusinessModel`, `scoreGovernance`, `scoreTicketSize`, `scoreStrategyFit` · select `1`…`5` · yes; `reviewNote` · textarea · yes; KPI block (all **required**): `expectedMultiple5y` · float; `growthPhase` · select; `activity`, `usps`, `teamTrackRecord` · textarea; `preMoney`, `postMoney` · float; `dealStructure` · select; `burnRateMonthly`, `cashBalance` · float; optional: `dealStructureNote` · text (not copied to the deal) |
| `ds_prior_round` | `priorRoundLabel` · text · yes; `priorRoundDate` · datepicker date · yes; `priorInvestmentAmount` · float · yes; `priorInvestorName` · text · yes |
| `ds_risk` | `riskText` · textarea · yes; `mitigationText` · textarea · yes; `riskLevel` · select `low`/`medium`/`high` · yes |

Why the KPI fields are required: an **empty optional form field is not stored**, and the
trigger input then keeps the literal text `{fieldName}` instead of a value. A required
field cannot be empty. If a KPI must be optional for a customer, split it into its own
form and its own trigger instead of making it optional here.

Keep the KPI fields required as built. If a customer wants them looser, the agent
setting up the workspace decides that for itself and records the decision and its
reason in the run log; the tested build has them required.

## 4. Functions (deals scope, `onto_function_create`)

`objekt` is always the **deal**. `set_property` effects use `props`. In effects,
`{result}` is the function's result; input names are written as `{name}`.

| Function | Inputs | Body | Effects on the deal |
|---|---|---|---|
| `ds_apply_rejection` | `objekt` object; `code`, `note`, `decided` string | `{"var":"code"}` | `dealStage=rejected`, `rejectionCode={code}`, `rejectionNote={note}`, `decidedAt={decided}`, `orderStatus=done` |
| `ds_apply_assessment` | `objekt`; `team`, `market`, `model`, `gov`, `ticket`, `fit` float | weighted score, below | `weightedScore={result}` and the six scores |
| `ds_apply_participation` | `objekt`; `amount`, `stake` float; `closed`, `instr` string | `{"var":"amount"}` | `dealStage=participation`, `investedAmount`, `stakePercent`, `closingDate`, `instrument`, `orderStatus=done` |
| `ds_commission_due` | `objekt` = **the agreement**; `invested` float | commission, below | on the agreement: `commissionStatus=due`, `commissionAmount={result}` |
| `ds_apply_kpis` | `objekt`; `multiple`, `pre`, `post`, `burn`, `cash` float; `phase`, `activity`, `usps`, `track`, `structure` string | runway, below | `expectedMultiple5y`, `growthPhase`, `activity`, `usps`, `teamTrackRecord`, `preMoney`, `postMoney`, `dealStructure`, `burnRateMonthly`, `cashBalance`, `runwayMonths={result}` |
| `ds_apply_monitoring` *(optional)* | `objekt`; `reported`, `level`, `nextdue`, `followon` string | `{"var":"level"}` | `lastReportDate`, `warningLevel`, `nextReportDue`, `followOnRound` |

Weighted score (weights from the intake; standard shown):

```json
{"round":[{"/":[{"+":[{"*":[{"var":"team"},25]},{"*":[{"var":"market"},20]},
  {"*":[{"var":"model"},20]},{"*":[{"var":"gov"},15]},
  {"*":[{"var":"ticket"},10]},{"*":[{"var":"fit"},10]}]},100]},2]}
```

Runway (months of cash at the current burn; `0` when burn is 0, so the function never divides by zero):

```json
{"if":[{">":[{"var":"burn"},0]},{"round":[{"/":[{"var":"cash"},{"var":"burn"}]},1]},0]}
```

Commission (reads the agreement's own fields with `field`):

```json
{"if":[{"==":[{"field":"commissionBasis"},"investedAmount"]},
  {"round":[{"/":[{"*":[{"var":"invested"},{"field":"commissionRate"}]},100]},2]},
  {"field":"commissionAmount"}]}
```

For `roundSize` and `fixedFee` the function keeps the amount entered in the
agreement and only switches the status to `due`. The due date is
`closingDate` + `commissionDueDays`; the build stores both values and does not
compute a date.

## 5. Triggers (deals scope, `onto_trigger_create`, `object_types` `["serviceOrder"]`, enabled)

| Key | `on` | Condition `props` | Function and inputs |
|---|---|---|---|
| `ds_on_rejection_inserted` | insert | `orderKind` eq `rejection`; `rejectionCode` notempty; `rejectionNote` notempty | `ds_apply_rejection` · `objekt={linked:concerns:ofDeal:udid}`, `code={rejectionCode}`, `note={rejectionNote}`, `decided={decidedAt}` |
| `ds_on_assessment_inserted` | insert | `orderKind` eq `assessment`; `scoreTeam` notempty; `scoreStrategyFit` notempty | `ds_apply_assessment` · `objekt={linked:concerns:ofDeal:udid}`, `team={scoreTeam}`, `market={scoreMarket}`, `model={scoreBusinessModel}`, `gov={scoreGovernance}`, `ticket={scoreTicketSize}`, `fit={scoreStrategyFit}` |
| `ds_on_participation_inserted` | insert | `orderKind` eq `participation`; `investedAmount` notempty; `closingDate` notempty | `ds_apply_participation` · `objekt={linked:concerns:ofDeal:udid}`, `amount={investedAmount}`, `stake={stakePercent}`, `closed={closingDate}`, `instr={instrument}` |
| `ds_on_assessment_kpis_inserted` | insert | `orderKind` eq `assessment`; `burnRateMonthly`, `cashBalance`, `expectedMultiple5y` notempty | `ds_apply_kpis` · `objekt={linked:concerns:ofDeal:udid}`, `multiple={expectedMultiple5y}`, `phase={growthPhase}`, `activity={activity}`, `usps={usps}`, `track={teamTrackRecord}`, `pre={preMoney}`, `post={postMoney}`, `structure={dealStructure}`, `burn={burnRateMonthly}`, `cash={cashBalance}` |
| `ds_on_closing_commission_due` | update, `changed: ["dealStage"]` | `orderKind` eq `deal`; `dealStage` eq `participation` | `ds_commission_due` · `objekt={linked:concerns:commissionFor:udid}`, `invested={investedAmount}` |
| `ds_on_monitoring_inserted` *(optional)* | insert | `orderKind` eq `monitoringReport`; `reportDate` notempty; `warningLevel` notempty | `ds_apply_monitoring` · `objekt={linked:concerns:ofDeal:udid}`, `reported={reportDate}`, `level={warningLevel}`, `nextdue={nextReportDue}`, `followon={followOnRound}` |

Effect shape: `{"type":"run_function","function":"<key>","inputs":{…}}`.

The commission is therefore triggered by the **closing that actually happened** (the
deal reaching `participation` through the participation form), not by the agreement
itself. A rejected deal never reaches that stage, so its agreement stays `agreed`;
set it to `void` by hand when the deal is closed out. **One commission agreement per
deal** — the placeholder returns all matches as a list. Paying the commission is
outside the platform; set `commissionStatus=paid` with `onto_object_set_property`
once it is paid.

Measured in the test: rate 2.5 % on 400 000 invested → `commissionAmount` 10 000,
status `due`; scores 5/3/4/4/5/2 → `weightedScore` 3.95.

KPI test: one deal with a full assessment (cash 1 800 000, burn 150 000 per month, pre-money
18 000 000, post-money 20 000 000, multiple 6.5, phase `seriesA`, structure `newShares`),
one prior investment (1 200 000, investor entered as text) and two risks (`medium`, `high`)
→ after one trigger interval the deal carries all KPI values, `runwayMonths` 12 and
`weightedScore` 4.1, and shows one `priorRoundOf` and two `riskOf` links from the records.

## 6. Typical errors

- Writing `dealStage=rejected` with `onto_object_set_property` → a rejection with no
  reason. Always use the form.
- Update triggers instead of insert triggers for form records → nothing happens.
- Widget keys in a different spelling than the property keys → the trigger
  placeholders no longer match; keep them identical (§0).
- Same linkvalue (`ofDeal`) for the commission agreement → the commission trigger
  resolves several records.
- `assignedTo` missing on a `form_answer` with `result_scope_id` → HTTP 400, action
  created with several scopes → HTTP 400, `neq` in an action condition → the button
  does not show (all three measured in venue-rental-handover).
