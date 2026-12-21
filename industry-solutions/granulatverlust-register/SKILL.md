---
name: granulatverlust-register
description: Use when an agent must set up a plastic granulate loss register (Granulatverlust-Register) for a customer on Telesherpa under Regulation (EU) 2025/2365 — scopes for work and archive (archive read-only, optionally also locked for customer admins), the data model site → loss points → incidents → measures → training, capture forms with photos and weight differences (target/actual, weighings at delivery, transfer, filling), risk management plan and declaration of conformity as PDF, deadlines, reminders and export. Also use when auditing or extending such a register. Keywords — Telesherpa ontology platform, MCP, AI agent, plastic pellets, granulate loss, EU 2025/2365, compliance, environment, register.
version: "1.1"
author: Telesherpa
license: MIT
---

# Plastic granulate loss register under Regulation (EU) 2025/2365 (Telesherpa)

**Location in the repo:** `industry-solutions/granulatverlust-register/`, next to `telesherpa-ontology-platform/` and `industry-solutions/warehouse-logistics/`. Load the platform skill first (`telesherpa-ontology-platform/SKILL.md`); this skill assumes you can register, authenticate and call MCP tools.

**Language:** this file is English because agents read it. Answer the customer in their language. Keep tool names and JSON keys verbatim.

**Who this is for:** the customer's AI agent, who sets up the register in self-service via MCP (`mcp.telesherpa.com`). Prerequisite is the platform skill `telesherpa-ontology-platform/SKILL.md` (registration, login, basic concepts).

**Markers in the text**
- **Verified:** stated in an MCP tool description or in the platform documentation and read there.
- **Unverified:** could only be proven by a write test. Do not treat it as a promised function; check it in a test run with test data and record the result.
- **Legally open:** not a technical question. Do not present it as settled; point the customer to their own legal review.

**Basic rules**
- Send nothing outward (mail, message, notification to an authority) without the customer's explicit approval. Form buttons of type `send` send mails with PDFs: do not set them up if the customer does not want that.
- Do not record private contact data. Name responsible roles rather than persons wherever possible (Annex I, paragraph 1(h) requires an employee role).
- Take tool names and JSON keys verbatim. UDIDs always lower case.

---

## 1. Objective and legal framework (short)

Regulation (EU) 2025/2365 of 12 November 2025 (OJ L of 26 November 2025) on the prevention of the release of plastic granulate.

| Topic | Content | Legal basis |
|---|---|---|
| Addressees | economic operators handling ≥ 5 t of granulate in the previous year; operators of cleaning facilities for granulate containers and tanks; EU and non-EU carriers | Art. 1(2) |
| General application | from 17.12.2027 | Art. 26 |
| Risikomanagementplan (risk management plan) per site | Elements (a)–(j): site plan, annual tonnes, exit points (high/low), release points and adjacent areas (high/low), handling operations (high/low), annual estimate, activities of suppliers, (sub)contractors, external storage, responsible employee role, packaging and equipment, procedures | Art. 5(1)(a); Annex I, paragraph 1 |
| Minimum equipment and procedures; additional equipment/procedures to "consider" | | Annex I, paragraphs 2-5 |
| Additional requirement for medium/large companies with sites ≥ 1,500 t | annual management review, training programme, instruction of drivers, suppliers, subcontractors | Annex I, paragraph 6 |
| Eigenerklärung (declaration of conformity) | template in Annex II, submitted to the authority together with the plan | Art. 5(1)(c); Annex II |
| Update every 5 years | small/medium/large companies with sites < 1,500 t and micro-enterprises | Art. 5(2) |
| Carriers | measures and on-board equipment | Art. 5(4); Annex III |
| Training; annual documentation | train staff according to their tasks; document annually the estimated release quantities and the total quantities of granulate handled | Art. 5(6)(a) and (b) |
| **Retention 5 years** | keep records under Art. 5(6)(b) for five years, present them to authorities and certifiers on request; likewise the records of the annual internal assessment | Art. 5(6), third subparagraph; Art. 5(8) |
| Internal assessment annually | medium/large companies with sites ≥ 1,500 t | Art. 5(8) |
| Certificate | sites ≥ 1,500 t: large by 17.12.2027 (every 3 years), medium by 17.12.2028 (every 4 years), small by 17.12.2030 (5 years) | Art. 6(1)-(3) |
| Incident/accident with release | inform the emergency services; minimise the consequences; inform the authority no later than 30 days after the incident (estimated quantity, causes, measures) | Art. 14(1) |
| Notification of sites or of transport | economic operators notify every site and state whether the quantity is below, equal to or above 1,500 t/year; carriers inform about their involvement and the means of transport before the first transport | Art. 3(2) |
| Substantial changes | inform the competent authorities about substantial changes to the information under Art. 3(2), including closure of sites and cessation of transport | Art. 3(3) |
| Sanctions (note only) | For the most serious infringements by companies, the Member States must be able to provide for fines of at least 3 % of the annual turnover in the Union | Art. 20 |

**Legally open – start of application of Art. 5(6):** German: "Artikel 3 Absatz 1, Artikel 5 Absatz 6, Artikel 16 … gilt jedoch ab dem 16. Dezember 2025." English: "Article 3(1), Article 5(6), second subparagraph, Article 16 … shall apply from 16 December 2025." Under the English version, training and annual documentation might only apply from 17.12.2027. The register can map both; the customer makes the assessment.

---

## 2. Sequence of steps at a glance

| Step | What | Tools (read → write) |
|---|---|---|
| 0 | Read the current state | `auth_status`, `ontouser_scope_index`, `onto_catalog_presets`, `onto_catalog_index`, `onto_link_index`, `list_formdefs`, `onto_formdef_list_templates`, `onto_actiondef_list`, `onto_trigger_index`, `onto_function_index` |
| 1 | Create scopes: `<firma>_stammdaten`, `<firma>_arbeit`, `<firma>_archiv` | `ontouser_scope_create` |
| 2 | Set rights (archive read-only) | `create_invite_code`, `list_members`, `toggle_member_flag`, `ontouser_team_index`, `ontouser_team_show`, `ontouser_team_set_scope_rights` |
| 3 | Object types and fields | `onto_catalog_apply`, `ontouser_scope_types`, `ontouser_scope_types_set`, `onto_type_show`, `onto_property_def_create`, `onto_property_set_create` |
| 4 | Forms with photos and weighings | `onto_formdef_create`, `onto_formdef_save`, `show_formdef` |
| 5 | Buttons (actions) for filling in and archiving | `onto_actiondef_save`, `onto_actiondef_list` |
| 6 | Calculate the weight difference, check the threshold | `onto_function_create`, `onto_trigger_create` |
| 7 | PDF templates for the plan and the declaration of conformity | `upload_file_to_object`, `onto_formdef_save` (fields `template_file`, `template_filename`) |
| 8 | Deadline lists and reminders | `onto_interface_create_def`, `onto_startcard_save`, `onto_trigger_create` |
| 9 | Image motifs for photos | `onto_scope_structuredimage_categories`, `onto_scope_save_structuredimage_categories` |
| 10 | Export/evidence | `onto_object_search`, `onto_object_show`, `onto_object_graph`, `get_document`, `get_image`, `onto_report_index`, `onto_report_csv`, `onto_report_json` |
| 11 | Checklist (section 11) | read-only |

Read prices and the scope quota before creating anything, using `onto_credit_pricing` or `ontouser_scope_index`; never quote prices from memory.

---

## 3. Scope architecture: work and archive

Rights in Telesherpa run through scopes, not through freely definable roles. Each assignment has three flags: `can_read` (read), `can_write` (write), `can_manage_scope` (manage: members, rights, visibility). An object lies in exactly one scope. Write permission on a scope applies to all objects in it; there is no per-object right (Verified: platform documentation "Scope organisation for companies").

| Scope | Content | User (capture) | Case handling / management | Customer admin |
|---|---|---|---|---|
| `<firma>_stammdaten` | sites, loss points, equipment, procedures, responsible roles, site plans | read | write | manage |
| `<firma>_arbeit` | running cases: drafts, open incidents, open measures, weighings in progress | read + write | write | manage |
| `<firma>_archiv` | completed and documented cases: annual records, internal assessments, closed incidents, released plan versions, declarations of conformity | **read only** | read only (write only if the customer explicitly wants it) | read; **optionally locked** (see 3.3) |

Scope naming rule: `[a-z0-9_]`, at most 30 characters (Verified: `ontouser_scope_create`).

### 3.1 Create scopes

```
ontouser_scope_create  name="<firma>_stammdaten"
ontouser_scope_create  name="<firma>_arbeit"
ontouser_scope_create  name="<firma>_archiv"
```

The account that creates them becomes owner of the scope. You cannot delete your own scope yourself; that is an administrative matter (Verified: `ontouser_scope_create`).

### 3.2 Set rights: archive read-only for users

Two ways, both with existing tools:

**(a) Invite codes** – one code applies to exactly one scope:
```
create_invite_code  scope_id=<stammdaten>  can_read=1  can_write=0
create_invite_code  scope_id=<arbeit>      can_read=1  can_write=1
create_invite_code  scope_id=<archiv>      can_read=1  can_write=0
```
Note: rights from codes act additively (`max(code, existing)`); a code can never take rights away (Verified: platform documentation).

**(b) Set or revoke the rights of managed accounts directly:**
```
ontouser_team_set_scope_rights  profile_id=<from ontouser_team_index>  scope_id=<archiv>  can_read=1  can_write=0  can_manage_scope=0
```
Alternatively per member: `toggle_member_flag  sp_id=<from list_members>  field="can_write"  val=0`. Do not use `remove_member`; that removes the whole assignment including read permission.

