# PrairieCare POC — Implementation Plan (single-file `index.html`)
Architect: Opus. Coder: Sonnet. Verifier: Opus.

Target: one self-contained `/home/claude/prairiecare-poc/index.html`, ~1,400–1,700 lines. Inline `<style>` + one inline `<script>` (vanilla ES2017+). No CDNs, fonts, images, fetch, frameworks. Charts = SVG strings built in JS. All state in memory; only `localStorage` use = remember last username (try/catch).

Priority features only: 1 Patient search · 2 Unified patient summary · 3 Lab results with trends · 4 Medication & allergy list · 5 Critical alerts · 6 Role-based secure login (simulated) · 7 Audit log.

---
## 1. File structure
```
<!DOCTYPE html><html lang="en"><head> charset, viewport, <title>PrairieCare – Unified Patient Dashboard (Demo)</title>
<style> 1 tokens · 2 base/reset/focus-visible · 3 layout (.demo-banner, header, .shell sidebar+main) · 4 components (buttons, inputs, cards, tables, chips, badges, tabs, alert banner, locked states) · 5 view-specific · 6 media queries (<900, <600), prefers-reduced-motion </style></head>
<body>
 <div class="demo-banner" role="note">DEMO ONLY — fictional data, simulated login, no real authentication or PHI.</div>
 <div id="app"></div>
 <div id="live" class="sr-only" aria-live="polite"></div>
<script>'use strict';
/* 0 CONFIG (DEMO_TODAY, LAB_CATALOG, DRUG_CLASS, ALLERGY_CLASS, SOURCES, MONITORING_RULES, IDLE_MS) */
/* 1 RAW SOURCE DATA (EHR_RAW, LIS_RAW, RX_RAW, PACS_RAW) */
/* 2 NORMALIZATION  3 MPI  4 ALERT ENGINE  5 AUTH & RBAC  6 AUDIT  7 UTILITIES  8 CHARTS  9 VIEWS  10 ROUTER & EVENTS  11 BOOT */
</script></body></html>
```
Rendering: views return HTML strings set via `innerHTML`; EVERY interpolated value through `esc()`. Event delegation on `#app` (click, input, submit, keydown) keyed by `data-action`.

## 2. Constants
- `DEMO_TODAY = new Date('2026-11-20T12:00:00')` — all overdue/age logic; show "Demo date: 20 Nov 2026" in footer.
- `SOURCES = {EHR:{label:'EHR',name:'Connect EHR (visits/notes)',cls:'src-ehr'}, LAB:{label:'LAB',name:'Provincial Lab LIS',cls:'src-lab'}, RX:{label:'RX',name:'Community Pharmacy Network',cls:'src-rx'}, IMG:{label:'IMG',name:'PACS / Radiology RIS',cls:'src-img'}}`
- `LAB_CATALOG` (canonical units; aliases = codes LIS may send):

| code | name | unit | refLow | refHigh | critLow | critHigh | aliases |
|---|---|---|---|---|---|---|---|
| K | Potassium | mmol/L | 3.5 | 5.0 | 2.8 | 6.0 | K, POT, K+ |
| NA | Sodium | mmol/L | 135 | 145 | 120 | 160 | NA, SOD |
| CREA | Creatinine | µmol/L | 50 | 110 | null | 400 | CREAT, CRE |
| EGFR | eGFR | mL/min/1.73m² | 60 | 120 | null | null | GFR, EGFR |
| HGB | Hemoglobin | g/L | 120 | 160 | 70 | 200 | HB, HGB |
| GLU | Glucose (random) | mmol/L | 3.9 | 11.0 | 2.5 | 25 | GLU, GLUC |
| A1C | Hemoglobin A1c | % | 4.0 | 6.0 | null | null | HBA1C, A1C |
| INR | INR | ratio | 0.9 | 1.2 | null | 4.5 | INR, PTINR |

