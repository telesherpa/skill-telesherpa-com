---
name: pfas-firefighting-foam-management-plan
description: Use when an agent configures or operates a PFAS firefighting foam register and a site-specific "PFAS-containing firefighting foams management plan" (Schaummanagementplan, Managementplan für PFAS enthaltende Feuerlöschschäume) on Telesherpa under Commission Regulation (EU) 2025/1988, REACH Annex XVII entry 82 — covering sites and use categories with their transition deadlines (23 April 2027, 23 October 2030, 31 December 2030, 23 October 2035), foam equipment and portable fire extinguishers, foam stock and batches, laboratory results for the sum of all PFAS against the 1 mg/L limit and the 50 mg/L derogation for fluorine-free foam from cleaned equipment, cleaning and transition to fluorine-free foam, incidents, releases, separate collection and adequate treatment of unused foam and PFAS-containing waste including wastewater, labelling checks (paragraphs 8 to 10), the five mandatory management plan contents (paragraph 7(d)(i) to (v)), annual review, 15-year availability for authority inspection, external web forms for laboratories, cleaning companies, inspectors and waste contractors, starter CSV reference tables, and an authority inspection export.
version: "1.0"
author: Telesherpa
license: MIT
platforms: [linux, macos, windows]
---

# PFAS firefighting foam register and management plan (Regulation (EU) 2025/1988, REACH Annex XVII entry 82)

**Location in the repo:** `industry-solutions/pfas-firefighting-foam-management-plan/` (standalone industry skill).
Load the platform skill first ([telesherpa-ontology-platform](../../telesherpa-ontology-platform/SKILL.md));
this skill assumes you can authenticate and call MCP tools on `mcp.telesherpa.com`.

**Who runs this:** operators that still use or hold firefighting foam with a concentration
equal to or greater than 1 mg/L for the sum of all PFAS, for example establishments covered
by Directive 2012/18/EU (Seveso III), offshore oil and gas installations, military and
civilian ships, civilian airports, industrial sites, foam stock holders, and works fire
brigades. Fire-protection consultants, cleaning and decontamination companies, and
laboratories may also run one isolated scope set per client. You bring your own AI agent;
Telesherpa holds the structured data model, the linked evidence, external intake web forms,
deadline monitoring, the audit trail, and human sign-off records. Telesherpa does not
supply the AI.

**Included starter CSVs (ready for `upload_staging_csv`):**
- `transition-deadlines-eu-2025-1988.csv` — every placing-on-the-market and use rule of
  entry 82 with its concentration limit, end date or start date, and paragraph.
- `management-plan-requirements.csv` — the conditions of use in paragraph 7(a) to (c), the
  five mandatory contents of the management plan in paragraph 7(d)(i) to (v), the annual
  review, the 15-year availability, and the labelling rules in paragraphs 8 to 10.

**Language:** this file is English because agents read it. Answer operators and their
partners in their language. Keep MCP tool names, JSON keys, enum values, and EU code
identifiers verbatim.

## Search terms / Also known as

PFAS firefighting foam management plan, PFAS-containing firefighting foams management plan,
foam management plan, Regulation (EU) 2025/1988, REACH Annex XVII entry 82, PFAS foam
transition periods, PFAS firefighting foam register, fluorine-free foam transition
compliance, 1 mg/L sum of all PFAS, 50 mg/L derogation cleaned equipment, PFAS foam
labelling, PFAS foam waste and wastewater collection, annual review 15 years,
PFAS Feuerlöschschaum Managementplan, Schaummanagementplan, Managementplan für PFAS
enthaltende Feuerlöschschäume, Verordnung (EU) 2025/1988, REACH Anhang XVII Eintrag 82,
PFAS Löschschaum Verbot Fristen, PFAS Löschschaum Register, Feuerlöschschaum Umstellung
fluorfrei Reinigung Nachweis, Managementplan PFAS Vorlage, AFFF Ersatz.

## Legal frame (reference only — the responsible human operator decides)