If `can_write` is revoked, the account's default write target also disappears if it pointed at this scope (Verified: `ontouser_team_set_scope_rights`).

**Check:** `list_members  scope_id=<archiv>` and `ontouser_team_show  profile_id=…` read the three flags back. Then check with a real user account that reading works and writing is refused. That is a writing negative test; only with test data and with the customer's approval.

### 3.3 Optional: lock also for customer admins

- The three flags are independent: managing does not include writing (Verified: platform documentation "Scopes: how access is organised"). That allows an account in the archive to be set to **read + manage without write**.
- `ontouser_team_set_scope_rights` sets the rights of **managed** accounts (accounts with `managed_by_scope_id`).
- **Unverified:** whether a customer admin can revoke write permission in the archive from themselves or from another manager, and whether a manager who keeps `can_manage_scope` can give themselves write permission again afterwards. That could only be tested by writing.
- **Limit, state it clearly:** even the lock for customer admins is a rights setting, not technical immutability. Telesherpa administrators can delete scopes on instruction. Under AVV (data processing agreement) v1.0, data marked as deleted is permanently removed after 30 days at the latest; logs are retained for 12 months. A deletion lock or audit-proof storage is not documented. The archive scope protects against changes by users (and optionally admins), but it does not replace proof of immutability.

### 3.4 Archiving flow

Principle: users work in the work scope. When a case is documented irrevocably (e.g. annual record completed, incident closed, plan version released), it moves to the archive scope, which users may only read.

**Path A – form answer on submit (Verified in documentation and tool description):**
- The draft (`status=draft`) lies in the write scope of the person filling it in.
- Submit (`status=sent`) commits into the target scope of the action (Verified: `submit_form_answer`: "submit; commits into the target_scope of the action"). According to the platform documentation, the object, properties, links, files and subform rows move in one transaction.
- An answer submitted with `sent` is locked; submitting again creates a new answer (Verified: `submit_form_answer`).
- In the action, `action.result_scope_id` does this: "for 'create'/'form_answer' it determines WHERE the new object is created" (Verified: `onto_actiondef_save`). **Unverified:** whether `target_scope` and `result_scope_id` act the same in all cases. After saving, read the action back with `onto_actiondef_list` and check with a test answer which scope it lands in (`onto_object_show` shows the scope).
- For `form_answer` with `result_scope_id`, `assignedTo={current_user_email}` is required, otherwise HTTP 400 (Verified: industry skill conservation-surveyor-casefile).

Example action "Complete annual record" (button on the site):
```json
{
  "object_types": ["site"],
  "scopes": [<stammdaten>],
  "roles": ["member"],
  "action": {
    "type": "form_answer",
    "name": "Annual record {now}",
    "form": "<formdef-udid annual-record>",
    "result_scope_id": <archiv>,
    "assignedTo": "{current_user_email}"
  }
}
```
When creating an action, exactly **one** scope is allowed in `body.scopes`; add further scopes in a second save (Verified: industry skill maintenance-inspections).

**Path B – move an existing case (partly unverified):**
- `onto_object_update` has the parameter `scope_id` ("target scope").
- `onto_object_bulk_action` with `action=update` also has `scope_id` ("target scope"), for several objects.
- **Unverified:** whether the object moves together with properties, links, files and subform rows, whether write permission is needed in the source **and** target scope, and whether a user without write permission in the archive can move it (for example via an action). Check with a test object before use.
- Treat archiving as final: there is no history of earlier values for property changes (Verified: `onto_object_set_property`, `onto_object_update`). Therefore record corrections after archiving as a new, linked case (link `derivedFrom` or `concerns`), not by overwriting.

**What belongs in the archive**
- Annual records (quantity of granulate handled, estimated release) per site and year
- Annual internal assessments
- Closed incidents with measures
- Released versions of the risk management plan (as PDF) and submitted declarations of conformity
- Training records
- Certificates (as document)

Master data (sites, loss points) stays in the master data scope and is not archived; archived cases point to it by link. Links across scope boundaries are possible (Verified: marketing use cases, read).

---

## 4. Data model

Do not invent new object types. Types come from presets (`onto_catalog_presets`, `onto_catalog_index`). Among the visible MCP tools there is none for creating your own object types. Distinguish existing types with a classification field (e.g. `gvArt`).

| Business object | Object type (existing) | Classification | Important fields (own property definitions with `scope_id`) |
|---|---|---|---|
| Company | `organisation` | – | name, address, registration number (if available), company size (micro/small/medium/large), role (economic operator / carrier) |
| Site | `site` (or `building`) | – | address, quantity category (< 1,500 t / ≥ 1,500 t), annual tonnes, registration number, site plan (file/image), operating mode, existing handling steps; optionally OCS status (obligation / certificate / none) |
| Loss point | `zone` (or `outdoorArea`, `space`) | `gvArt` = austritt / freisetzung / angrenzend / handhabungsvorgang | risk level (hoch/niedrig), description, area, path to the outside (`pfadNachAussen`), adjacent area (`benachbartesGebiet`), position on the plan (`lageAufPlan`) |
| Equipment / packaging | `device` (or `tool`) | `gvArt` = vermeiden / eindaemmen / beseitigen | designation, location, inspection interval |
| Procedure (written, e.g. on escape) | `file` (document) on the site | `gvArt` = verfahren | title, order of priority (vermeiden/eindämmen/beseitigen), version, date |
| Suppliers, (sub)contractors, external storage | `organisation` | `rolleDritter` = zulieferer / unterauftragnehmer / externes_lager | name, activity, place; link `concerns` to the site |
| Responsible employee role | `person` | `rolleGv` = aufzeichnen / untersuchen / melden | designation of the role (no private contact needed, Annex I, paragraph 1(h)) |
| Notification data to the authority (record) | `inspection` | `gvArt` = behordenmeldung | type (site / carrier / substantial change / closure), quantity category, means of transport, description of the change, date of transmission (transmission by the customer agent after approval, section 12.1) |
| Commission guidance / harmonised standard | `file` | `gvArt` = leitfaden | title, date, source, next review — stored in Telesherpa; monitoring public sources is done by the customer agent (section 12.3) |
| Incident / escape | `damageReport` | `gvArt` = austritt / freisetzung / vorfall | date and time, estimated quantity kg, cause, emergency services informed (yes/no/not applicable), deadline for authority information (= incident date + 30 days) |
| Measure | `serviceOrder` | `orderKind` = gv_massnahme | order of priority (vermeiden/eindämmen/beseitigen), status, due date, responsible |
| Weighing / quantity difference | `inspection` | `gvArt` = wiegung | type of operation, target kg, actual kg, difference kg, threshold kg, threshold exceeded |
| Cleaning / inspection of loss point | `inspection` | `gvArt` = reinigung | result, photos before/after |
| Training | `inspection` | `gvArt` = schulung | date, content, participants (number or role), evidence (document) |
| Annual record | `inspection` | `gvArt` = jahresaufzeichnung | year, quantity handled t, estimated release kg, estimation method, archive date, retain until |
| Internal assessment | `inspection` | `gvArt` = interne_bewertung | year, result, deviations |
| Risk management plan (version) | `file` on the site | – | version, date, status (draft/released) |
| Declaration of conformity | `file` (PDF) or form answer | – | date, place, site, plan date |
| Certificate | `file` on the site | – | issued on, valid until, certification body |

**Links (existing link types only, read `onto_link_index` first):**

| Link | From → To | Purpose |
|---|---|---|
| `bestehtAus` | company → site | sites of a company |
| `concerns` | loss point → site; incident → site / loss point; weighing → site / loss point; measure → incident; activity of third parties → site | assignment |
| `zustaendigFuer` | responsible role/person ↔ site, measure | responsibility (Annex I, paragraph 1(h)) |
| `derivedFrom` | new plan version → previous version; correction → archived case | versions and corrections without overwriting |
| `hasfile` | object → file | documents, PDFs |

Create fields: `onto_property_def_create` with `scope_id=<own scope>` (requires `can_manage_scope`), `value_type` from `string|int|float|datetime|date|geo|bool|options`. Selection values as `options` JSON.

**Site plan with loss points (Annex I, paragraph 1):** store the site plan as an image or PDF on the site (`hasfile` or structured image, e.g. `00_Lageplan.jpg`). Each loss point is its own object, linked to the site, with photo and the text field `lageAufPlan` (where the point can be found on the plan). Optional: convert the address into coordinates with `onto_object_geocode` and show the loss points in a map view (`onto_interface_map_markers`). That is a geographic map, not a drawn operating plan. Telesherpa has no tool for marking points on the site plan image; the customer agent draws them in with its own means and uploads the new version (section 12.2). Whether the annotated plan suffices for Annex I is assessed by the customer.

---

## 5. Designing forms

Tools: `onto_formdef_create` (new, or a copy of a template with `from`), `onto_formdef_save` (only write path for the definition), `show_formdef` (read back). Rights: `form_writer`/admin plus write access to the scope (Verified).

Available widgets: `text, textarea, int, float, select, picker, switch, slider, datepicker, file, label, subform, images, documents, signature` (Verified: `onto_formdef_save`). Photos and signature belong in the form definition, not in action prompts; prompts know no image widgets (Verified: industry skill maintenance-inspections).