- `DRUG_CLASS` {amoxicillin:'penicillin','amoxicillin-clavulanate':'penicillin',penicillin:'penicillin',cephalexin:'cephalosporin','sulfamethoxazole-trimethoprim':'sulfonamide',ibuprofen:'nsaid',naproxen:'nsaid','acetylsalicylic acid':'nsaid',codeine:'opioid',morphine:'opioid'}
- `ALLERGY_CLASS` {penicillin:'penicillin',penicillins:'penicillin',amoxicillin:'penicillin','sulfa drugs':'sulfonamide',sulfonamides:'sulfonamide',nsaids:'nsaid',ibuprofen:'nsaid',asa:'nsaid',codeine:'opioid',latex:'latex',peanuts:'food'}
- `MONITORING_RULES = [{drug:'warfarin',lab:'INR',maxDays:30},{drug:'metformin',lab:'A1C',maxDays:180},{drug:'ramipril',lab:'K',maxDays:180}]`
- `IDLE_MS = 15*60*1000`

## 3. Data model
### 3.1 Raw sources (deliberately inconsistent; Alberta PHN = 9 digits)
**EHR_RAW** (FHIR-like, ISO dates, gender male/female):
```js
{ mrn:'EHR-100234', name:{family:'Chen', given:['Margaret','Ann']}, birthDate:'1958-03-14', gender:'female',
  phn:'98765-4321', telecom:'403-555-0142', address:{line:'12 Elbow Dr SW', city:'Calgary', prov:'AB', postal:'T2S 1A1'},
  problems:['Chronic kidney disease stage 3','Hypertension'],
  allergies:[] /* optional, EHR-documented */,
  encounters:[{encId:'V-88121', date:'2026-10-02', class:'Outpatient', dept:'Nephrology Clinic', provider:'Dr. A. Singh', reason:'CKD follow-up', note:'...'}] }
```
**LIS_RAW** (HL7 v2 ORU-like, one row per result):
```js
{ lab_pid:'LB-55821', pt_name:'CHEN, MARGARET A', birth:'14/03/1958' /*DD/MM/YYYY*/, sex:'F', hc_num:'987654321' /*may be ''*/,
  accession:'ACC-...', test_code:'POT', value:'6.4', units:'mmol/L', collected:'20261002 0830' /*YYYYMMDD HHmm*/, src_flag:'HH' }
```
Generate with helper `lisSeries(pid, ptName, birth, sex, hc, testCode, units, [[collected,value],...])` → rows, accession `ACC-${pid}-${testCode}-${i}`. `LIS_RAW = [].concat(lisSeries(...),...)`. Ignore `src_flag`; always recompute flags from catalog.

**RX_RAW** (one per patient):
```js
{ rx_patient_id:'PH-7781', first:'Margaret', last:'Chen', dob:'03/14/1958' /*MM/DD/YYYY*/, sex:'2' /*1=M,2=F*/, phn:'987 654 321',
  allergies:[{agent:'Sulfa drugs', reaction:'Rash', sev:'moderate'}],
  dispenses:[{din:'02221829', drug:'Ramipril', strength:'5 mg', route:'PO', sig:'Once daily', start:'01/15/2024', prescriber:'Dr. A. Singh', status:'A' /*A|D*/}] }
```
**PACS_RAW** (one row per study):
```js
{ pacs_id:'IMG-0042', patient:'Margaret A. Chen', dob:'1958.03.14', sex:'F', phn:'AB987654321',
  study_uid:'1.2.840.9.1001', modality:'US', body_part:'Kidneys', study_date:'2026.09.15', status:'FINAL'|'PENDING',
  impression:'...', followup_due:'' | '2026.10.01' }
```
### 3.2 Unified schema
```js
Patient = { id:'MPI-0001', given, middle, family, display:'Chen, Margaret', dob, sex:'F'|'M'|'U', phn:'987654321', phone, address,
  links:[{system, sourceId, method, score}], duplicatesMerged:[mrn...],
  problems:[{text, source}], encounters:[{id,date,type,dept,provider,reason,note,source}] /*desc*/,
  labs:[{id, code, name, value:Number, unit, refLow, refHigh, flag:'N'|'H'|'L'|'HH'|'LL', datetime:'YYYY-MM-DDTHH:mm', source:'LAB', sourceId}] /*asc*/,
  meds:[{id, din, drug, dose, route, freq, start, prescriber, active, source:'RX'}],
  allergies:[{substance, cls, reaction, severity, sources:['RX','EHR']}],
  imaging:[{id, date, modality, bodyPart, status:'Final'|'Pending', impression, followupDue|null, source:'IMG'}], alerts:[] }
```
Fragment = `{system, sourceId, given, middle, family, dob, sex, phn, raw, payload:{...normalized items}}`.
Globals: `PATIENTS`, `PATIENT_BY_ID`, `UNMATCHED` ({fragment, reason, candidate, score}), `INTEGRATION_STATS` (per system: raw, fragments, linkedPHN, linkedNameDOB, unmatched; plus duplicatesMerged), `RAW_BY_PATIENT` for the explorer.

