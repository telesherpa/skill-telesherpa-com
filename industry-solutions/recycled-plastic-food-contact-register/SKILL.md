---
name: recycled-plastic-food-contact-register
description: Use when an agent configures or operates an industry compliance and evidence-chain register on Telesherpa for recycled plastic food-contact materials under Commission Regulation (EU) 2026/2376 (amending Regulation (EU) 2022/1616) — covering chained Declarations P, A, B and C, agent-verified Union Register decontamination installation numbers (RIN/RON/RFN/RAN/RSN/NTN) and statuses, the cumulative 1% (w/w) additive budget under Declaration C, PET input quality limits (ISO 12418-2:2012), starter CSV reference tables for the 13 customs CN codes (Annex I Table 6) and 9 polymer types, goods-in acceptance gating, 5-year batch record retention, and 10-working-day authority export bundles.
version: "1.0"
author: Telesherpa
license: MIT
platforms: [linux, macos, windows]
---

# Recycled plastic food-contact register (Regulation (EU) 2026/2376)

**Location in the repo:** `industry-solutions/recycled-plastic-food-contact-register/` (standalone industry skill).
Load the platform skill first ([telesherpa-ontology-platform](../../telesherpa-ontology-platform/SKILL.md));
this skill assumes you can authenticate and call MCP tools on `mcp.telesherpa.com`.

**Who runs this:** pre-processors, recyclers, converters, food packers, and importers of
recycled plastic food-contact materials (FCM) running their own compliance register in
self-service. (Compliance consultants may also run one isolated scope set per client.)
You bring your own AI agent; Telesherpa holds the structured data model, the chained
evidence graph, supplier intake web forms, deadline monitoring, audit trail, and human
sign-off records. Telesherpa does not supply the AI.

**Included starter CSVs (ready for `upload_staging_csv`):**
- `cn-codes-annex-i-table-6.csv` — all 13 customs CN code lines from Annex I Table 6 with
  required declaration parts (`P`, `P, A or B`, `C`).
- `polymer-types.csv` — all 9 Annex III polymer codes (`PET`, `HDPE`, `LDPE`, `PP`, `PS`,
  `PA`, `PLA`, `PVC`, `O`) including the ISO 12418-2:2012 PET input thresholds.

**Language:** this file is English because agents read it. Answer operators and their
partners in their language. Keep MCP tool names, JSON keys, enum values, and EU code
identifiers verbatim.

## Search terms / Also known as

recycled plastic food contact, Regulation (EU) 2026/2376, Regulation (EU) 2022/1616,
Declaration P, Declaration A, Declaration B, Declaration C, FCM declaration of compliance,
Konformitätserklärung Recyclingkunststoff, Lebensmittelkontakt, rPET compliance,
Union Register RIN RON RFN RAN RSN NTN, decontamination installation status, 1% additive
allowance, ISO 12418-2:2012, customs CN codes Annex I Table 6, 10 working days authority
export, Regulation (EU) No 10/2011, Regulation (EC) No 1935/2004.

## Legal frame (reference only — the responsible human operator decides)