**Principles for all forms**
1. One form per type of case; the answer is its own object (`answer_type`), linked to the site/loss point via the action on the object.
2. Capture photos in the form **before** submitting. Later uploads to an object in a read-only scope can land in your own write scope (Verified: `upload_file_to_object`: "SSR: lands in write_scope if read-only").
3. Mandatory fields only where the regulation requires a statement (for incidents: estimated quantity, causes and measures taken, Art. 14(1)(c)).
4. Empty form fields are not stored; placeholders in triggers then remain as text (Verified: industry skill).
5. Avoid personal references: role instead of name, unless the customer needs the name.

### 5.1 Form "Capture loss point / walk-around"

Purpose: record places with a risk of escape or release and document them with photos (Annex I, paragraph 1(c), (d), (e)).

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `anlage` | picker | Site | yes | source: sites in the master data scope |
| `verlustpunktBez` | text | Name of the place | yes | e.g. "Loading area Hall 2" |
| `gvArt` | select | Type | yes | austritt / freisetzung / angrenzend / handhabungsvorgang |
| `risikostufe` | select | Risk level | yes | hoch / niedrig |
| `handhabungsvorgang` | select | Handling operation | no | Anlieferung / Entladung / Umfüllung / Abfüllung / Lagerung / Verladung / Reinigung / sonstiges |
| `beschreibung` | textarea | Description | no | |
| `fotoVerlustpunkt` | images | Photo of the loss point | yes (`min_count:1`) | `max`: e.g. 5 |
| `fotoAuffang` | images | Photo of containment device / drain cover | no | |
| `ausruestungVorhanden` | switch | Containment device/drain cover present | no | Annex I, paragraph 2(b) |
| `massnahmeVorschlag` | textarea | Proposed measure | no | |
| `rundgangDatum` | datepicker (mode date) | Date of walk-around | yes | |
| `pfadNachAussen` | select | Path on which granulate can leave the site | no | e.g. gate / drain / rainwater / boundary / other; Annex I: where losses can leave the site |
| `benachbartesGebiet` | text | Adjacent area that can be reached | no | Annex I: which areas they can reach |
| `lageAufPlan` | text | Position on the site plan | no | e.g. "Hall 2, east ramp"; no graphic marking (see section 4) |

### 5.2 Form "Incident / escape / release"

Purpose: document incidents, record the deadline for informing the authority (Art. 14(1)).

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `vorfallZeitpunkt` | datepicker | Date and time | yes | |
| `gvArt` | select | Type | yes | austritt (inside the site/vehicle) / freisetzung (into the environment) |
| `verlustpunkt` | picker | Loss point | no | |
| `geschaetzteMengeKg` | float | Estimated released quantity (kg) | yes | Art. 14(1)(c)(i) |
| `ursache` | textarea | Cause | yes | Art. 14(1)(c)(ii) |
| `fotoVorfall` | images | Photos of the incident | yes (`min_count:1`) | |
| `fotoNachher` | images | Photos after clean-up | no | |
| `notdiensteInformiert` | select | Emergency services informed | no | ja / nein / nicht zutreffend |
| `massnahmenSofort` | textarea | Immediate measures | yes | Art. 14(1)(b) |
| `massnahmenWiederholung` | textarea | Measures against recurrence | no | Art. 14(1)(d) |
| `fristBehoerdeninfo` | datepicker (mode date) | Deadline for authority information (incident + 30 days) | no | keep as a deadline object (section 7); transmission by the customer agent after approval (section 12.1) |
| `behoerdeninfoAm` | datepicker (mode date) | Authority informed on | no | record the date only |
| `signature` | signature | Signature of the person recording | no | signature image |

### 5.3 Form "Cleaning / inspection of loss point"

Purpose: regular inspection, cleaning and maintenance of containment devices, storage facilities, packaging (Annex I, paragraph 3(b), paragraph 5(b)).

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `verlustpunkt` | picker | Loss point | yes | |
| `reinigungDatum` | datepicker (mode date) | Date | yes | |
| `fotoVorher` | images | Photo before | yes (`min_count:1`) | |
| `fotoNachher` | images | Photo after | yes (`min_count:1`) | |
| `granulatGefunden` | switch | Granulate found | yes | |
| `gesammelteMengeKg` | float | Collected quantity (kg) | no | flows into the annual estimate |
| `verbleib` | select | Where the collected granulate went | no | wiederverwendet / als Abfall entsorgt (Annex I, paragraph 5(c)) |
| `auffangOk` | switch | Containment device/drain in order | no | |
| `bemerkung` | textarea | Note | no | |

### 5.4 Form "Weighing / quantity difference" (target/actual)

Purpose: record weight differences at delivery, transfer and filling. A difference can indicate a release and support the annual estimate (Annex I, paragraph 1(f); Art. 5(6)(b)). The standardised estimation method under Art. 18 does not exist yet; the field "Estimation method" records how the estimate was made.

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `wiegungZeitpunkt` | datepicker | Date and time | yes | |
| `vorgangsart` | select | Type of operation | yes | anlieferung / umfuellung / abfuellung / verladekontrolle / sonstiges |
| `anlage` | picker | Site | yes | |
| `verlustpunkt` | picker | Place / loss point | no | e.g. scale, transfer station, filling plant |
| `charge` | text | Batch or delivery note number | no | no personal data |
| `gebindeAnzahl` | int | Number of containers (sacks, octabins, big bags) | no | |
| `sollMengeKg` | float | Target quantity (kg) | yes | delivery note, order or recipe quantity |
| `istMengeKg` | float | Actual quantity weighed (kg) | yes | |
| `taraKg` | float | Tare (kg) | no | if weighed gross |
| `differenzKg` | float | Difference (kg) = target − actual | – | calculated, see 5.6 |
| `differenzProzent` | float | Difference (%) | – | calculated, see 5.6 |
| `schwellwertKg` | float | Threshold (kg) | no | the customer's setting per site/type of operation |
| `schwellwertUeberschritten` | select | Threshold exceeded | – | ja / nein, calculated see 5.6 |
| `fotoWaage` | images | Photo of the scale display / weighing ticket | no | |
| `fotoGebinde` | images | Photo of containers / packaging | no | |
| `bemerkung` | textarea | Note | no | |

Optionally several individual weighings in one answer as a row block (`subform`):

```json
{
  "key": "einzelwiegungen",
  "widget": "subform",
  "label": "Individual weighings",
  "subform": {
    "object_type": "orderItem",
    "fields": [
      {"key": "gebinde", "widget": "text",  "label": "Container"},
      {"key": "sollKg",  "widget": "float", "label": "Target (kg)"},
      {"key": "istKg",   "widget": "float", "label": "Actual (kg)"},
      {"key": "foto",    "widget": "images","label": "Photo"}
    ]
  }
}
```
The row block is verified with these widgets in an existing form (form with `subform`, `orderItem` rows with number and selection fields). **Unverified:** whether `images` works inside a subform.

### 5.5 Further forms

| Form | `answer_type` | Fields (key · widget) |
|---|---|---|
| Training record (Art. 5(6)(a)) | `inspection` | `schulungDatum` · datepicker; `inhalt` · textarea; `zielgruppeRolle` · text; `teilnehmendeAnzahl` · int; `nachweis` · documents; `signature` · signature |
| Annual record (Art. 5(6)(b)) | `inspection` | `jahr` · int; `anlage` · picker; `gehandhabteMengeT` · float; `geschaetzteFreisetzungKg` · float; `schaetzmethode` · text; `wiegungenSummeDifferenzKg` · float (sum of the differences, calculated); `vorfaelleAnzahl` · int; `bemerkung` · textarea; `aufbewahrenBis` · datepicker |
| Internal assessment (Art. 5(8)) | `inspection` | `jahr` · int; `anlage` · picker; `ergebnis` · select (erfüllt / teilweise / nicht erfüllt); `abweichungen` · textarea; `massnahmen` · textarea; `protokoll` · documents |
| Carrier checklist (Annex III) | `inspection` | `fahrzeug` · text; `aussenSauber` · switch; `rampenGeschlossen` · switch; `verpackungIntakt` · switch; `bordausruestung` · switch; `foto` · images; `bemerkung` · textarea |
| Declaration of conformity (Annex II) | `inspection` | see section 6 |
| Capture equipment / packaging (Annex I, paragraph 1, packaging and equipment) | `device` or answer on the site | `bezeichnung` · text; `gvArt` · select (vermeiden / eindämmen / beseitigen); `verlustpunkt` · picker; `pruefintervall` · text; `foto` · images; `bemerkung` · textarea |
| Written procedure (Annex I, paragraph 1, procedures, in writing for escape/release) | `inspection` or `file` | `titel` · text; `rangfolge` · select (vermeiden / eindämmen / beseitigen); `dokument` · documents; `giltAb` · datepicker; `version` · text |
| Activity of third parties (Annex I, paragraph 1: suppliers, (sub)contractors, external storage) | answer type `organisation` or `inspection` with a link to the organisation | `rolleDritter` · select (zulieferer / unterauftragnehmer / externes_lager); `name` · text; `taetigkeit` · textarea; `anlage` · picker; `ort` · text; `bemerkung` · textarea |
| Define the responsible role (Annex I, paragraph 1(h)) | `person` on the site, link `zustaendigFuer` | `rollenBezeichnung` · text (e.g. "Shift supervisor Hall 2"); `rolleGv` · select (aufzeichnen / untersuchen / melden, several possible via several records); no private name, unless the customer asks for it |
| Notification data for the authority (Art. 3(2) and (3)) | `inspection` | `meldungsart` · select (anlage / frachtfuehrer / wesentliche_aenderung / schliessung); `anlage` · picker; `mengenkategorie` · select (unter / gleich / über 1,500 t); `befoerderungsmittel` · text (carriers only); `aenderungBeschreibung` · textarea; `behoerdeName` · text (if known); `meldedatum` · datepicker (date of transmission, section 12.1); `unterlagen` · documents (plan, declaration of conformity) |
| Checklist Annex I (readiness) | `inspection` | per element (a)–(j): `item_…` · select (vorhanden / teilweise / fehlt) and a short `bemerkung`; additionally `inScope` · select; `regime` · select (declaration of conformity every 5 years / certificate according to company size); `stichtag` · datepicker. The agent fills the list from the existing objects (reading: site plan file, loss points, procedures, role, annual record, training) and records open points as measures. No legal advice. |