### 3.3 MPI matching (in order)
1. Normalize identity: PHN strip non-digits, take last 9, valid only if exactly 9. Names uppercase, strip accents (`normalize('NFD').replace(/[̀-ͯ]/g,'')`) & punctuation, first given only. DOB ISO. Sex M/F/U.
2. Deterministic: PHN equal → `'PHN exact'`, 100.
3. Probabilistic (no PHN or not found): family exact 40 + DOB exact 40 + first-given exact 15 (or first-initial only 8) + sex 5. ≥80 → link `'Name+DOB'`; 60–79 → UNMATCHED 'Possible match – needs review' with candidate; <60 → UNMATCHED 'No match'.
4. Seeding: EHR first. EHR fragment with existing PHN = duplicate registration → merge, method `'PHN exact (duplicate EHR registration merged)'`, count duplicatesMerged. Then LAB, RX, IMG. Non-EHR never creates patients.
5. EHR demographics win; fill blanks from others.
6. Dedup: labs by accession, meds by din+start, encounters by encId, imaging by study_uid, allergies by cls (or lowercased substance) merging `sources`.

Fixtures MUST exercise: one duplicate EHR registration (Nilsson), one LIS group with blank PHN matched by Name+DOB (Whitehorse), pharmacy name variant "Dan" for Daniel matched by Name+DOB (40+40+8+5 = 93 ≥80 — give RX blank or mismatched phn so it goes probabilistic), one unmatched LIS record.

## 4. Patients (8)
| MPI | Patient | DOB/Sex | City | Scenario | Expected alerts |
|---|---|---|---|---|---|
| MPI-0001 | Margaret Ann Chen | 1958-03-14 F | Calgary | CKD3, HTN. K 4.6→5.2→5.8→**6.4** (latest 2026-10-02). Creatinine 140→190→240. Meds ramipril, spironolactone. Sulfa allergy. | CRITICAL K 6.4 |
| MPI-0002 | Daniel Whitehorse | 1971-07-02 M | Edmonton | AFib on warfarin. INR 2.4→3.1→**5.1** (latest within 30 days of DEMO_TODAY). LIS rows blank hc_num. Pharmacy lists "Dan". | CRITICAL INR 5.1 |
| MPI-0003 | Priya Sharma | 1985-01-22 F | Red Deer | Penicillin allergy (severe, anaphylaxis) in BOTH EHR and RX. Active amoxicillin (walk-in). Normal labs. | CRITICAL allergy–med conflict |
| MPI-0004 | Luc Tremblay | 1954-11-30 M | Lethbridge | COPD. CT Chest 2026-04-01 "6 mm nodule, follow-up CT in 6 months", followup_due 2026.10.01, no later CT. | WARNING overdue imaging (scheduling) |
| MPI-0005 | Aiyana Cardinal | 1991-05-09 F | Fort McMurray | T1DM. Glucose 8.1, 12.4, **2.2** (latest). A1C 8.9→8.1→7.4. Insulin. | CRITICAL glucose 2.2 |
| MPI-0006 | Sven Nilsson | 1966-02-17 M | Medicine Hat | T2DM on metformin; last A1C 2026-03-10 (>180 days). Two EHR regs EHR-100611 & EHR-200877, same PHN different formats. | WARNING overdue A1C (scheduling) |
| MPI-0007 | Grace MacLeod | 1946-08-05 F | Canmore | Anemia Hgb 102→88→**68**. Naproxen active. Latex allergy. | CRITICAL Hgb 68 |
| MPI-0008 | Mateo Alvarez | 1997-12-12 M | Calgary | Healthy control. Normal CBC, glucose, sodium. One encounter. | none |