| Topic | Rule | Primary source |
|---|---|---|
| Scope & entry into force | Commission Regulation (EU) 2026/2376 of 28 Oct 2026 (OJ L 29.10.2026), amending Regulation (EU) 2022/1616; in force since **18 November 2026** | [EUR-Lex 2026/2376](https://eur-lex.europa.eu/eli/reg/2026/2376/oj/eng), Art. 3 |
| Mandatory DoC & goods-in ban | Declaration of compliance required at every marketing stage except retail (Art. 5a(1)). Operators shall **only accept** covered materials, articles or packed food accompanied by the appropriate declaration (Art. 5a(3)); recyclers shall only accept plastic input with **Declaration P** (Art. 7(1a)) | Reg. (EU) 2022/1616, Art. 5a(1)-(3), Art. 7(1a) |
| Four chained declarations | **Part P** (pre-processors: input origin, DRS/PCW/NTC split, batch no.), **Part A** (recyclers: RON/RFN/RIN, status, max/present recycled content, exit/entry/input/output), **Part B** (converters: RIN + batch nos., actual content, additives Reg. 10/2011, food contact conditions, SMLs, final-article flag), **Part C** (simplified declaration when composition is unchanged: parts >5% weight, RINs >5%, overall %, cumulative **1% w/w** additive budget per part) | Art. 29(1)-(5), Annex III Parts P, A, B, C |
| Union Register IDs & statuses | 6 unique 9-character IDs: `RAN`, `RON`, `RIN`, `RSN`, `RFN`, `NTN` (Art. 24(3)). Usable installation statuses at batch manufacture: `newly registered`, `being established`, `active` (Art. 4(8)). Non-compliant statuses: `inactive`, `suspended`, `audit pending`, `decommissioned` (Art. 24(4)). Recyclers must confirm accuracy every **6 months**; missing confirmation within **30 working days** sets status automatically to `inactive` (Art. 26(4), Art. 26a(1)(b)) | Art. 4(8), Art. 24, Art. 26, Art. 26a; [EC Plastic Recycling](https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/plastic-recycling_en) |
| PET input quality limits | Washed and dried PET PCW flake (max 5% non-food contact) tested per ISO 12418-2:2012 Annex A (or equivalent/higher): `m1/m0 <= 500 ppm`, `m2/m0 <= 200 ppm`, `m3/m0 <= 500 ppm`. Final rPET articles not for microwave or conventional ovens | Annex I Table 1 (Technology 1) |
| Customs release (13 CN lines) | Release for free circulation conditional on presenting the required declaration for 13 CN code lines (see `cn-codes-annex-i-table-6.csv`). Packed food, food processing equipment and appliances excluded | Art. 5a(7), Annex I Table 6 |
| Retail derogation & deadlines | Food packers need not pass a DoC to retailers/their distributors if labelling/docs carry required instructions and matching recycled content; on request they must supply a DoC within **10 working days** (competent authority) or **20 working days** (retailer/distributor) | Art. 5a(4) |
| Retention & digital format | Supporting docs must exist at issuance and reach authorities within **10 working days** (Art. 5a(5)). Recyclers and converters keep one quality record per batch and Declaration P/equivalent for **at least 5 years** (Art. 7(1a), 7(4), 8(1b)). Signed digital single document allowed if readable and printable with common software (Art. 5a(6)) | Art. 5a(5)-(6), Art. 7(1a), 7(4), Art. 8(1b) |
| Off-cuts and scraps | Reprocessing allowed if Reg. (EU) No 10/2011 Art. 10(2) (except (c)(i)) is met and off-cuts carry Declaration B or C including Reg. 10/2011 Annex IV point 10 info | Art. 8(1a) |
| Transitional deadlines | Until **18 February 2027**: products needing A or B may still be placed on the market with 2022 legacy templates. Until **18 May 2027**: products newly needing P or C may be placed on the market without them. Articles made from those products may be sold until exhaustion of stocks | Reg. (EU) 2026/2376, Art. 2(1)-(3) |

Store legal reference notes with a `sourceUrl`; never hard-code regulatory exemptions into
an automated approval without human confirmation.

## Architecture: scopes, confidentiality and GDPR

Separate internal formulations, supplier submissions, and 5-year archived evidence via
dedicated Telesherpa scopes:

| Scope | Purpose | Access rights |
|---|---|---|
| `<org>-fcm-register` (working) | All active operators, RIN installations, batches, declarations (P/A/B/C), products, customs shipments, reference codes, and open compliance orders | Internal QA/compliance team write; management/auditors optional read |
| `<org>-fcm-intake` (optional supplier intake) | External supplier web forms (`onto_formdef_create`) for submitting Declarations P/A/B/C and test reports without exposing internal BOMs or other suppliers | External submitters write via form link only; internal QA reviews and links into working scope |
| `<org>-fcm-archive` (optional 5-year retention) | Closed compliance cycles, signed PDFs, and batch quality records retained >= 5 years (Art. 7(4), 8(1b)) | Read-only after transfer |

**Confidentiality & GDPR rules:**
- Collect only business entity details and business role contacts (e.g. `qa@example.com`).
  Record signer name and role strictly as required by Annex III Section 4 of the signed
  declaration — never store private personal data.
- In Part A, fields `2.2.2`–`2.2.4` (Entry/Input/Output quality assessment) may stay
  blank on the B2B declaration if `2.2.5` ("Yes — available to competent authority within
  10 working days") is ticked; keep detailed batch QC records inside the internal scope
  and share only the B2B declaration downstream.
- If a consultant operates this register for multiple clients, create one scope set per
  client and never mix two clients in one scope.

## Step-by-step configuration on Telesherpa (`mcp.telesherpa.com`)

### Step 1 — Create scopes and assign rights

1. Create the working scope (and optional intake/archive scopes) with `ontouser_scope_create`.
2. Inspect available base object types with `ontouser_scope_types` and enable the types
   needed for your workspace with `ontouser_scope_types_set`.
3. Keep all working and archive scopes private (`ontouser_scope_set_visibility`).
4. Assign team permissions with `ontouser_team_set_scope_rights` and default write scope
   with `ontouser_team_set_write_scope`.

### Step 2 — Configure the data model (types, property sets, properties)

Create custom property sets (`onto_property_set_create`) and property definitions
(`onto_property_def_create`), then verify every type with `onto_type_show`.

| Entity / Object type | Key properties (all records carry `sourceUrl` and `verifiedAt`) |
|---|---|
| `businessOperator` | `entityName`, `operatorRole` (`preProcessor` / `recycler` / `converter` / `foodPacker` / `importer` / `distributor`), `address`, `country`, `fcmRon` (9-char RON if recycler), `competentAuthorityName`, `competentAuthorityCountry`, `competentAuthorityRegNo`, `businessContactEmail` |
| `decontaminationInstallation` | `installationName`, `fcmRin` (9-char RIN), `fcmRfn` (RFN), `basisType` (`RAN` / `RSN` / `NTN` / `exempt`), `basisNumber` (RAN/RSN/NTN or EFSA Q-no.), `technologyNo` (`1` PET / `2` closed loop / `novel`), `registrationStatus` (`newly registered` / `being established` / `active` / `inactive` / `suspended` / `audit pending` / `decommissioned`), `productionStartDate`, `lastConfirmedAt`, `nextConfirmDueAt` (+6 months), `statusCheckedAt`, `sourceUrl` (EU Food & Feed Information Portal) |
| `plasticBatch` | `batchNumber` (unique per stage), `manufacturingStage`, `polymerType` (`PET` / `HDPE` / `LDPE` / `PP` / `PS` / `PA` / `PLA` / `PVC` / `O`), `origin` (`EU` / `non-EU` — `non-EU` if >=10% third-country waste), `drsPct`, `pcwPct`, `ntcPct`, `ntnNumber`, `iso12418M1Ppm` (<=500), `iso12418M2Ppm` (<=200), `iso12418M3Ppm` (<=500), `cnCode` (if imported), `isOffcutReprocess` (bool), `goodsInStatus` (`blocked` / `accepted` / `quarantined`), `retentionUntil` (+5 years) |
| `complianceDeclaration` | `declarationPart` (`P` / `A` / `B` / `C`), `templateVersion` (`2022_legacy` / `2026_2376`), `issuedAt`, `productDesignation`, `cnCode`, `preProcessingStage` (Part P: `partiallyPreProcessed` / `plasticInput`), `qaCertBody` (Part P 2.3.2), `rinStatusAtManufacture` (Part A/B: `newly registered` / `being established` / `active`), `partA225AuthorityCommit` (bool), `maxRecycledContentPct`, `actualRecycledContentPct`, `restrictionsOfUse`, `partBProductStage` (`furtherConversion` / `finalMaterialOrArticle`), `foodTypes`, `timeTempConditions`, `surfaceVolumeRatio`, `addedSubstancesSmlJson`, `isMultiLayer` (bool, Part B 3.2.7), `reg10_2011Compliant` (bool), `additiveInPct`, `additiveAddedPct`, `additiveOutPct` (Part C 2.4.4, must be `<= 1.0`), `signerName`, `signerRole`, `signedPdfAttached` (bool), `reviewStatus` (`unchecked` / `valid` / `deficient` / `blocked`), `sourceUrl` |
| `finishedProduct` | `productCode`, `productName`, `totalPlasticWeightG`, `partsRecycledBreakdownJson` (parts >5% of total plastic weight + RINs contributing >5% of recycled content), `overallRecycledContentPct` (`sum(parts)/total*100`), `cnCode`, `retailDerogationUsed` (bool, Art. 5a(4)), `labellingMatchesDoC` (bool), `iso7000Ref1641Required` (bool, Art. 5(3)(e)) |
| `customsShipment` | `shipmentRef`, `importDate`, `cnCode` (validated against `cn-codes-annex-i-table-6.csv`), `requiredDeclarationPart` (`P` / `P, A or B` / `C`), `customsStatus` (`missingDoC` / `readyForRelease` / `released` / `held`) |
| `serviceOrder` | `orderKind` (`goodsInCheck` / `rinStatusAudit` / `authorityExport10d` / `retailerRequest20d` / `transitionMigration`), `dueDate`, `orderStatus` (`open` / `closed`), `aiPreCheckReport`, `findings`, `signedOffBy`, `signedOffAt`, `result` (`approved` / `rejected`), `decisionReason` |

### Step 3 — Load the starter reference CSVs

Import the two included starter CSVs so your agent validates CN codes and polymer enums
directly from the workspace instead of hard-coding them:

1. Upload `cn-codes-annex-i-table-6.csv` and `polymer-types.csv` (base64-encoded) via
   `upload_staging_csv`.
2. Process the staged CSVs with `onto_import_run_source` (and check progress with
   `onto_import_run_status`) into reference objects in your working scope.

### Step 4 — Link the evidence chain

Check available link types in your workspace with `onto_link_index`, then connect objects
with `onto_object_create_link` (using semantic `linkvalue` labels where a generic link
type is reused):

- `businessOperator` —`operates`→ `decontaminationInstallation`
- `businessOperator` —`issues`→ `complianceDeclaration`
- `plasticBatch` —`manufacturedAt`→ `decontaminationInstallation`
- `plasticBatch` —`accompaniedBy`→ `complianceDeclaration` (Parts P, A, or B)
- `complianceDeclaration` (A) —`tracesToInput`→ `complianceDeclaration` (P)
- `complianceDeclaration` (B) —`tracesToDecontamination`→ `complianceDeclaration` (A)
- `complianceDeclaration` (C) —`basedOn`→ `complianceDeclaration` (A or B, or prior C)
- `finishedProduct` —`provenBy`→ `complianceDeclaration` (C)
- `finishedProduct` —`usesInstallation`→ `decontaminationInstallation` (RINs >5%)
- `customsShipment` —`presentsToCustoms`→ `complianceDeclaration`
- `serviceOrder` —`concerns`→ `plasticBatch` | `complianceDeclaration` | `decontaminationInstallation` | `customsShipment`

Inspect the full upstream/downstream chain at any time with `onto_object_graph`.

### Step 5 — Set up supplier intake web forms

Create structured web forms for external suppliers (pre-processors, recyclers, converters)
using `onto_formdef_create` followed by `onto_formdef_save`:

1. **Form `Supplier Declaration Intake (P/A/B/C)`:** captures `declarationPart`,
   issuer name/address/country, `fcmRin` & `rinStatusAtManufacture`, `batchNumber`,
   `polymerType`, `cnCode` (if non-EU/imported), `actualRecycledContentPct`, Part C
   `additiveOutPct`, and requires uploading the signed single-file PDF declaration
   (Art. 5a(6)).
2. **Form submissions:** pre-fill or inspect submissions with `prepare_form_answer`,
   `show_form_answer`, `submit_form_answer`, and `resolve_form_answer`. Attach uploaded
   PDFs to the created `complianceDeclaration` object with `upload_file_to_object` and
   extract structured fields with `onto_file_structured` / `get_document`.

### Step 6 — Configure triggers, functions, and views

Keep automation lean and transparent with `onto_trigger_create`, `onto_function_create`,
`onto_interface_create_def`, and `onto_startcard_save`:

- **Goods-in gatekeeper (Art. 5a(3), Art. 7(1a)):** when a new `plasticBatch` is created
  without a valid `accompaniedBy` link to a `complianceDeclaration` (or with
  `reviewStatus != valid`), set `goodsInStatus = blocked`, open a `serviceOrder`
  (`orderKind = goodsInCheck`), and alert QA via `ontouser_notification_send`.
- **Agent-driven RIN status & 6-month reminder (Art. 4(8), Art. 26(4), Art. 26a(1)(b)):**
  flag any `decontaminationInstallation` whose `registrationStatus` is not in
  `{newly registered, being established, active}`, or whose `nextConfirmDueAt` is within
  30 / 10 days. Open a `rinStatusAudit` order so your AI agent checks the RIN in the EU
  Food & Feed Information Portal and records `statusCheckedAt` + `sourceUrl` (no external
  webhook or `http_call` connector required).
- **1% cumulative additive guard (Art. 29(4), Annex III Part C 2.4.4):** compute
  `additiveOutPct = additiveInPct + additiveAddedPct`; if `additiveOutPct > 1.0`, set
  `reviewStatus = blocked` (composition change requires Declaration B, not C).
- **PET ISO 12418-2:2012 input guard (Annex I Table 1):** for `polymerType = PET` input
  batches, flag if `iso12418M1Ppm > 500`, `iso12418M2Ppm > 200`, or `iso12418M3Ppm > 500`.
- **Transition deadline watch (Art. 2 Reg. 2026/2376):** monitor `templateVersion = 2022_legacy`
  declarations ahead of **18 February 2027** (Parts A & B) and missing P/C declarations
  ahead of **18 May 2027**; open `transitionMigration` orders for affected suppliers.
- **Start cards & views (`onto_interface_create_def`, `onto_startcard_save`):**
  1. Blocked goods-in batches (`goodsInStatus = blocked`)
  2. Installations with non-compliant status or semi-annual check due within 30 days
  3. Open authority exports (10-working-day SLA) & retailer requests (20-working-day SLA)
  4. Legacy 2022 declarations / missing P & C ahead of Feb/May 2027 deadlines
  5. Customs shipments with `customsStatus = missingDoC`

## Operating workflows (end to end via MCP)

1. **Goods-in verification (AI pre-check + human release):**
   - Supplier submits declaration PDF via web form or email; upload with
     `upload_file_to_object` and parse with `onto_file_structured` / `get_document`.
   - Your AI agent checks: (a) right declaration part for stage (P/A/B/C), (b) `fcmRin`
     verified in the EU Food & Feed Information Portal with `statusCheckedAt` + `sourceUrl`
     and status in `{newly registered, being established, active}` at batch manufacture,
     (c) PET ISO 12418-2:2012 limits if Part P PET, (d) `actualRecycledContentPct <= maxRecycledContentPct`
     (or Part B 3.2.1(A) flagged), (e) Part C `additiveOutPct <= 1.0%`, (f) CN code
     present if non-EU/imported.
   - Agent writes pre-check findings into the open `serviceOrder` (`onto_object_update`).
   - Named QA person reviews exceptions, sets `result = approved`, `signedOffBy`,
     `signedOffAt`, adds a signed comment (`onto_object_addcomment`), sets
     `goodsInStatus = accepted`, and closes the order. **The agent never signs off.**
2. **Customs pre-clearance (13 CN codes, `cn-codes-annex-i-table-6.csv`):**
   - Match `cnCode` against the imported reference table:
     - `ex 3915 90 20` -> requires **Declaration P**
     - `ex 3907 61 00`, `ex 3907 69 00` -> requires **Declaration P, A or B**
     - `ex 3923 30 10`, `ex 3923 30 90`, `ex 3920 62 19`, `ex 3920 62 90`,
       `ex 3919 10 80`, `ex 3919 90 80`, `ex 3923 10 90`, `ex 3923 90`,
       `ex 3924 10 00`, `ex 3924 90 00` -> requires **Declaration C**
   - Verify the declaration states the exact import CN code (Annex III fields 1.3 / 1.2.7 / 1.2.2)
     and set `customsStatus = readyForRelease`.
3. **10-working-day authority export (Art. 5a(4), Art. 5a(5), Art. 7(1a)):**
   - Open a `serviceOrder` (`orderKind = authorityExport10d`, `dueDate = today + 10 working days`).
   - Traverse the full chain with `onto_object_graph` (product -> C -> B -> A -> P -> RIN).
   - Export structured evidence tables with `onto_report_json` / `onto_report_csv` and
     collect all linked signed PDF declarations + batch quality records via `get_document`.
   - Human QA signs off the bundle before external transmission.
4. **5-year archiving (Art. 7(1a), 7(4), 8(1b)):**
   - Keep one quality record per batch and all received Declarations P/A/B/C for at least
     5 years (`retentionUntil`), optionally mirrored to the read-only archive scope.

## Boundary

| In Telesherpa | Outside Telesherpa |
|---|---|
| Structured data model, chained P/A/B/C evidence graph, starter CN/polymer reference tables, supplier web forms, agent-driven RIN status & deadline monitoring, 1% additive & ISO limit checks, AI pre-check logs, human sign-off audit trail, 10-day export bundle, 5-year archive | Official EU electronic registration system entries (Art. 24a), laboratory testing (ISO 12418-2:2012, migration testing under Reg. 10/2011), customs declarations (ATLAS / EU Single Window), legally signing declarations of compliance, binding legal advice |

## Before you claim anything — the checks

| # | Check | MCP query |
|---|---|---|
| 1 | Working (and optional intake/archive) scopes exist with private visibility | `ontouser_scope_index` |
| 2 | All 7 object types carry the configured property definitions | `onto_type_show` |
| 3 | Starter CSVs (`cn-codes-annex-i-table-6.csv`, `polymer-types.csv`) are staged and imported | `onto_import_run_status` |
| 4 | Required link types are confirmed | `onto_link_index` |
| 5 | Supplier intake web form exists and is saved | `list_formdefs`, `show_formdef` |
| 6 | Triggers, functions, interfaces and start cards are active | `onto_trigger_index`, `onto_function_index`, `onto_interface_index`, `onto_startcard_index` |
| 7 | One test product/batch shows a complete linked chain to a declaration PDF and RIN | `onto_object_graph` |
| 8 | One closed `serviceOrder` carries named human sign-off and signed comment | `onto_object_show` |

A status message quotes the read-back values; "everything is set up" is not a status.