Primary source for every row: Commission Regulation (EU) 2025/1988 of 2 October 2025,
[EUR-Lex EN](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32025R1988),
[EUR-Lex DE](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX%3A32025R1988).
Published in the Official Journal on 3 October 2025; in force on the twentieth day after
publication (Art. 2), i.e. 23 October 2025.

| Topic | Rule | Paragraph of entry 82 |
|---|---|---|
| PFAS definition | "any substance that contains at least one fully fluorinated methyl (CF3) or methylene (CF2) carbon atom (without any H/Cl/Br/I attached to it)" | column 1 |
| Firefighting foam | "any mixture to fight fires with foam and includes but is not limited to firefighting foam concentrates and firefighting foam solutions to produce the foam" | 11(b) |
| Portable fire extinguisher | hand-held extinguisher of not more than 20 kg in working order (EN 3-7); mobile extinguisher of not more than 150 litres (EN 1866); spray can extinguisher (EN 16856) | 11(a) |
| Stock of not-utilised firefighting foam | "firefighting foam which has not yet been used to fight fires" | 11(c) |
| General ban | Shall not be placed on the market or used as of **23 October 2030** in firefighting foams at **>= 1 mg/L** for the sum of all PFAS | 1 |
| Substances carved out of paragraph 1 but counted in the sum | PFOS, PFOA, PFHxS and related compounds (Annex I to Regulation (EU) 2019/1021); C9-C14 PFCAs (entry 68); PFHxA and related substances for uses restricted under entry 79. Their own rules continue to apply | 2, 3 |
| 50 mg/L derogation | PFAS in **fluorine-free** firefighting foams originating from equipment cleaned in accordance with best available techniques, **excluding portable fire extinguishers**, shall not exceed **50 mg/L** for the sum of all PFAS. Commission review no later than **23 October 2030** | 4 |
| Placing on the market, portable extinguishers | allowed until **23 October 2026**; alcohol-resistant foams in portable extinguishers until **23 April 2027** | 5(a), 5(b) |
| Placing on the market, long derogation | until **23 October 2035** for foams for (i) establishments covered by Directive 2012/18/EU (civilian aviation, including civilian airports, not covered), (ii) offshore oil and gas installations, (iii) military vessels, (iv) civilian ships with foams placed on board before 23 October 2025 | 5(c) |
| Use, training and fire services | until **23 April 2027** for (i) training and testing, except functional testing of firefighting systems provided all releases are contained; (ii) public fire services and private fire services exercising that function, except where they intervene at industrial fires at Seveso establishments and use the foams and equipment for that purpose only | 6(a) |
| Use, portable extinguishers | until **31 December 2030** | 6(b) |
| Use, long derogation | until **23 October 2035** for the cases in 5(c); Commission review before the end of that period | 6(c) |
| Conditions of use | As of **23 October 2026**, use of PFAS in firefighting foams at >= 1 mg/L "pursuant to paragraph 1 and paragraph 6, point (c)" is subject to paragraph 7: (a) only for fires involving flammable liquids (class B fires); (b) emissions and direct and indirect human exposure as low as technically and practically possible; (c) separate collection of unused foam stock and PFAS-containing waste, including wastewater, where technically and practically possible, and adequate treatment so that the PFAS content is destroyed or irreversibly transformed; (d) a site-specific management plan | 7 |
| Management plan contents | (i) details of the use conditions and volumes on site, documenting how (b) is met; (ii) information on collection and adequate treatment pursuant to (c); (iii) details on the type and methods of cleaning and maintenance of equipment; (iv) plans for accidental leakage/spillage, including where relevant documentation of follow-up actions; (v) a strategy for substituting PFAS-containing foams with fluorine-free foams | 7(d)(i)-(v) |
| Review and availability | "The management plan shall be reviewed annually and be kept available for at least 15 years for inspection, on request, by competent authorities." | 7 |
| Labelling, placing on the market | As of **23 October 2026**, foams at >= 1 mg/L placed on the market, excluding portable fire extinguishers, labelled per paragraph 10, in the official language(s) of the Member State(s) unless provided otherwise | 8 |
| Labelling, users | As of **23 October 2026**, users ensure that unused foam stock and PFAS-containing waste, including wastewater, from foam use are labelled per paragraph 10 at >= 1 mg/L, in the official language(s) of the Member State(s) where they are generated and will be treated, unless provided otherwise | 9 |
| Label wording | EN: "WARNING: Contains per- and polyfluoroalkyl substances (PFAS) with a concentration equal to or greater than 1 mg/L for the sum of all PFAS". DE: "ACHTUNG: Enthält per- und polyfluorierte Alkylsubstanzen (PFAS) mit einer Konzentration größer/gleich 1 mg/l für die Summe aller PFAS". Visibly, legibly and indelibly marked | 10 |