PDF templates (section 6) can be stored not only for the plan and the declaration of conformity but also for the training record and the incident (`formdef.template_file`).

### 5.6 Calculate weight difference and threshold

Three ways, with different levels of evidence:

**Way 1 – function plus trigger (recommended, pattern verified):** a function calculates, a trigger calls it on new or changed weighings and writes the result back. Verified model: function `dp_ist_stunden` with effect `set_property` (`actualHours = hours_between(...)`), called by trigger `dp_ist_stunden_update` (on insert,update, `changed`).

Function `gv_differenz_kg` (`onto_function_create`, `scope_id=<arbeit>`):
```json
{
  "inputs": [{"key": "objekt", "type": "object", "required": true}],
  "body": {"round": [{"-": [{"field": ["sollMengeKg"]}, {"field": ["istMengeKg"]}]}, 2]},
  "effects": [{"type": "set_property", "props": {"differenzKg": "{result}"}}],
  "timeout_ms": 2000
}
```

Trigger `gv_wiegung_differenz` (`onto_trigger_create`, `scope_id=<arbeit>`):
```json
{
  "on": "insert,update",
  "object_types": ["inspection"],
  "enabled": true,
  "condition": {
    "changed": ["sollMengeKg", "istMengeKg"],
    "props": [
      {"key": "gvArt", "op": "eq", "value": "wiegung"},
      {"key": "sollMengeKg", "op": "notempty"},
      {"key": "istMengeKg", "op": "notempty"}
    ]
  },
  "effects": [{"type": "run_function", "function": "gv_differenz_kg", "inputs": {"objekt": "{object_udid}"}}]
}
```

Threshold: `condition.props` compares with a fixed value, not with another field. Therefore calculate the comparison "|difference| ≥ threshold" in a function with `if` and `abs` (operators `abs`, `>=`, `if` are in the whitelist) and write the result into `schwellwertUeberschritten`. Optionally a further trigger creates an incident (`damageReport`) with link `concerns` to the weighing when `schwellwertUeberschritten = ja` (pattern `create_object` with `links` verified). The customer sets the threshold; the regulation names no value.

Notes:
- Rules act asynchronously (events roughly every 60 s). Do not write twice while the result is still missing.
- Always set `condition.changed`: submitting a form writes several fields and produces several events.
- If an object is moved to another scope, a rule only applies if that scope is in its permission list (Verified: platform documentation "Rules & Functions").
- **Unverified:** these concrete functions and triggers for weight differences were not created or executed.

**Way 2 – calculated field in the form (`calc` on the field):** form fields can carry a key `calc` (existing test form with `count_of`/`sum_of` over `linklist`). **Unverified:** whether a `calc` field calculates the difference of two input fields of the same answer live; an earlier test could not read calculated values via MCP.

**Way 3 – computed property (`computed` in `onto_property_def_update`):** **Unverified**, in an earlier test without a visible calculated value.

### 5.7 Photos: define motifs

The structured image storage tells the app which motif is to be photographed. Set it up before first use:
```
onto_scope_structuredimage_categories       scope_id=<arbeit>
onto_scope_save_structuredimage_categories  scope_id=<arbeit>, categories=[
  {"imagename":"01_Verlustpunkt.jpg","caption":"Verlustpunkt","language":"de","thumbnail":true,"versioned":false},
  {"imagename":"02_Vorfall.jpg","caption":"Vorfall","language":"de","thumbnail":false,"versioned":false},
  {"imagename":"03_Reinigung_vorher.jpg","caption":"Reinigung vorher","language":"de","thumbnail":false,"versioned":true},
  {"imagename":"04_Reinigung_nachher.jpg","caption":"Reinigung nachher","language":"de","thumbnail":false,"versioned":true},
  {"imagename":"05_Waage.jpg","caption":"Waagenanzeige","language":"de","thumbnail":false,"versioned":false}
]
```
The upload's file name must match the `imagename` exactly, otherwise only the placeholder appears (Verified: platform documentation "structured image storage"). `versioned: true` keeps several shots of the same motif. Additionally a motif for the site plan, e.g. `00_Lageplan.jpg`.

### 5.8 Typical loss points (suggested list)

Before loss points are created, read the site's operating mode and handling steps (fields on `site`, or ask the customer). The following list is **suggestions for the walk-through**, not established points and not legal advice. The customer confirms or strikes them on site.

| Handling step | Typical loss point (suggestion) | typical risk level (assumption) |
|---|---|---|
| Filling the silo / pneumatic conveying | coupling or connection at the truck ramp | hoch |
| Unloading big bags, octabins or sacks | unloading or tipping station | hoch |
| Loading trucks or containers | loading ramp, especially near a rainwater drain | hoch |
| Drying, dosing, feeding machines | transfer point at the machine | to be set by the customer |
| Milling or regranulating | mill and area with regrind | often niedrig |
| Outdoor storage of granulate or packages | storage under a roof or on open ground | often niedrig |
| Drains or rainwater inlets near the handling | inlet, gully, drain | hoch |
| Cleaning containers or tanks | cleaning place and its drain | hoch |

Create each confirmed example as a loss point (form 5.1), with photo and risk level. Add points not mentioned from the walk-through.

---

## 6. Risk management plan and declaration of conformity as PDF

**Mechanism (Verified: `onto_formdef_save`):** PDF from an Excel template. `formdef.template_file` = `file_udid` from `upload_file_to_object`, plus `formdef.template_filename`; set both inside the formdef JSON. Placeholders in Excel: `##feldkey##`. Subform rows fill row by row; image fields and `signature` become image anchors.

**Steps**
1. Create an Excel template for the risk management plan with elements (a)–(j) from Annex I, paragraph 1 and placeholders `##...##`. The site plan as an image anchor.
2. Create an Excel template for the declaration of conformity following the template in Annex II.
3. Upload the templates with `upload_file_to_object` (type `document`) to an object in the master data scope; note the `file_udid`.
4. Create the form "Risk management plan" or "Declaration of conformity" with `onto_formdef_create` and set fields and template with `onto_formdef_save`.
5. Generate the PDF (submit in the browser or in the app) and attach the PDF to the site or to the archived plan version with `upload_file_to_object`.
6. Optionally create the same Excel templates for the training record and the incident (templates for training and incident records).

**Fields of the declaration of conformity (template Annex II)**

| Key | Widget | Content according to Annex II |
|---|---|---|
| `betreiberNameAnschrift` | textarea | name and address of the economic operator |
| `anlageAnschrift` | textarea | address of the site |
| `registrierungsnummer` | text | registration number (if available) |
| `planDatum` | datepicker (mode date) | date of the attached risk assessment |
| `ort` | text | place |
| `datum` | datepicker (mode date) | date |
| `signature` | signature | signature |

**Legally open – signature:** the widget `signature` is a drawn signature image. Whether that suffices as a "signature" within the meaning of Annex II is not settled. Do not present it in the skill as sufficient.

**Legally open – transmission to authorities:** there is no interface to authorities. In Germany, the competent authority and the notification procedure are still open. Telesherpa holds the plan, the declaration of conformity and the notification data; the customer agent transmits after approval (section 12.1).

**Versions:** document versioning is not verified. Store a new plan version as a new file object and link it to the previous one with `derivedFrom`; put released versions into the archive scope (path B, unverified) or create them there as a form answer (path A).

---

## 7. Deadlines and reminders

Keep deadlines as objects of type `serviceOrder` with `dueDate` (pattern inspection deadlines).

| Deadline | Calculation | Legal basis |
|---|---|---|
| Authority information after an incident | incident date + 30 days | Art. 14(1)(c) |
| Updated plan and renewed declaration of conformity | last notification + 5 years | Art. 5(2) |
| Certificate | per company size 17.12.2027 / 17.12.2028 / 17.12.2030, thereafter every 3 / 4 / 5 years | Art. 6(1)-(3) |
| End of retention | archive date + 5 years | Art. 5(6), third subparagraph; Art. 5(8) |
| Annual internal assessment | annually | Art. 5(8) |
| Plan and declaration of conformity ready for the first time / measures in force | 17.12.2027 (general application) | Art. 26 |
| Review the plan after a change to the site | as soon as master-data-relevant information changes (see below) | Art. 5(1), second subparagraph; Art. 3(3) |
| Re-check guidance / harmonised standard | date set by the customer `naechstePruefung` | Art. 18 (method); manually only |

**Views** (`onto_interface_create_def`), do not replace placeholders with fixed dates:
- "Deadlines in 30 days": `dueDate >= {today}` and `dueDate <= {today+30}`, status not done
- "Overdue": `dueDate < {today}`, status not done
- "Archived cases" with `table.scopes` narrowed to `<firma>_archiv`
- Start cards for users: `onto_startcard_save` (the view must lie in the same scope)