Ensure NO other alerts fire (e.g. Chen on ramipril must have recent K; Alvarez labs normal; no NSAID/latex conflicts unless intended — MacLeod naproxen vs latex = no conflict). Unmatched LIS: `pt_name:'SMITH, JORDAN', birth:'01/01/1980', hc_num:''`, one glucose. Each patient: 2–4 encounters (2025–2026), 2–3 lab tests × 3–6 points, 1–4 meds, 0–2 allergies, 0–2 imaging. 555 phone numbers. All fictional.

## 5. Roles & permissions
USERS (password `demo`, labelled DEMO): dr.singh — Dr. Anika Singh — physician; rn.okafor — Chidi Okafor, RN — nurse; sched.morin — Julie Morin — scheduler (Scheduler / Care Coordinator); admin.lee — Kevin Lee — admin (Privacy & Systems Admin).

| Permission | Phys | Nurse | Sched | Admin |
|---|---|---|---|---|
| patient.search | ✓ | ✓ | ✓ | ✓ |
| patient.demographics | ✓ | ✓ | ✓ | ✓ |
| encounters.list | ✓ | ✓ | ✓ | – |
| encounters.notes | ✓ | ✓ | – | – |
| labs.view | ✓ | ✓ | – | – |
| meds.view | ✓ | ✓ | – | – |
| allergies.view | ✓ | ✓ | ✓ | – |
| problems.view | ✓ | ✓ | – | – |
| imaging.list | ✓ | ✓ | ✓ | – |
| imaging.report | ✓ | ✓ | – | – |
| alerts.clinical | ✓ | ✓ | – | – |
| alerts.scheduling | ✓ | ✓ | ✓ | – |
| audit.own | ✓ | ✓ | ✓ | ✓ |
| audit.all | – | – | – | ✓ |
| integration.view | – | – | – | ✓ |

Enforcement: restricted data NEVER enters the DOM (check `can()` before building HTML; no CSS hiding). Restricted tab/section → locked placeholder "🔒 Restricted — your role (Scheduler) does not have access to Lab results." + `ACCESS_DENIED` audit once per tab activation. Restricted tabs still listed with lock icon, aria-label "Labs (restricted)". Raw-vs-normalized JSON explorer is admin-only (it is an integration tool) — acceptable that admin sees raw there; note it on page.

## 6. Screens & routing (hash)
| Hash | View | Guard |
|---|---|---|
| #/login | Login | → #/patients if logged in |
| #/patients | Search & list | patient.search |
| #/patient/:id/:tab | Profile; tab ∈ summary, labs, meds, encounters, imaging, alerts, sources | demographics + per-tab |
| #/alerts | Worklist | alerts.clinical or alerts.scheduling else locked |
| #/audit | Audit | audit.own |
| #/integration | Integration/MPI | integration.view else locked + ACCESS_DENIED |
Logged out → #/login. Unknown → #/patients. Unknown patient → "Patient not found".

