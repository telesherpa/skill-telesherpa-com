# PFAS Firefighting Foam Register and Management Plan (Regulation (EU) 2025/1988, REACH Annex XVII entry 82)

Standalone Telesherpa industry skill for configuring and operating a **PFAS firefighting
foam register** and a site-specific **"PFAS-containing firefighting foams management plan"**
under **Commission Regulation (EU) 2025/1988** of 2 October 2025, which added **entry 82**
to Annex XVII to the REACH Regulation (EC) No 1907/2006.

German search terms: PFAS Feuerlöschschaum Managementplan, Schaummanagementplan,
Managementplan für PFAS enthaltende Feuerlöschschäume, Verordnung (EU) 2025/1988,
REACH Anhang XVII Eintrag 82, PFAS Löschschaum Verbot Fristen, PFAS Löschschaum Register,
Feuerlöschschaum Umstellung fluorfrei, Reinigung Nachweis, Managementplan PFAS Vorlage.

## Why this exists

Regulation (EU) 2025/1988 restricts PFAS in firefighting foams at a concentration equal to
or greater than **1 mg/L for the sum of all PFAS** and ties continued use during the
transition periods to documented conditions:

- **General ban** on placing on the market and use as of **23 October 2030** (paragraph 1).
- **Sector deadlines:** training and testing, and public fire services, until
  **23 April 2027** (paragraph 6(a)); portable fire extinguishers until
  **31 December 2030** (paragraph 6(b)); Seveso establishments (not civilian aviation),
  offshore oil and gas installations, military vessels, and civilian ships with foams placed
  on board before 23 October 2025, until **23 October 2035** (paragraphs 5(c), 6(c)).
- **Conditions since 23 October 2026** (paragraph 7): class B fires only, emission and
  exposure minimisation, separate collection and adequate treatment of unused foam and
  PFAS-containing waste including wastewater, and a **site-specific management plan** with
  five mandatory contents, reviewed **annually** and kept available for **at least 15 years**.
- **Labelling since 23 October 2026** (paragraphs 8 to 10) of foams placed on the market
  (excluding portable fire extinguishers) and, by users, of unused foam stock and
  PFAS-containing waste including wastewater.
- **50 mg/L derogation** for fluorine-free foams originating from equipment cleaned in
  accordance with best available techniques, excluding portable fire extinguishers
  (paragraph 4), reviewed by the Commission no later than 23 October 2030.

## Who it is for

- **Self-service operators:** Seveso III establishments, offshore oil and gas installations,
  shipping companies, civilian airports, industrial sites, foam stock holders, and works
  fire brigades in the EU and EEA.
- **Optional multi-client use:** fire-protection consultants, cleaning and decontamination
  companies, and laboratories operating one isolated scope per client.

## Included files

- `SKILL.md` — complete step-by-step configuration and operating instructions via `mcp.telesherpa.com`.
- `transition-deadlines-eu-2025-1988.csv` — starter CSV with every placing-on-the-market and use rule of entry 82, its concentration limit, date, and paragraph, ready for `upload_staging_csv`.
- `management-plan-requirements.csv` — starter CSV with the conditions of use (paragraph 7(a) to (c)), the five mandatory management plan contents (paragraph 7(d)(i) to (v)), annual review, 15-year availability, and labelling rules (paragraphs 8 to 10), ready for `upload_staging_csv`.

## How it works with Telesherpa

You bring your own AI agent connected to `mcp.telesherpa.com`. Telesherpa provides:

1. **Isolated scopes** for working data, external intake from laboratories, cleaning
   companies, inspectors, and waste contractors, and long-term read-only archiving.
2. **Nine typed entities** (`site`, `foamEquipment`, `foamBatch`, `labTest`,
   `transitionAction`, `foamEvent`, `managementPlan`, `planReview`, `serviceOrder`)
   linked into one register per site (`onto_object_graph`).
3. **Deadline monitoring** for the transition dates per use category, the annual management
   plan review, labelling checks, and the 15-year availability.
4. **Management plan drafting support:** your agent drafts the five mandatory contents from
   the register; the responsible person reviews and releases each version by name.
5. **Authority inspection export** (JSON/CSV tables plus linked documents) with named human
   sign-off.

## Quick start

1. Connect your AI agent to `mcp.telesherpa.com` and load `telesherpa-ontology-platform`.
2. Load `SKILL.md` from `industry-solutions/pfas-firefighting-foam-management-plan/`.
3. Let your agent create the scopes, object properties, links, intake web forms, triggers,
   and start cards, import the two starter CSVs via `upload_staging_csv`, and run the
   8-point verification checklist.
4. Enter your sites, equipment, and foam stock, record your applicability assessment, and
   release your first management plan version.

## Deadline overview (entry 82)

| Date | Rule | Paragraph |
|---|---|---|
| 23 October 2026 | Conditions of use and management plan; labelling | 7, 8, 9 |
| 23 October 2026 | Placing on the market of foams in portable fire extinguishers allowed until this date | 5(a) |
| 23 April 2027 | Alcohol-resistant foams in portable fire extinguishers: placing on the market allowed until this date | 5(b) |
| 23 April 2027 | Use for training and testing, and by public fire services, allowed until this date | 6(a) |
| 23 October 2030 | General ban on placing on the market and use; review of the 50 mg/L derogation no later than this date | 1, 4 |
| 31 December 2030 | Use in portable fire extinguishers allowed until this date | 6(b) |
| 23 October 2035 | Paragraph 5(c) / 6(c) cases allowed until this date | 5(c), 6(c) |

Source: [EUR-Lex, Regulation (EU) 2025/1988](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32025R1988).

## Boundary

Telesherpa manages the register, the management plan versions, checks, and the audit trail.
Laboratory analysis, cleaning and decontamination, fire-protection engineering, waste
treatment, and legally binding assessments remain with your team and responsible experts.
