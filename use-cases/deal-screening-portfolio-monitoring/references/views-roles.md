# Views, start card and roles — deal screening

## 1. Manager views (deals scope)

Created with `onto_interface_create_def`, `scope_id` = `<deals>`, `object_type_ids` =
[id of `serviceOrder`]. All have `"elements":["filter","table"]`,
`"access":{"require":"write"}`, `"table":{"from":"objects","type":"serviceOrder", …}`,
a hidden first column `{"key":"udid","system":"udid","hidden":true}`, and filter rows
in `table.wo` (operators `=`, `!=`). `filter` and `sort` name **column keys**.

| Key | `table.wo` | Columns | Filter / sort |
|---|---|---|---|
| `ds_pipeline` | `orderKind = deal`, `dealStage != rejected`, `dealStage != participation` | name; company (`link concerns`, `richtung vorwaerts`, `linkvalue ofCompany`, `type organisation`, `prop name`); `dealStage` (with `werte` labels); `receivedDate` (`format datum`); `askAmount` (`waehrung`); `weightedScore` (`zahl`); `dealSource` | filter stage, source; sort received asc |
| `ds_rejections` | `orderKind = deal`, `dealStage = rejected` | name; `rejectionCode`; `rejectionNote`; `decidedAt`; `sector`; `country` | filter reason, sector, country; sort decided desc — this is the list for "why do we say no" |
| `ds_portfolio` | `orderKind = deal`, `dealStage = participation` | name; `investedAmount`; `stakePercent`; `closingDate`; and, with the monitoring module, `warningLevel`, `lastReportDate`, `nextReportDue`, `followOnRound` | filter warning, follow-on; sort next report due asc |
| `ds_commissions` | `orderKind = commissionAgreement` | name; intermediary (`concerns` / `toIntermediary` → `organisation`); deal (`concerns` / `commissionFor` → `serviceOrder`); `commissionRate`; `commissionBasis`; `commissionAmount`; `commissionDueDays`; `commissionStatus` | filter status |

Without the monitoring module, drop the four report columns from `ds_portfolio`.

## 2. Team view and start card (team scope)

A start card may only point at a view in the **same** scope. Create a team
counterpart first, then the card:

- `ds_team_pipeline` in `<team>`: same `wo` and columns as `ds_pipeline`, plus
  `"scopes":["<company>_deals"]` inside `table` (restricts rows to the deals scope;
  name the restriction in the view's `description`) and `"access":{"require":<deals>}`.
- `onto_startcard_save` with `scope_id` = `<team>`, `iface` = `ds_team_pipeline`.
  Read back: the card returns `url` `/ontouser/interface/show/ds_team_pipeline`.

Add further team counterparts (rejections, portfolio, commissions) the same way if
the customer wants them on the start page.

**Measured:** all five views and the card were saved and read back
(`ontouser_interface_show`, `onto_startcard_save`). How they render rows in the
browser was not checked in the test build — open each once as manager before
handing over.

## 3. Roles

| Role | `_master` | `_deals` | `_team` | What they do |
|---|---|---|---|---|
| Decision-maker (owner, manager) | R W M | R W M | R W M | builds the workspace; records participations, rejections, commission agreements |
| Reviewer | R | R W | R | moves stages, records assessments, co-investors, monitoring reports, rejections |

The platform has three levels per scope (read, write, manage). The action buttons
above need write in `_deals`. This build does **not** separate reviewers from
decision-makers by rights: whoever can write in `_deals` can also reject or record a
participation. Whether an action can be limited to scope managers was not tested;
until it is, treat "only the decision-maker rejects or closes" as a working rule
agreed at intake, and do not invent a guard.

Grant reviewers access with an invite code (`create_invite_code`) or
`ontouser_team_set_scope_rights`; check with the reviewer's own account that the
buttons appear (see the platform skill, `references/features/scopes-and-permissions.md`).

## 4. Intermediaries — not part of this build

An intermediary who should see **only the deals they introduced** is not covered.
A read grant is per scope, not per row: whoever can read `_deals` reads every deal,
every rejection reason and every commission. A view filter does not change that.

Do **not** give an intermediary any grant on `_deals`. Keep intermediaries as
`organisation` rows in master and report to them outside the platform. If a customer
insists, file `ontouser_service_request` describing the need.