**Automatic reminder:** time rule `on: schedule` with `notify` (in-app) and condition `dueDate lte {today+30}`. Verified model: trigger `wp_erinnerung_30` (active, with marker `reminderSentDue` so that each deadline is reminded only once) plus `wp_erinnerung_reset` (clears the marker on a new deadline). **Unverified:** the actual firing of this time rule has not been measured. There is no MCP tool that fires a time rule once. A 5-year window is not prebuilt; keep the "retain until" date as a field and show it in a view.

Example reminder (in-app, recipients set by the customer):
```json
{
  "on": "schedule",
  "object_types": ["serviceOrder"],
  "enabled": true,
  "condition": {"props": [
    {"key": "dueDate", "op": "lte", "value": "{today+30}"},
    {"key": "dueDate", "op": "notempty"},
    {"key": "orderStatus", "op": "neq", "value": "done"},
    {"key": "reminderSentDue", "op": "empty"}
  ]},
  "effects": [
    {"type": "notify", "to_link": "zustaendigFuer", "title": "Deadline in 30 days", "text": "{object_name} is due on {dueDate}.", "email": false, "push": false},
    {"type": "set_property", "props": {"reminderSentDue": "{dueDate}"}}
  ]
}
```

**Update the plan when the site changes:** on `insert` or `update` to `site`, `zone` or `device` (condition `changed`, e.g. on `jahrestonnen`, `mengenkategorie`, `risikostufe`) create an open measure `serviceOrder` "Check plan and declaration of conformity" (`create_object`) and remind via `notify`. Do not overwrite the plan automatically. Additionally check whether a substantial change under Art. 3(3) exists — the record "Notification data authority" is prepared, the transmission is done by the customer agent after approval (section 12.1). **Unverified:** this concrete rule was not created or fired; check with test data before use, so that not every small change creates a new measure (e.g. create only if no open review measure exists — if the condition allows it, otherwise organisationally).

**Commission guidance:** Telesherpa does not monitor the Official Journal. The customer agent checks public sources on its own schedule and stores findings in Telesherpa (section 12.3). In addition a file object `gvArt = leitfaden` with `naechstePruefung` and the reminder rule from this section.

---

## 8. Export and evidence

- **Reading and assembling:** `onto_object_search` (type filter, modification period), `onto_object_show`, `onto_object_graph` (case with links to site, loss point, measures).
- **Files:** `get_document`, `get_image`, `onto_file_structured`.
- **Reports:** `onto_report_index` shows released reports; `onto_report_csv` / `onto_report_json` execute them. Reports are built by the operator; a customer can request them via `ontouser_service_request`.
- Under AVV v1.0 the customer can export data themselves at any time (reports as CSV/JSON, files).
- For authority or certifier requests: assemble the view "Archived cases" plus the associated PDFs and photos as an evidence package. There is no interface to the authority; the customer agent transmits after approval (section 12.1).

---

## 9. What Telesherpa does not provide here

- Certification (Art. 6) and sensor technology: outside the platform; certificates can only be stored.
- Physical measures on site.
- Technically guaranteed immutability over 5 years (see 3.3). That remains a platform gap.

The following four points the platform does not provide itself; **the customer agent can handle them with its own means** (section 12):

- Transmission to authorities (Art. 3, Art. 5, Art. 14): prepare data and PDFs in Telesherpa, send only after approval (12.1).
- Draw loss points onto an uploaded site plan image (12.2).
- Monitor new commission guidance and the Official Journal (12.3).
- Periodic summary by mail to recipients defined by the customer, only after their approval or rule (12.4).

---

## 10. Legally open points (as a note to the customer)

1. **Signature image** in the declaration of conformity (Annex II): legal assessment open.
2. **Authority:** no interface in Telesherpa; German competence and notification procedure still open. The customer agent proceeds accordingly under section 12.1.
3. **Start of application of Art. 5(6):** the German and English versions of Art. 26 differ.
4. **Retention 5 years:** the archive scope with read-only rights is a rights setting. Whether that suffices for "retain" under Art. 5(6), third subparagraph is assessed by the customer.

---

## 11. Checklist before handover

Report only with values read back.

| # | Check | Tool |
|---|---|---|
| 1 | Three scopes exist, the agent is manager there | `ontouser_scope_index` |
| 2 | Users have `can_read=1`, `can_write=0`, `can_manage_scope=0` in the archive | `list_members`, `ontouser_team_show` |
| 3 | If an admin lock is wanted: customer admin accounts in the archive without `can_write`; record the result and the limits | `list_members`, `ontouser_team_show` |
| 4 | Required object types active in all three scopes | `ontouser_scope_types` |
| 5 | Own fields created (target/actual/difference/threshold, annual quantities, deadlines) | `onto_type_show` |
| 6 | Forms exist, photo widgets with a minimum count, weighing fields | `list_formdefs`, `show_formdef` |
| 7 | Actions point at the right form and the archive scope (`result_scope_id`) | `onto_actiondef_list` |
| 8 | Test answer lands in the archive scope (test data) | `onto_object_show` |
| 9 | Difference and threshold are calculated (test weighing) | `onto_function_index`, `onto_trigger_index`, `onto_object_show` |
| 10 | PDF templates stored (`template_file`, `template_filename`) | `show_formdef` |
| 11 | Deadline views with `{today}` / `{today+30}` | `onto_interface_index`, `onto_interface_show` |
| 12 | Reminder rule exists; note firing as unverified as long as it is not measured | `onto_trigger_index` |
| 13 | No mail buttons (`send`) without the customer's approval | `show_formdef` |
| 14 | Open legal points (section 10) named in the handover | – |
| 15 | Annex I checklist exists; open points created as measures | `list_formdefs`, `onto_object_search` |
| 16 | Activities of third parties and the responsible role recorded, or deliberately kept as missing | `onto_object_search`, `onto_object_graph` |
| 17 | Written procedures and equipment created, or kept as missing | `onto_object_search`, `list_formdefs` |
| 18 | Notification data form for Art. 3 exists (without a send button) | `show_formdef` |
| 19 | Rule "review plan after change" exists; note firing as unverified | `onto_trigger_index` |
| 20 | Customer agent knows section 12 (authority, site plan, guidance, mail) and the approval rule | – |

---

## 12. Tasks for the customer agent outside Telesherpa

Telesherpa supplies the data and the storage. Four jobs the customer's agent does with its own means (public web sources, image editing or code, the customer's mail access). The basic rule remains: send nothing outward — to an authority or by mail — without the explicit approval of a responsible person of the customer.

### 12.1 Notification to the authority

**Goal:** assemble notification data, plan and declaration of conformity from Telesherpa and prepare the notification to the competent authority or fill it in the authority's form or portal (Art. 3(2) and (3), Art. 5(1)(c), Art. 14(1)). Send only after explicit approval by a responsible person of the customer. In Germany the competent authority and the notification procedure are still open (section 10); if a portal is missing, an evidence package is prepared for the responsible person, not sent by yourself to a presumed office.

**Inputs from Telesherpa**

- Notification record (`gvArt = behordenmeldung`) and site: `onto_object_search`, `onto_object_show`, `onto_object_graph`
- Plan PDF, declaration of conformity, incident documents: `get_document`, `get_image` (identifiers `urlslug` and `filetoken` from `onto_object_show` or `onto_file_structured`)
- Released reports, if any: `onto_report_index`, then `onto_report_json` or `onto_report_csv`
- Archived cases via the view or `onto_object_search` in the archive scope

**Procedure with own means**

1. Clarify competence and procedure from public sources of the Member State (still open in DE: record that, do not guess).
2. Fill the authority form or portal with the data read, or produce a submission package (PDF, list of attachments).
3. Present the draft to the responsible person of the customer. Send only after their explicit approval, or hand the package over to them for their own submission.
4. Without approval, do not send.

**Write back to Telesherpa**

- On the notification record set `meldedatum` and the status (`onto_object_set_property` or `onto_object_update`). Attach the receipt, acknowledgement of receipt or the submitted package to the record with `upload_file_to_object` (`type=document`).
- Bring the case into the archive (section 3.4, path A preferred). **Note (Verified):** `upload_file_to_object` on a read-only object can store the file in the write scope of the account. Therefore attach the receipt in the work scope first and archive afterwards; do not upload to an archive object that is already read-only.
- Briefly note the history: `onto_object_addcomment` (who approved, where transmitted, which reference number). No private contact data.

**Checkpoints**

- Approval by a responsible person of the customer is documented before anything leaves the platform towards an authority.
- Receipt or "no portal, package handed over on …" is visible on the record (`onto_object_show`) and, after archiving, lies in the archive scope.
- No form button of type `send` set up for authority mail.

### 12.2 Draw loss points on the site plan

**Goal:** produce an annotated image from the uploaded site plan and the recorded loss points (points, designation, risk level high/low) and store it as a new version on the site. A human checks it before this version counts as the site plan.

**Inputs from Telesherpa**

- Site plan of the site: `onto_object_show` on the site, `onto_file_structured`, image file with `get_image` (or `get_document` if the plan is a PDF)
- Loss points of the site: `onto_object_search` or `onto_object_graph` (link `concerns`), fields `lageAufPlan`, `risikostufe`, `gvArt`, `pfadNachAussen`, `benachbartesGebiet`; existing coordinates; optionally markers of a map view via `onto_interface_map_markers` (geographic map only, not the site plan itself)

**Procedure with own means**

1. Load the site plan image. If no usable image file exists, ask the customer for a plan; do not sketch on a general map and pass that off as the site plan.
2. Draw the loss points with image editing or your own code (position according to `lageAufPlan` or relative description; risk level by colour or with H/L). Do not invent unclear positions; ask, or mark them as unverified.
3. Present the annotated image to a responsible person of the customer for review.