**Shell:** DEMO banner; header wordmark "PrairieCare" + "Unified Patient Dashboard", role chip, user name, alert bell button with open visible count (red if any critical) → #/alerts, Log out. Sidebar `<nav aria-label="Main">`: Patients, Alerts (count), Audit log ("My activity" for non-admins), Data integration (admin only, omitted otherwise). `aria-current="page"`. <900px → horizontal nav.

**Login:** centred card, "Demo environment — simulated login, not real authentication.", Username/Password/Sign in, error region role=alert "Invalid username or password.", Demo accounts grid of 4 buttons (name, role, one-line what they can see) — click fills fields & focuses Sign in (no auto login). LOGIN / LOGIN_FAILED (user = typed username, role '-'). Remember last username (try/catch). Idle 15 min → logout 'Session timeout' (setInterval 30s).

**Patients:** `type=search` labelled "Search patients", placeholder "Name, PHN, MPI ID, source ID (MRN/Lab/Rx/PACS) or DOB YYYY-MM-DD". Live filter; re-render only `#patient-results` + count (keep focus/caret). SEARCH audit debounced 600 ms, only if trimmed ≥2 chars and ≠ last logged; detail `query="..." results=N`. Matching: case/accent-insensitive; all tokens in given+middle+family, OR digits-only query within PHN, OR query contained in MPI id or any links[].sourceId (case-insens), OR equals DOB. Columns: Patient (link `#/patient/MPI-0001/summary`), DOB (age), Sex, PHN (fmt 98765-4321), Linked sources (badges), Open alerts (pills, role-visible only), Last encounter. Sorted by family. Whole row clickable (Enter on row too). Empty: "No patients match '…'". Count aria-live.

**Profile:** header card (name, age, sex, DOB, PHN, phone, address, MPI ID, source-ID badges `[EHR] EHR-100234`). Critical banner role=alert if open critical visible alerts: "⚠ N critical alerts: …" + Review → alerts tab. Tabs role=tablist / role=tab / aria-selected / aria-controls, Left/Right arrows, role=tabpanel: Summary · Labs · Meds & Allergies · Encounters · Imaging · Alerts · Sources.
- Summary grid (auto-fit minmax(280px,1fr)): Allergies (chips, severe red, source badges), Active problems, Active meds (⚠ on conflicts), Latest labs tiles (name, latest value+unit, flag pill, trend arrow, 120×32 sparkline, badge), Recent encounters (3), Imaging & follow-ups (overdue amber). Each respects perms (compact locked card).
- Labs: §8.
- Meds & Allergies: allergy table (Substance, Class, Reaction, Severity, Source(s)); active meds table (Drug, Dose, Route, Frequency, Start, Prescriber, Source), conflict row `row-conflict` + "⚠ Conflicts with documented allergy: Penicillin (severe)"; discontinued in `<details>`. Scheduler: allergies visible, meds locked.
- Encounters: desc table; Note column only with encounters.notes else note "Clinical notes restricted for your role".
- Imaging: Date, Modality, Body part, Status, Follow-up due ("Overdue by N days" amber). Impression only with imaging.report.
- Alerts: same cards filtered to patient.
- Sources: MPI link table (System, Source ID, Match method, Score), duplicates merged, short matching-rules explanation. All roles.

**Alerts worklist:** filters Severity (All/Critical/Warning), Status (Open/Acknowledged/All; default Open), Category (role-visible only). Card: pill text CRITICAL/WARNING, title, detail, patient link, source badge, data date, Acknowledge. Acked: greyed "Acknowledged by Dr. Anika Singh (Physician) · 2026-11-26 14:03 · note: '…'". Sort open first, critical first, newest first.

**Audit:** table newest first: Timestamp (local YYYY-MM-DD HH:mm:ss), User, Role, Action pill, Patient (name + MPI or —), Detail. Admin: filters (User select, Action select, Patient text, free text) + Export CSV (Blob, `prairiecare-audit-YYYYMMDD.csv`, logs EXPORT_AUDIT). Non-admin: "My activity", only own entries, note "Full audit log is available to Privacy/Admin role." VIEW_AUDIT on open. Caption "Append-only, in-memory for this demo session".

