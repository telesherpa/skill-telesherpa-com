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
| `ds_risks` | `orderKind = risk` | deal (`concerns` / `riskOf` → `serviceOrder`, prop `name`); `riskText`; `mitigationText`; `riskLevel` | filter level |
| `ds_prior_rounds` | `orderKind = priorRound` | deal (`concerns` / `priorRoundOf`); `priorRoundLabel`; `priorRoundDate` (`datum`); `priorInvestorName`; `priorInvestmentAmount` (`waehrung`) | sort date asc |

The pipeline view can additionally show `growthPhase`, `expectedMultiple5y`, `runwayMonths` and `postMoney` as columns.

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

**Measured:** all seven views and the card were saved and read back
(`ontouser_interface_show`, `onto_startcard_save`). Open each once as manager before
handing over.

## 3. Roles (as built and measured)

| Role | `_master` | `_deals` | `_team` | What they do |
|---|---|---|---|---|
| Decision-maker (owner, manager) | R W M | R W M | R W M | builds the workspace; records participations, rejections, commission agreements |
| Reviewer | R | R W | R | moves stages, records assessments, co-investors, monitoring reports, rejections |

The platform has three levels per scope (read, write, manage). The action buttons
above need write in `_deals`. The basic build does **not** separate reviewers from
decision-makers: whoever can write in `_deals` can also reject or record a
participation. Treat "only the decision-maker rejects or closes" as a working rule
agreed at intake unless the customer takes the optional variant in §4.

Grant reviewers access in this order:

1. If the reviewer already has an account you manage, set the rights per scope with
   `ontouser_team_set_scope_rights` (`can_read` / `can_write` / `can_manage_scope`, 0/1).
   The call only writes rights — no secret is involved.
2. Only when the reviewer has no account yet (or must become a managed account first):
   create an invite code with `create_invite_code` — one per scope, or one bundle code for
   all three. Keep it tight (`max_uses`, `expires_days`), hand the code to the person and
   never store it in an object, comment or log; revoke what is unused with
   `revoke_invite_code`. Creating a code needs `can_manage_scope` on the scope.

Then check with the reviewer's own account that the buttons appear (see the platform skill,
`references/features/scopes-and-permissions.md`).

## 4. Optional variant: intermediaries and a separate decision-maker (several scopes)

> **Optional.** Offer this variant only if the customer asks for it. It follows the
> pattern of the shift-planning skill. Check each point under "Proof needed" with a
> second account before you hand over.

Pattern source: [shift-planning](../../../industry-solutions/shift-planning/SKILL.md)
(core rules 1, 2, 9, 10, 11) and its
[phase3.md](../../../industry-solutions/shift-planning/references/phase3.md) §3 (accounts)
and §5 (actions). The idea is the same: the person who must see only part of the data
gets **no grant on the data scope**; they reach their part through a person link and
scope bridges.

**4.1 Intermediaries see only their own deals.**

- Keep each intermediary as a `person` in `_master` whose email is their login, and
  give them a managed account (`create_invite_code` with kind `management`). Rights as
  in phase3.md §3: `_master` read only, `_team` read and write, **no grant on `_deals`**.
- A person link opens the **whole linked object**, including its comments and
  properties. A deal carries scores, rejection reasoning and commission terms, so the
  intermediary must never be linked to the deal itself. Create one separate
  `serviceOrder` per deal — an **intermediary status** record (`orderKind=intermediaryStatus`)
  — that holds only what the intermediary may see: the stage, the outcome (open /
  rejected / participation, without the reasoning) and their own commission status.
  Link that record to the intermediary's `person` (`concerns`, linkvalue `forIntermediary`)
  and to the deal (`concerns`, linkvalue `statusOf`). A function keeps it in step with the deal.
- Team views for the intermediary use `data_scope_id` = `<deals>` and a `person` block
  as in shift-planning §7; bridge actions carry the `linked_to_user` guard (core rule 11).

**4.2 Reviewer separated from decision-maker.**

- Add a fourth scope `<company>_decisions` for the rejection, participation and
  commission records. Their form actions use `result_scope_id` = `<decisions>` and
  `require_scope_write` on that scope (core rule 10). Reviewers get read and write on
  `_deals` only, decision-makers write on `_decisions` as well.
- The platform has no "reviewer" role of its own; the separation comes from the scope
  grant, as in shift-planning (manager rights versus no rights).

**Proof needed (open points).**

1. Whether the triggers and functions that copy values onto the deal still run when the
   record lies in `_decisions` and the deal in `_deals` (cross-scope effects).
2. Whether the intermediary account sees exactly its own status records and nothing else
   (second account required; check with the account's own session, not as manager).
3. Whether a reviewer without write on `_decisions` really gets no reject / participation
   buttons, and whether an action can additionally be restricted to scope managers.
4. Whether the two additional record kinds fit the form-action pattern of
   [forms-actions.md](forms-actions.md) without the `assignedTo` / single-scope rules
   changing.

Until these are proven, do **not** give an intermediary any grant on `_deals`, and do
not promise row-level privacy. Intermediaries stay `organisation` rows in master and
are reported to outside the platform.