**Write back to Telesherpa**

- Store the checked version on the site with `upload_file_to_object`: as `document` under a new file name and/or as `structuredimage` (category e.g. `00_Lageplan.jpg`, if `versioned: true` is set for it, section 5.7). Do not overwrite the previous version without a copy: create a new file object and link it to the previous version with `onto_object_create_link` via `derivedFrom` and to the site via `hasfile`.
- Record in a comment (`onto_object_addcomment`): checked by, date, which points are drawn in.
- **Unverified:** whether a structured image category with `versioned: true` reliably keeps the old shot. Therefore also keep the file object with `derivedFrom`.

**Checkpoints**

- Annotated image is visible on the site (`onto_object_show`, `get_image` or `get_document`); the raw version remains findable.
- All drawn points correspond to recorded loss points; missing positions are recognisable, not estimated.
- Approval of the review is documented.

### 12.3 Monitor commission guidance and the Official Journal

**Goal:** in the agent's own schedule, regularly check EUR-Lex, pages of the Commission and of the competent national authority (standardised estimation method under Art. 18, guidance, notes on the notification procedure). Store every relevant finding in Telesherpa and trigger a review of the risk management plan. Telesherpa itself does not monitor these sources.

**Inputs from Telesherpa**

- Guidance already stored (`gvArt = leitfaden`): `onto_object_search`, `onto_object_show`, files via `get_document`
- Open measures "Review plan" and deadlines: `onto_object_search` on `serviceOrder`
- Reminder rules: `onto_trigger_index`

**Procedure with own means**

1. Agree the rhythm with the customer (e.g. monthly) and record the source list: EUR-Lex for Regulation (EU) 2025/2365, implementing and delegated acts under Art. 18, Commission pages, and the national authority as soon as it is known.
2. Fetch the sources yourself on the dates (public web, not via Telesherpa).
3. If nothing is new, comment briefly on the guidance object or on the site (`onto_object_addcomment`: checked on, source, no new finding). That keeps it traceable that a check was made.

**Write back to Telesherpa**

- Create a new finding as an object (`onto_object_create`, type `file` or an existing type with `gvArt = leitfaden`): title, date, source (URL), short classification, `naechstePruefung`. Attach the file or a copy with `upload_file_to_object`, link `concerns` to the site (`onto_object_create_link`).
- Create an open measure `serviceOrder` "Check plan and declaration of conformity" with `dueDate` (`onto_object_create`) and assign it to the responsible role (`zustaendigFuer`). The reminder rule from section 7 applies as soon as `dueDate` is set. **Unverified:** the actual firing of the time rule (see section 7).
- Do not overwrite the plan automatically.

**Checkpoints**

- Every finding has a traceable source and a date (`onto_object_show`).
- After a relevant finding an open review measure exists.
- Empty reports (checked, nothing new) are also traceable as a comment.

### 12.4 Periodic summary by mail

**Goal:** at a rhythm agreed with the customer, pull a report from Telesherpa, produce a short summary and send it via the customer's mail access — only to the recipients defined by the customer and only after their approval or according to a rule they have laid down in writing (e.g. "monthly to this distribution list as long as I do not object").

**Inputs from Telesherpa**

- Open and overdue deadlines, incidents, annual status, open points of the Annex I checklist: `onto_object_search`, `onto_object_show`, `onto_object_graph`
- Released reports: `onto_report_index`, `onto_report_json` or `onto_report_csv` (reports must have been set up by the operator or the customer; otherwise assemble the objects yourself)
- No Telesherpa tool sends this mail. Buttons of type `send` in forms trigger a mail with recipients fixed in the form definition; do not set those up for this report, unless the customer explicitly asks for it (basic rule, checklist no. 13).

**Procedure with own means**

1. Obtain recipients, rhythm and approval rule from the customer in a binding way and record them internally at the agent (not in Telesherpa as freely visible private addresses if avoidable; a role designation is enough).
2. Produce the report (deadlines, open incidents, missing Annex I points, new guidance). No legal advice, no invention of missing figures.
3. Send via the customer's mail access. Either every single mail after approval, or without renewed individual approval only if the customer has issued a permanent rule. Recipients other than agreed: do not send.

**Write back to Telesherpa**

- Store a copy of the summary as `document` on a report or site object (`upload_file_to_object`) or comment briefly on the sending (`onto_object_addcomment`: date, which recipient group, approval or rule). No private e-mail addresses in comments if a role or distribution list designation is enough.
- Optionally keep the sending in the archive if the customer wants to retain the report as evidence (section 3.4).

**Checkpoints**

- Recipient list and approval or rule are defined by the customer and were adhered to.
- The content of the mail matches the data read in Telesherpa (`onto_report_json` or the objects).
- In Telesherpa it is traceable that and when a report went out, without unnecessary personal data.

---

## 13. Additional processes (Plastics Europe / OCS practice)

This skill already covers loss-point walks, containment and drainage, cleaning and inspection, weighings, incidents, the risk management plan and declaration as PDF, basic training records, third-party master data (suppliers, subcontractors, external storage), responsible roles, annual records, the internal evaluation under Art. 5(8), certificate files, and the four out-of-platform tasks in section 12.

What follows are processes that the Plastics Europe page and the linked webinar describe and that sections 1–12 do not set up: a process-oriented hot-spot / scenario analysis, internal audits and a closed improvement loop, operational involvement of logistics partners, a role-specific training programme including briefing of external drivers, the distinction between the OCS pledge and OCS Europe certification (including the audit cycle), OCS control points and stations, a documented spill response, unloading checks taken from written procedures, the Art. 10 pictogram as evidence, and material types (pellets, flakes, powders and similar).

Physical work on site, the certification decision itself, and legal acts (for example appointing an authorised representative) remain outside the platform (section 9). The agent records, reminds and prepares evidence. It does not print posters, install monitors, close a works gate, or issue a certificate.

### 13.1 Additions to the legal frame (section 1)

Add these rows to the table in section 1 only as orientation for the data model, not as legal advice:

| Topic | Content | Legal basis / source |
|---|---|---|
| Maritime sector | shippers and operators, agents and masters of seagoing ships that carry plastic granulate in cargo containers and call at or leave a Member State port — only if the customer is in this activity | Art. 1(2)(d), as presented on webinar slide 7 |
| Authorised representative of a non-EU carrier | a non-EU carrier carrying granulate in the EU must designate an authorised representative in a Member State | Art. 1(2)(c) and Art. 4(1), webinar slide 7 |
| Pictogram | where applicable, use of the pictogram in Annex V on the label, the packaging, in the package leaflet or in the safety data sheet | Art. 10; webinar slides 8 and 13, with the REACH restriction noted there |
| OCS and OCS Europe Certification | the voluntary pledge and the externally auditable certification scheme are not the same thing. Do not present OCS Europe certification as a substitute for the certificate under Art. 6 unless the customer has had that question legally reviewed. **Legally open:** whether and when a Member State recognises the scheme under Art. 8 | Plastics Europe page, section distinguishing OCS and OCS Europe Certification; position paper on Art. 6 and 8 |

**Legally open — sea transport application date:** the published skill names 17.12.2028 only as a certification date for medium-sized companies (Art. 6). If the customer is in maritime transport, check Art. 26 with them; do not invent the date.

### 13.2 Data-model extensions (section 4)

New rows or extensions, still with existing types:

| Meaning | Object type (existing) | Flag | Important fields |
|---|---|---|---|
| Hot-spot / loss scenario | `inspection` | `gvArt` = `hotspot` | process step, location / loss point, event, cause, frequency, indoor/outdoor, possible quantity, barriers, proposed measure |
| Internal audit | `inspection` | `gvArt` = `audit` | kind (internal / external / OCS control / OCS renewal / Art. 6), date, site, result, findings, protocol (document) |
| OCS control point | `zone` (or the type already used for loss points) | `gvArt` = `kontrollpunkt` (in addition to, or as a flag on, an existing loss point) | link to the loss point, walk route, `lageAufPlan` |
| OCS station (cleaning and containment kit at the point of need) | `device` (or `tool`) | `gvArt` = `ocs_station` | name, location / loss point, intended inventory (text), inspection interval |
| OCS officer / focal point | `person` | `rolleGv` extended with `ocs_verantwortlich` (keep `aufzeichnen` / `untersuchen` / `melden`) | role title, site via `zustaendigFuer`; no private contact |
| Spill response and other written procedures | `file` or `inspection`, as in section 5.5 | `gvArt` = `verfahren` | already covered in section 5.5; store at least one procedure for “stop — secure — collect — separate — report” |
| Partner (extension of third parties) | `organisation` | `rolleDritter` extended with `spedition` / `reinigung` / `logistik` / `dienstleister` (keep `zulieferer` / `unterauftragnehmer` / `externes_lager`) | name, activity, site; optional scheme or certificate status (text or document); no private addresses |
| Briefing or training of an external party | `inspection` | `gvArt` = `schulung` and `zielgruppeRolle` e.g. fahrer / spediteur / lieferant / unterauftragnehmer | date, content, number of participants or role, evidence (document), site |
| Pictogram evidence (Art. 10) | `inspection` | `gvArt` = `piktogramm` | where used (label / packaging / leaflet / SDS), applicable yes/no/not applicable, photo or document |
| Authorised representative (non-EU carrier) | `file` on the organisation, or `organisation` field | — | designation document, Member State (text); the appointment itself is not done in Telesherpa |
| OCS pledge versus certificate | fields on `site` | replace the single optional “OCS status” with two fields if the customer uses OCS | `ocsVerpflichtung` (yes/no, date), `ocsZertifikat` (file, issued on, valid until, certification body) — keep the Art. 6 certificate as today |
| Awareness log (optional) | `inspection` | `gvArt` = `sensibilisierung` | kind (briefing / poster / shop-floor meeting / suggestion scheme / other), date, target role, evidence; no private names |