**Integration (admin):** 1) pipeline boxes/arrows: Source systems → Normalization (HL7/FHIR mapping) → MPI & dedup → Unified record → RBAC API + audit → Dashboard. 2) stats table per system. 3) duplicates merged + MRNs. 4) unmatched/needs-review queue. 5) Raw vs normalized explorer (patient select; `<pre>` raw records per source, escaped; unified JSON with clinical arrays truncated to 3). Logs VIEW_INTEGRATION.

## 7. Alerts
`Alert = {id, ruleId, patientId, severity:'critical'|'warning', category:'clinical'|'scheduling', title, detail, source, dataDate}`; id `${ruleId}:${patientId}:${key}`. Computed once after buildMPI into `ALERTS` + `patient.alerts`.
| Rule | Logic | Sev/cat |
|---|---|---|
| CRIT_LAB | latest result per code beyond critLow/critHigh | critical/clinical — "Critical potassium: 6.4 mmol/L (ref 3.5–5.0, critical >6.0)" |
| ALLERGY_MED | active med class == allergy class | critical/clinical — "Allergy conflict: Amoxicillin prescribed; documented Penicillin allergy (severe – anaphylaxis)" |
| OVERDUE_IMAGING | followupDue < DEMO_TODAY and no later same modality+bodyPart study | warning/scheduling — "Overdue follow-up: CT Chest due 2026-10-01 (50 days overdue)" |
| OVERDUE_MONITORING | active drug in MONITORING_RULES and last lab missing or older than maxDays | warning/scheduling — "Monitoring overdue: HbA1c not done in N days (on metformin; due every 180 days)" |
`computeFlag`: HH > critHigh, LL < critLow, H > refHigh, L < refLow, else N.
Visibility: clinical needs alerts.clinical, scheduling needs alerts.scheduling (admin sees none; worklist locked). Header count & list column use same filter.
Ack: inline form in card (textarea maxlength 200 "Note (optional)", Confirm/Cancel; no prompt()). Confirm → `STATE.acks[id]={by,name,role,at,note}`, audit ALERT_ACK (patient, detail "<title> | note: …"), announce "Alert acknowledged", re-render (counts update). `ackAlert` re-checks can(). Acked stays, leaves open counts & banner. Memory only.

## 8. Lab chart `renderLabChart(points, cat)` → SVG string
- Labs tab: test selector buttons (aria-pressed; name, latest value, flag); default = first test with abnormal latest, else first. Then chart card, results table for selected test (Date/time, Value, Unit, Ref range, Flag, Accession, Source), then "All results" `<details>`. Changing test re-renders chart card only, NO audit.
- viewBox 0 0 640 260, width 100%, margins {t:20,r:20,b:40,l:52}.
- X time scale (Date.parse); single point centred; ≤6 tick labels `fmtShort` ("Oct 2 '26"), 11px.
- Y domain: min/max of values, refLow, refHigh, plus crit limits when non-null and within 1.5× value span; pad 10%; ~5 nice ticks; grid #e5e7eb; rotated unit label.
- Ref band rect refLow–refHigh fill #e7f5ec, label "Ref 3.5–5.0" 10px #166534.
- Critical lines dashed "4 3" #b91c1c with right-aligned label "Critical >6.0".
- Polyline #1f5fbf width 2.
- Points: N r4 #1f5fbf; H/L r5 #d97706 white stroke 1.5, "H"/"L" label above; HH/LL r6.5 #b91c1c white stroke 2, bold red "H!!"/"L!!". `<title>` tooltip "2026-10-02 08:30 · Potassium 6.4 mmol/L · Critical high · Source: LAB (ACC-…)". Latest value text beside point, kept inside plot.
- `<svg role="img" aria-labelledby>` with `<title>` + `<desc>` (count, date range, latest, trend). Unique ids.
- HTML legend: Normal, Abnormal (H/L), Critical, Reference range, Critical limit.
- `trendOf`: last two values, change > 5% of ref span → ↑/↓ else →; header "Latest 6.4 mmol/L ↑ Rising".
- `renderSparkline(points,cat,w=120,h=32)`: polyline + ref band, last point coloured by flag, aria-hidden.