**Scope of paragraph 7 — record the operator's own assessment.** The binding text applies
paragraph 7 to use "pursuant to paragraph 1 and paragraph 6, point (c)". Recital 39 refers
to measures during the five-year and ten-year transitional periods. The German Environment
Agency guidance of February 2026
([UBA Hintergrund Februar 2026](https://www.umweltbundesamt.de/system/files/medien/479/publikationen/2026-03/UBA_HG_Feuerloeschschaum.pdf),
sections 2.2.6 and 3.9) names Seveso III establishments, offshore oil and gas installations,
and shipping. Store the operator's applicability assessment per site in
`managementPlanApplicability` with `sourceUrl`; never decide it automatically.

**Recital 39 on adequate treatment (explanatory, not operative text):** biological
wastewater treatment and incineration of PFAS-containing waste below 1 100 °C should be
excluded. Record the treatment method and let the responsible person confirm adequacy.

Store legal reference notes with a `sourceUrl`; never hard-code regulatory exemptions into
an automated approval without human confirmation.

## Architecture: scopes, confidentiality and GDPR

| Scope | Purpose | Access rights |
|---|---|---|
| `<org>-pfas-foam-register` (working) | Sites, equipment, foam stock, lab tests, cleaning and transition actions, incidents and waste, management plan versions, reviews, labelling checks, reference tables, open orders | Internal EHS / fire-protection team write; management and auditors optional read |
| `<org>-pfas-foam-intake` (optional external intake) | External web forms (`onto_formdef_create`) for laboratories, cleaning companies, inspectors, and waste contractors to submit reports without seeing internal data | External submitters write via form link only; internal team reviews and links into the working scope |
| `<org>-pfas-foam-archive` (optional long-term retention) | Released management plan versions, reviews, and evidence kept available for at least 15 years (paragraph 7) | Read-only after transfer |

**Confidentiality & GDPR rules:**
- Collect business entity details and business role contacts only (e.g. `ehs@example.com`).
  Record a sign-off by name and role only where the operator needs it for its own audit
  trail. Never store private personal data.
- If a consultant or service provider runs this register for several clients, create one
  scope set per client and never mix two clients in one scope.

## Step-by-step configuration on Telesherpa (`mcp.telesherpa.com`)

### Step 1 — Create scopes and assign rights

1. Create the working scope (and optional intake/archive scopes) with `ontouser_scope_create`.
2. Inspect available base object types with `ontouser_scope_types` and enable the types
   needed with `ontouser_scope_types_set`.
3. Keep all working and archive scopes private (`ontouser_scope_set_visibility`).
4. Assign team permissions with `ontouser_team_set_scope_rights` and the default write scope
   with `ontouser_team_set_write_scope`.

### Step 2 — Configure the data model (types, property sets, properties)

Create custom property sets (`onto_property_set_create`) and property definitions
(`onto_property_def_create`), then verify every type with `onto_type_show`.

| Entity / Object type | Key properties (all records carry `sourceUrl` and `verifiedAt` where a source exists) |
|---|---|
| `site` | `siteName`, `address`, `country`, `operatorName`, `useCategory` (reference to `transition-deadlines-eu-2025-1988.csv`: `general` / `sevesoEstablishment` / `offshoreOilGas` / `militaryVessel` / `civilianShipFoamBefore2025` / `civilianAviation` / `publicFireService` / `trainingAndTesting` / `portableExtinguishers`), `sevesoStatus` (`covered` / `notCovered` / `toBeAssessed`), `foamPlacedOnBoardBefore` (civilian ships: before 23 October 2025), `useEndDate` (derived from the reference table), `managementPlanApplicability` (`applies` / `doesNotApply` / `toBeAssessed`), `applicabilityAssessedBy`, `applicabilityAssessedAt` |
| `foamEquipment` | `equipmentName`, `equipmentKind` (`fixedSystem` / `mobileUnit` / `portableExtinguisher`), `extinguisherStandard` (`EN 3-7` / `EN 1866` / `EN 16856`), `capacityL`, `massKg`, `locationOnSite`, `foamStatus` (`pfasContaining` / `fluorineFree` / `unknown`), `previouslyUsedWithPfasFoam` (bool), `cleanedPerBat` (bool), `cleanedAt`, `limitAppliedMgL` (`1` / `50`), `labelRequired` (bool), `labelCheckedAt`, `labelOk` (bool) |
| `foamBatch` | `productName`, `supplierName`, `batchNumber`, `foamType` (`concentrate` / `solution` / `foam`), `alcoholResistant` (bool), `quantityL`, `stockKind` (`installed` / `notUtilisedStock` / `waste` / `wastewater`), `sumAllPfasMgL`, `pfasStatus` (`below1` / `from1` / `unknown`), `safetyDataSheetAttached` (bool), `placedOnMarketAt`, `labelRequired` (bool), `labelCheckedAt`, `labelOk` (bool) |
| `labTest` | `sampleRef`, `sampledAt`, `sampledFrom` (`equipment` / `batch` / `waste` / `wastewater` / `rinsingWater`), `laboratoryName`, `method`, `sumAllPfasMgL`, `includesParagraph2Substances` (bool, paragraph 3), `reportAttached` (bool), `resultVsLimit` (`below1` / `from1To50` / `above50`) |
| `transitionAction` | `actionKind` (`cleaning` / `refillFluorineFree` / `equipmentReplacement` / `disposal` / `substitutionPlanning`), `plannedAt`, `completedAt`, `performedBy`, `batCleaningDocumented` (bool), `rinsingWaterCollected` (bool), `evidenceAttached` (bool), `status` (`planned` / `inProgress` / `done`) |
| `foamEvent` | `eventKind` (`classBFire` / `otherFire` / `training` / `testing` / `functionalTest` / `accidentalRelease` / `maintenance`), `occurredAt`, `foamUsedL`, `releasesContained` (bool), `separateCollectionDone` (bool), `wasteCollectedL`, `wastewaterCollectedL`, `treatmentMethod`, `treatmentDestroysOrTransformsPfas` (bool), `wasteContractor`, `followUpActions`, `followUpDocumented` (bool), `labelApplied` (bool) |
| `managementPlan` | `planTitle` ("PFAS-containing firefighting foams management plan"), `version`, `planDate`, `contentI_useConditionsAndVolumes` (text + attachment), `contentII_collectionAndTreatment` (text + attachment), `contentIII_cleaningAndMaintenance` (text + attachment), `contentIV_spillPlans` (text + attachment), `contentV_substitutionStrategy` (text + attachment), `completenessStatus` (`incomplete` / `complete`), `releaseStatus` (`draft` / `released`), `releasedBy`, `releasedAt`, `lastReviewedAt`, `nextReviewDueAt` (+1 year), `keepAvailableUntil` (at least 15 years; the entry does not name the start date, so the responsible person sets it) |
| `planReview` | `reviewedAt`, `reviewedBy`, `changesSummary`, `updatedVersion`, `nextReviewDueAt` |
| `serviceOrder` | `orderKind` (`labResultReview` / `annualPlanReview` / `transitionDeadline` / `labellingCheck` / `authorityInspectionExport` / `applicabilityAssessment`), `dueDate`, `orderStatus` (`open` / `closed`), `aiPreCheckReport`, `findings`, `signedOffBy`, `signedOffAt`, `result` (`approved` / `rejected`), `decisionReason` |

### Step 3 — Load the starter reference CSVs

1. Upload `transition-deadlines-eu-2025-1988.csv` and `management-plan-requirements.csv`
   (base64-encoded) via `upload_staging_csv`.
2. Process the staged CSVs with `onto_import_run_source` (check progress with
   `onto_import_run_status`) into reference objects in the working scope.
3. Derive each site's `useEndDate` from the imported deadline rows for its `useCategory`.

### Step 4 — Link the register

Check available link types with `onto_link_index`, then connect objects with
`onto_object_create_link` (use semantic `linkvalue` labels where a generic link type is reused):

- `site` —`hasEquipment`→ `foamEquipment`
- `foamEquipment` —`filledWith`→ `foamBatch`
- `site` —`holdsStock`→ `foamBatch`
- `labTest` —`analyses`→ `foamEquipment` | `foamBatch`
- `transitionAction` —`concerns`→ `foamEquipment` | `site`
- `foamEvent` —`occurredAt`→ `site` | `foamEquipment`
- `foamEvent` —`generated`→ `foamBatch` (waste / wastewater)
- `managementPlan` —`covers`→ `site`
- `managementPlan` —`evidencedBy`→ `labTest` | `transitionAction` | `foamEvent` | `foamBatch`
- `planReview` —`reviews`→ `managementPlan`
- `managementPlan` —`supersedes`→ `managementPlan` (previous version)
- `serviceOrder` —`concerns`→ `site` | `managementPlan` | `foamEquipment` | `foamBatch` | `labTest`

Inspect a site with all its equipment, stock, tests, actions, events, and plan versions at
any time with `onto_object_graph`.

### Step 5 — Set up external intake web forms

Create structured web forms with `onto_formdef_create` followed by `onto_formdef_save`:

1. **Laboratory report form:** `sampleRef`, `sampledAt`, `sampledFrom`, `laboratoryName`,
   `method`, `sumAllPfasMgL`, `includesParagraph2Substances`, and the report PDF.
2. **Cleaning and transition form** (cleaning companies, inspectors): equipment, `cleanedAt`,
   cleaning method, `batCleaningDocumented`, `rinsingWaterCollected`, refill product, and
   evidence files.
3. **Waste and wastewater form** (waste contractors): collection date, quantities, label
   applied, treatment method, and disposal evidence.
4. **Form submissions:** pre-fill or inspect with `prepare_form_answer`, `show_form_answer`,
   `submit_form_answer`, and `resolve_form_answer`. Attach uploaded files with
   `upload_file_to_object` and extract structured fields with `onto_file_structured` /
   `get_document`.

### Step 6 — Configure triggers, functions, and views

Keep automation lean and transparent with `onto_trigger_create`, `onto_function_create`,
`onto_interface_create_def`, and `onto_startcard_save`:

- **Transition deadline watch:** for each site, compare `useEndDate` from the reference
  table with today and flag sites within 365 / 180 / 90 days while `foamStatus = pfasContaining`
  equipment or `notUtilisedStock` remains. Key dates: **23 April 2027** (training and
  testing; public fire services), **23 October 2030** (general ban), **31 December 2030**
  (use in portable extinguishers), **23 October 2035** (paragraph 6(c) cases). Open a
  `transitionDeadline` order.
- **Annual management plan review (paragraph 7):** if `nextReviewDueAt` is within 60 / 30
  days or overdue, open an `annualPlanReview` order and notify the responsible team via
  `ontouser_notification_send`.
- **15-year availability (paragraph 7):** released plan versions and their reviews are moved
  to the read-only archive scope and never deleted before `keepAvailableUntil`.
- **Management plan completeness (paragraph 7(d)):** set `completenessStatus = complete`
  only when all five contents (i) to (v) are filled; otherwise list the missing contents.
- **Limit check:** for a `labTest`, set `resultVsLimit`. Apply `limitAppliedMgL = 50` only
  to fluorine-free foam originating from equipment (excluding portable fire extinguishers)
  cleaned in accordance with best available techniques and with `batCleaningDocumented = true`;
  otherwise apply 1 mg/L. Flag results for human review.
- **Labelling check (paragraphs 8 to 10):** flag foam batches and equipment with
  `pfasStatus = from1` (stock, waste, wastewater) or foams placed on the market (excluding
  portable extinguishers) where `labelOk` is not true; open a `labellingCheck` order.
- **Event follow-up (paragraph 7(c), 7(d)(iv)):** when a `foamEvent` is recorded without
  `separateCollectionDone` or, for accidental releases, without `followUpDocumented`, open
  an order for the responsible person.
- **Start cards & views (`onto_interface_create_def`, `onto_startcard_save`):**
  1. Sites by next transition deadline
  2. Management plans with annual review due or overdue
  3. Management plans with missing contents (i) to (v)
  4. Lab results at or above 1 mg/L and results under the 50 mg/L derogation
  5. Stock, waste, and wastewater with missing labelling
  6. Open authority inspection exports

## Operating workflows (end to end via MCP)

1. **Site inventory and applicability:**
   - Create each `site`, its `foamEquipment`, and `foamBatch` stock; attach safety data
     sheets and lab reports with `upload_file_to_object`.
   - Your AI agent proposes `useCategory`, `useEndDate`, and missing data. The responsible
     person records `managementPlanApplicability` with name, date, and `sourceUrl`.
2. **Build and release the management plan:**
   - Your AI agent drafts the five contents from the linked register data: use conditions
     and volumes (i), collection and treatment (ii), cleaning and maintenance (iii), spill
     plans and follow-up (iv), substitution strategy (v).
   - The responsible person reviews, sets `releaseStatus = released`, `releasedBy`,
     `releasedAt`, adds a signed comment (`onto_object_addcomment`), and sets
     `nextReviewDueAt`. **The agent never releases the plan.**
3. **Annual review:**
   - Open `annualPlanReview`; the agent compares the released plan with new lab tests,
     events, cleaning actions, and transition progress, and lists proposed updates.
   - The responsible person records a `planReview`, releases the updated version, links it
     with `supersedes`, and closes the order.
4. **Events, releases, and waste:**
   - Record every use, training, test, functional test, and accidental release as a
     `foamEvent`, with quantities, containment, separate collection, treatment, labelling,
     and follow-up actions.
5. **Transition to fluorine-free foam:**
   - Plan and document cleaning and refill as `transitionAction`. Keep cleaning evidence,
     because paragraph 4 ties the 50 mg/L derogation to cleaning in accordance with best
     available techniques.
6. **Authority inspection export (paragraph 7):**
   - Open `serviceOrder` (`orderKind = authorityInspectionExport`).
   - Traverse the site with `onto_object_graph` and export tables with `onto_report_json` /
     `onto_report_csv`: site and category, equipment, stock, lab tests, events and waste,
     cleaning and transition actions, all released plan versions and annual reviews.
   - Collect linked documents with `get_document`. The responsible person signs off the
     bundle before it is handed over.

## Boundary

| In Telesherpa | Outside Telesherpa |
|---|---|
| Structured register of sites, equipment, foam stock, lab results, cleaning and transition, events and waste; management plan versions with the five mandatory contents; annual review and deadline monitoring; labelling checks; external intake forms; AI pre-check logs; human sign-off audit trail; inspection export; long-term archive | Laboratory analysis of the sum of all PFAS, cleaning and decontamination work, fire-protection engineering and foam performance testing, waste disposal and treatment, legally binding assessment of applicability, binding legal advice |

## Before you claim anything — the checks

| # | Check | MCP query |
|---|---|---|
| 1 | Working (and optional intake/archive) scopes exist with private visibility | `ontouser_scope_index` |
| 2 | All 9 object types carry the configured property definitions | `onto_type_show` |
| 3 | Starter CSVs are staged and imported | `onto_import_run_status` |
| 4 | Required link types are confirmed | `onto_link_index` |
| 5 | External intake web forms exist and are saved | `list_formdefs`, `show_formdef` |
| 6 | Triggers, functions, interfaces and start cards are active | `onto_trigger_index`, `onto_function_index`, `onto_interface_index`, `onto_startcard_index` |
| 7 | One test site shows equipment, stock, a lab test, and a management plan with all five contents | `onto_object_graph` |
| 8 | One released management plan carries named human release and a signed comment | `onto_object_show` |

A status message quotes the read-back values; "everything is set up" is not a status.