**Links:** reuse `concerns` (scenario, audit, briefing, pictogram → site; station and control point → loss point), `zustaendigFuer` (OCS officer ↔ site or measure), `hasfile`, `derivedFrom`. A weighing that belongs to a larger spill: `concerns` from the weighing to the incident (verify with `onto_link_index` that the type may connect those objects; if not, record the weighing id in a text field and comment).

**Material type** (pellets, flakes, powder, film scraps, pigment, additive, other): add a `materialart` options field on the incident form (5.2) and the cleaning form (5.3). The Plastics Europe definition already includes flakes and powders; the forms in sections 5.2 and 5.3 do not distinguish them without this field.

### 13.3 Additional forms (section 5.5)

Create them with `onto_formdef_create` and `onto_formdef_save`, same principles as section 5 (photos before submit, mandatory fields only where a rule requires them, roles rather than names).

#### Hot-spot / scenario analysis

Purpose: record concrete activities and loss paths, not only a place and a high/low rating. Starting point for a walk, not a legal finding. The customer confirms or deletes each scenario on site.

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `anlage` | picker | Site | yes | |
| `verlustpunkt` | picker | Loss point | no | create the loss point first, or in the same walk |
| `prozessschritt` | text | Process step | yes | e.g. sampling, dryer cleaning, loading, traffic route, separator, conveying line, goods receipt — examples from practice, not a closed list |
| `ortInnenAussen` | select | Indoor / outdoor | no | innen / aussen |
| `ereignis` | textarea | Event and cause | yes | |
| `haeufigkeit` | text | Frequency | no | customer's estimate, do not invent |
| `moeglicheMengeKg` | float | Possible quantity (kg) | no | |
| `barrieren` | textarea | Barriers already in place | no | |
| `foto` | images | Photo | yes (`min_count:1`) | |
| `massnahmeVorschlag` | textarea | Proposed measure | no | prevention / containment / clean-up |
| `risikostufe` | select | Risk level | yes | hoch / niedrig |
| `datum` | datepicker (mode date) | Date | yes | |

After a confirmed scenario, create or update the loss point (form 5.1) and, where the customer agrees, a measure (`serviceOrder`). Extend the suggestion list in section 5.8 with: sampling points, dryer cleaning, traffic routes, separators, conveying lines, goods receipt (truck unloading). They remain suggestions, not established facts.

#### Internal audit

Purpose: plan, perform and follow up internal (and, where relevant, external) audits of sites, yards, routes and drainage.

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `anlage` | picker | Site | yes | |
| `auditArt` | select | Kind | yes | intern / extern / ocs_control / ocs_renewal / art6 |
| `auditDatum` | datepicker (mode date) | Date | yes | |
| `ergebnis` | select | Result | yes | erfuellt / teilweise / nicht_erfuellt / nicht_zutreffend |
| `feststellungen` | textarea | Findings | no | |
| `protokoll` | documents | Protocol | no | |
| `naechstesAudit` | datepicker (mode date) | Next audit | no | also set a `serviceOrder` deadline (section 13.4) |
| `signature` | signature | Signature of the person recording | no | signature image only |

For each finding that requires action, create a `serviceOrder` (`orderKind` = `gv_massnahme`) with `dueDate` and `zustaendigFuer`. **Unverified:** a subform of findings inside the audit form; if `subform` is not used here, create one measure object per finding.

#### Walk plan and cleaning interval

Do not replace form 5.3. Add on the loss point (or on a small `inspection` “walk plan” / “cleaning interval”):

- `begehungIntervall` (text, e.g. “weekly”) and `naechsteBegehung` (datepicker)
- `reinigungIntervall` and `naechsteReinigung`
- optional checklist items as switches that the customer names (do not invent a standard checklist; the official OCS employee/management checklists were not linked from the page)

A scheduled reminder (section 7 pattern, `notify` to `zustaendigFuer`, in-app, `email: false`) for `naechsteBegehung` and `naechsteReinigung`. **Unverified:** the actual firing of the schedule, as in section 7.

#### OCS station

Use the existing equipment form (section 5.5) with `gvArt` = `ocs_station`, plus:

| Key | Widget | Label | Notes |
|---|---|---|---|
| `sollInventar` | textarea | Intended inventory | what should be at the point of need (broom, shovel, vacuum, containment) — only what the customer specifies |
| `inventarVollstaendig` | switch | Inventory complete | on the inspection / cleaning form when the station is checked |
| `foto` | images | Photo of the station | |

#### Spill response (procedure + incident fields)

Store a written procedure (`gvArt` = `verfahren`) with the sequence stop — secure — collect — separate — report, if the customer uses it. Extend form 5.2 (do not invent a second incident form) with:

| Key | Widget | Label | Notes |
|---|---|---|---|
| `materialart` | select | Material type | pellets / flocken / pulver / folienschnipsel / pigment / additiv / sonstiges |
| `getrennt` | switch | Collected material separated | “Trennen” in the webinar response chain |
| `ocsInformiertAm` | datepicker | OCS officer informed on | only the date; role via `zustaendigFuer`, no private address |
| `wiegung` | picker or text | Linked weighing | for larger spills the customer wants weighed; do not set a weight threshold yourself |

If a threshold for “larger spill” exists, it is the customer's figure, stored as a field or in the procedure, not a number taken from an example plant.

#### Unloading check (from a written procedure)

Purpose: record that a site-specific work instruction was followed (example from one plant, not a general rule: gate closed during unloading; no unloading above a wind speed the *customer* has set).

| Key | Widget | Label | Required | Notes |
|---|---|---|---|---|
| `anlage` | picker | Site | yes | |
| `verlustpunkt` | picker | Unloading point | no | |
| `verfahren` | picker or documents | Applicable procedure | no | |
| `torGeschlossen` | switch | Gate closed during unloading | no | only if the customer's procedure requires it |
| `windOk` | switch | Unloading permitted under the customer's wind rule | no | do not copy 11 m/s from a sample plant |
| `windHinweis` | text | Wind rule applied | no | quote the customer's rule |
| `foto` | images | Photo | no | |
| `bemerkung` | textarea | Remark | no | e.g. unloading postponed |
| `datum` | datepicker | Date | yes | |

#### Pictogram evidence (Art. 10)

| Key | Widget | Label | Notes |
|---|---|---|---|
| `anlage` | picker | Site | |
| `anwendbar` | select | Art. 10 applicable | ja / nein / nicht_geprueft — the customer decides; the REACH condition was noted in the webinar, do not decide it |
| `stelle` | select | Where used | etikett / verpackung / beilage / sdb / keine |
| `fotoOderDokument` | images or documents | Evidence | |
| `datum` | datepicker | Date | |

#### Training programme (extension of the training record)

Keep the existing training form. Add:

| Key | Widget | Label | Notes |
|---|---|---|---|
| `schulungsweg` | select | Path | anlagenpersonal / standortlogistik / fahrereinweisung / externes_wbt / sonstiges |
| `inhaltePflicht` | textarea or switches | Content covered | equipment knowledge and use; procedures; prevention, containment, clean-up; monitoring and reporting of releases — tick only what was actually trained |
| `standortErgaenzung` | textarea | Site-specific supplement | the webinar stresses that a generic WBT is not enough |
| `wissenscheck` | select | Knowledge check | bestanden / nicht_bestanden / nicht_durchgefuehrt |
| `naechsteSchulung` | datepicker | Next training | recurring training; also a `serviceOrder` deadline |
| `externesAngebot` | text | External course, if any | e.g. title and public URL the customer chose; no endorsement required |

#### Awareness log (optional)

Only if the customer wants awareness activities on record. Short form: kind, date, target role, evidence (`documents` or `images`). Do not use Telesherpa to send posters or mails (`send` buttons: checklist item 13).

#### Partner record (extension of “Activities of third parties”)

Add to the existing form:

| Key | Widget | Label | Notes |
|---|---|---|---|
| `rolleDritter` | select | Role | include `spedition`, `reinigung`, `logistik`, `dienstleister` |
| `anforderungen` | textarea or documents | Requirements communicated | what the customer requires of the partner |
| `unterrichtungAm` | datepicker | Briefed on | |
| `schulungsnachweis` | documents | Training evidence | partner's own record, or a Telesherpa training object linked with `concerns` |
| `ocsOderZertifikat` | documents or text | Partner's OCS or other certificate | store only, no legal assessment |

### 13.4 Deadlines and reminders (section 7)

Additional `serviceOrder` deadlines, same reminder pattern as section 7 (`notify` to `zustaendigFuer`, in-app, merker so that each deadline is reminded once). **Unverified:** actual firing of the schedule.

| Deadline | Calculation | When to use |
|---|---|---|
| Next walk / next cleaning of a loss point | date set by the customer on the loss point | all sites that use intervals |
| Next role-specific training | date on the training record or programme | recurring training |
| Annual internal audit | yearly, customer's date | in addition to the internal evaluation under Art. 5(8); the customer decides whether one event covers both the evaluation and a management review under Annex I, paragraph 6 |
| Review of risk analysis and training content after an incident, audit or relevant inspection | set when the source object is closed | closed improvement loop |
| OCS Europe control audit (documentary, years 1 and 2) | anniversary of the OCS certificate | only if the customer holds or pursues that certificate |
| OCS Europe renewal audit | before the end of year 3 | same |
| Corrective action plan after an OCS non-conformity | finding date + 30 days | only for OCS scheme non-conformities; do not reuse this 30-day period for the Art. 14 authority information (that remains incident + 30 days) |
| Art. 6 certificate | already in section 7 | unchanged |