## 9. Audit
`AuditEntry = {seq, ts, user, userName, role, action, patientId, patientName, detail}`; push only via `audit(action,{patient,detail})`, `Object.freeze`, no edit/delete. Actions: LOGIN, LOGIN_FAILED, LOGOUT ('User logout'|'Session timeout'), SEARCH, VIEW_PATIENT (on opening a patient from outside its profile, not on tab switch), VIEW_SECTION (each tab activation, incl. Summary on first open), ACCESS_DENIED, ALERT_ACK, VIEW_ALERTS, VIEW_AUDIT, VIEW_INTEGRATION, EXPORT_AUDIT. Guard `STATE.lastViewKey = patientId+'/'+tab` so re-renders don't re-log. Seed 3–5 historical entries earlier that day, detail tagged "(seeded demo history)".

## 10. Functions
Utilities: esc, parseISODate, parseDMY, parseMDY, parseDotted, parseCompactDateTime, normPHN, normName, splitLisName, splitGivenFirst, normSex(v, system), fmtDate ("2 Oct 2026"), fmtDateTime, fmtShort, fmtPHN, ageOn, daysBetween, debounce, srcBadge, flagPill, sevPill, announce.
Normalization: mapEHR, mapLIS(rows) (group by lab_pid), mapRX, mapPACS(rows) (group by pacs_id), normalizeLab, lookupLabCat, computeFlag.
MPI: matchScore, findMatch, createPatientFromEHR, mergeFragment, buildMPI (then computeAllAlerts).
Alerts: computeAlerts, computeAllAlerts, isAcked, visibleAlerts, openVisibleAlerts(pid?), ackAlert(id, note), medConflicts(p).
Auth: login, logout(reason), can(perm), roleLabel, touchActivity, checkTimeout.
Audit: audit, auditRowsForCurrentUser(filters), exportAuditCSV(rows).
Charts: renderLabChart, renderSparkline, niceTicks, trendOf.
Views: viewLogin, viewShell, viewPatients, patientRows, viewPatient, profileHeader, alertBanner, tabBar, tabSummary, tabLabs, labChartCard, tabMeds, tabEncounters, tabImaging, tabAlerts, tabSources, alertCard, viewAlerts, viewAudit, viewIntegration, locked, notFound.
Router/events: navigate, parseRoute, route (guards + audit + render), render (no audit), onClick (fill-demo, logout, open-patient, select-test, ack-open, ack-confirm, ack-cancel, export-audit, goto), onInput, onSubmit, onKeydown, boot.
STATE `{user:null, acks:{}, audit:[], seq:0, search:'', lastLoggedSearch:'', selectedTest:{}, lastViewKey:'', lastActivity:Date.now(), alertFilters:{sev:'all',status:'open',cat:'all'}, auditFilters:{user:'',action:'',patient:'',text:''}, ackOpenId:null, integrationPid:'MPI-0001'}`. Clear lastViewKey on logout and when leaving a profile.

## 11. Visual / a11y
Tokens: --bg #f5f7fa; --surface #fff; --text #1f2937; --muted #5b6472; --border #dde3ea; --primary #1f5fbf; --critical #b91c1c; --critical-bg #fdecec; --warning #b45309; --warning-bg #fff4e0; --ok #15803d; --ok-bg #e7f5ec; --radius 10px; soft shadow. Font system-ui stack 15px.
Badges: EHR #e0ecff/#1e40af, LAB #efe7ff/#5b21b6, RX #dff5f2/#0f766e, IMG #eceff3/#334155.
`:focus-visible` 3px #2563eb outline offset 2. Skip link; `<main id="main" tabindex="-1">`, focus main after route change (not on search re-render). `<th scope="col">`, labels for all inputs, DEMO banner always visible. <900 sidebar→top nav; <600 tables in `.table-wrap{overflow-x:auto}`, one-column grid. Light only; 150ms transitions off under reduced motion.

## 12. Build order
Skeleton/CSS/utils → raw data + mappers → buildMPI (verify 8 patients, Whitehorse Name+DOB link, Nilsson merged dup, 1 unmatched) → alerts (verify §4 exactly 7) → auth/RBAC/audit/router/shell/login → patients search → profile/tabs/chart → worklist/ack → audit view/CSV → integration → a11y/responsive pass, no console errors.

## 13. Acceptance checklist
General: 1 single index.html, no network requests, no console errors. 2 no external link/script/@import/fonts/fetch. 3 DEMO banner on every screen. 4 reload resets acks & audit.
Login (6): 5 logged-out hash → login. 6 demo buttons fill fields; `demo` works for all 4. 7 wrong password → message + LOGIN_FAILED. 8 header name+role; logout → login + LOGOUT. 9 Scheduler: labs & meds locked, NO lab values or drug names in DOM (no "6.4", no "Amoxicillin"), no notes/impressions; allergies, encounter dates, imaging follow-ups visible; Alerts only Tremblay imaging & Nilsson A1C. 10 Nurse/physician see all. 11 Admin: demographics + Sources only, clinical tabs locked, alerts locked, integration + full audit present. 12 Non-admin no integration nav; direct #/integration locked + ACCESS_DENIED.
Search (1): 13 empty → 8. 14 "chen", "margaret chen", "CHEN MARG" → MPI-0001. 15 "987654321"/"98765-4321" → Chen. 16 Whitehorse LB- id, "EHR-200877" → right patient; "1985-01-22" → Sharma. 17 nonsense → empty state, count announced. 18 one SEARCH per settled query.
Summary/integration (2): 19 header + MPI + source IDs; every clinical item has badge. 20 Whitehorse LAB link Name+DOB score ≥80; Nilsson two EHR MRNs, one merged dup. 21 Sharma penicillin allergy once with EHR+RX badges. 22 Admin integration: per-system counts, duplicates merged = 1, one unmatched (SMITH, JORDAN), raw vs normalized with dates visibly normalized.
Labs (3): 23 Chen Labs defaults Potassium; green band 3.5–5.0, dashed red 6.0, 4 points, red "H!!" on 6.4. 24 tooltip. 25 Creatinine redraw with orange H. 26 results table; SVG role=img + title/desc. 27 Summary tiles value/flag/arrow/sparkline; chart OK at 375px.
Meds (4): 28 Sharma amoxicillin conflict row; allergy severe. 29 discontinued collapsed.
Alerts (5): 30 open alerts exactly the 7 in §4; Alvarez none. 31 physician bell 7; list pills; red banners. 32 ack with note → greyed, who/role/time/note, counts decrement, banner updates, ALERT_ACK. 33 scheduler acks scheduling only. 34 filters work.
Audit (7): 35 sequence physician login→search chen→open Chen→Labs→ack K→logout; admin sees LOGIN, SEARCH, VIEW_PATIENT, VIEW_SECTION(Summary), VIEW_SECTION(Labs), ALERT_ACK, LOGOUT. 36 no duplicate VIEW_SECTION on test switch/ack. 37 scheduler Labs → ACCESS_DENIED. 38 non-admin own only; admin filters. 39 CSV export + EXPORT_AUDIT; no edit/delete.
A11y/UI: 40 keyboard operable, skip link. 41 not colour-only; labels; AA contrast. 42 1440/900/375 no page h-scroll. 43 idle timeout logs 'Session timeout'.