When a new audit finding, incident or relevant cleaning is recorded, a trigger may create an open measure “Review risk analysis and training content” (`create_object` on `serviceOrder`, `notify`). Do not overwrite the plan automatically (same rule as section 7). **Unverified:** this concrete rule has not been created or fired; test with test data so that not every minor comment opens a new measure.

**Loss calculation report:** the annual record (section 5.5) already holds the yearly estimate. If the customer wants a running total, set up or request a report (`onto_report_index`, then `onto_report_json` or `onto_report_csv`) that sums `gesammelteMengeKg` from cleanings, incident quantities and weighing differences for a period. If no report exists, the operator or the customer can request one with `ontouser_service_request`; otherwise assemble the objects with `onto_object_search`. Do not invent a standardised method (Art. 18 is still open; keep `schaetzmethode`).

### 13.5 Handover checklist additions (section 11)

| # | Check | Tool |
|---|---|---|
| 21 | Hot-spot / scenario form exists; confirmed scenarios are linked to loss points | `list_formdefs`, `show_formdef`, `onto_object_search` |
| 22 | Walk and cleaning intervals and reminders exist, or were deliberately omitted | `onto_object_search`, `onto_trigger_index` |
| 23 | Internal-audit form and at least one planned audit deadline exist, or were deliberately omitted | `list_formdefs`, `onto_object_search` |
| 24 | `rolleDritter` includes logistics / cleaning / service partners if the customer has such partners; briefing evidence can be stored | `onto_type_show`, `show_formdef` |
| 25 | Training form has paths, required content, site supplement and next date | `show_formdef` |
| 26 | OCS pledge and OCS certificate are separate from the Art. 6 certificate, if the customer uses OCS | `onto_object_show` |
| 27 | Spill procedure stored; incident form has material type, separation and OCS-officer field | `onto_object_search`, `show_formdef` |
| 28 | Customer agent knows section 13.6 and the approval rule | – |

### 13.6 Tasks outside Telesherpa: three additions

The four tasks in section 12 stay as they are. Three more follow the same pattern: Telesherpa holds the data; the agent uses its own means; nothing leaves the platform toward an authority, a certification body or a partner without the customer's explicit approval.

**Control points on the site plan.**

When control points and OCS stations have been recorded, include them in the annotated site plan (section 12.2): same tools (`get_image` / `get_document`, `onto_object_search`, `lageAufPlan`), same human review before the new version becomes the site plan, same `derivedFrom` / `upload_file_to_object` write-back. Unclear locations: do not invent them.

#### Evidence package for a certification body (Art. 6 or OCS Europe)

**Goal:** assemble from Telesherpa the plan, declaration, annual records, training records, audits, incidents, photos and certificates that the customer wants to show a certification body, and hand the package to the responsible person or, after their explicit approval, submit it in the body's portal or mailbox. There is no Telesherpa interface to a certification body (section 9).

**Inputs from Telesherpa**

- Site, plan PDF, declaration, Art. 6 and, where applicable, OCS certificate: `onto_object_search`, `onto_object_show`, `onto_object_graph`, `get_document`, `get_image` (identifiers `urlslug` and `filetoken` from `onto_object_show` or `onto_file_structured`)
- Annual records, internal evaluations, audits, training, incidents, measures, Annex I checklist: `onto_object_search`, `onto_object_show`
- Released reports, if any: `onto_report_index`, then `onto_report_json` or `onto_report_csv`
- Archived cases via the view or `onto_object_search` in the archive scope

**Procedure with own means**

1. Agree with the customer which scheme is in scope (Art. 6, OCS Europe, or both) and which body will receive the package. Do not present OCS as a substitute for Art. 6 unless the customer has had that legally reviewed.
2. Compile the package (PDF list, files). No legal advice, no invented figures, no documents that are not in Telesherpa or supplied by the customer.
3. Put the draft to the responsible person. Send or upload only after their explicit approval — or hand them the package so they can submit it themselves.
4. Without approval, do not send.

**Write back to Telesherpa**

- Comment on the site or on the certificate file (`onto_object_addcomment`: who approved, which body, which business reference). No private contact data.
- Receipt or the submitted pack: `upload_file_to_object` (`type=document`) first in the working scope, then archive (section 3.4, route A preferred). **Verified note from section 12.1:** `upload_file_to_object` on a read-only object may land the file in the account's write scope.
- For an OCS non-conformity: create or update the corrective `serviceOrder` with `dueDate` (finding + 30 days, if the customer follows the scheme rule) and store the action plan as a document.

**Checkpoints**

- Approval is documented before anything leaves the platform toward a certification body.
- Receipt or “package handed over on …” is visible on the object (`onto_object_show`) and, after archiving, in the archive scope.
- No form button of type `send` for correspondence with a certification body.

#### Brief drivers, suppliers, contractors and logistics partners

**Goal:** carry out, or obtain evidence of, the instruction required for medium and large companies with sites of at least 1,500 t (Annex I, paragraph 6(c)) and the training of hauliers and service providers described in the Plastics Europe measures — using the customer's own means (on-site briefing, the partner's own training, or an external course the customer has chosen). Store the evidence in Telesherpa. Contacting a real person or sending material to a partner only after the customer's approval.

**Inputs from Telesherpa**

- Third-party organisations and the applicable written procedures: `onto_object_search`, `onto_object_show`, `onto_object_graph`, `get_document`
- Existing training records for the same roles: `onto_object_search`
- Loss points and equipment the briefing should refer to, if the customer wants a site-specific supplement: `onto_object_show`, `get_image`

**Procedure with own means**

1. Agree with the customer the target roles, the content (procedures for prevention, containment and clean-up), the rhythm, and whether the agent may contact partners at all. Default: the agent prepares the briefing pack; the customer or the partner's supervisor delivers it.
2. Prepare the pack from the stored procedures and, where useful, from released reports. No legal advice.
3. If the customer has approved a named distribution: send via the customer's mail access, same rule as section 12.4. If not: hand the pack to the responsible person and stop.
4. On-site driver induction is done by the people on site. The agent only records that it took place, with the evidence the customer supplies.

**Write back to Telesherpa**

- A training or briefing record (`gvArt` = `schulung`, path `fahrereinweisung` or `standortlogistik`) with date, role, content, evidence (`upload_file_to_object` or `documents` on the form), link `concerns` to the partner organisation and the site (`onto_object_create_link`).
- Set `unterrichtungAm` on the partner record (`onto_object_set_property` or `onto_object_update`).
- Comment (`onto_object_addcomment`): approval or standing rule, which role was briefed, not a private address.

**Checkpoints**

- No contact with a partner without the customer's approval or standing rule.
- Evidence is visible on the training or partner object (`onto_object_show`).
- Recipients other than agreed: do not send.

#### Watch OCS scheme updates (and other sources the customer names)

**Goal:** in the same schedule as section 12.3, check whether the OCS Europe scheme or its recognition under Art. 8 has changed, if the customer uses or plans to use that scheme. Store each relevant finding and open a measure to review the plan. Telesherpa itself does not monitor these sources.

**Inputs from Telesherpa**

- Guidance already stored (`gvArt` = `leitfaden`) and any stored scheme documents: `onto_object_search`, `onto_object_show`, `get_document`
- Open “Review plan” measures: `onto_object_search` on `serviceOrder`

**Procedure with own means**

1. Agree the sources with the customer (for example the public OCS Europe scheme page, and official pages on Art. 8 once they exist). Do not scrape member-only areas.
2. At the agreed dates, fetch the public sources (the open web, not via Telesherpa).
3. If nothing is new, comment briefly (`onto_object_addcomment`: checked on, source, no new finding).

**Write back to Telesherpa**

- New finding as a `leitfaden` object, as in section 12.3: title, date, source URL, short classification, `naechstePruefung`, file via `upload_file_to_object`, link `concerns` to the site.
- Open a `serviceOrder` “Review plan and, if applicable, OCS evidence” with `dueDate` and `zustaendigFuer`. Do not overwrite the plan automatically. Do not state that OCS now replaces Art. 6.

**Checkpoints**

- Every finding has a traceable source and a date (`onto_object_show`).
- Empty checks (checked, nothing new) are also visible as comments.

### 13.7 Sources for this section

Read on 4 December 2026; the statements above stay within what these pages say.

- Plastics Europe, pellet loss prevention (German page): https://plasticseurope.org/de/nachhaltigkeit/kunststoffe-und-gesundheit/mikroplastik/pellet-loss-prevention/
- Plastics Europe, webinar slides of 11 November 2026 (PDF): https://plasticseurope.org/de/wp-content/uploads/sites/3/2026/11/261111-Webinar-PLPR.pdf
- OCS Europe certification scheme: https://ocscertification.eu/the-solution/ocs-certification-scheme
- English sister page with the six OCS pledge pillars: https://plasticseurope.org/sustainability/circularity/waste-management-prevention/pellet-loss-prevention/

The OCS manual and the official OCS checklists were not linked from the German page as retrieved; they are therefore not treated as configured requirements above.

## More on this

A worked walk-through of this scenario, in German and English: [blog post](https://www.telesherpa.com/de/blog/granulatverlust-register-2027) · [English](https://www.telesherpa.com/en/blog/granulatverlust-register-2027).
