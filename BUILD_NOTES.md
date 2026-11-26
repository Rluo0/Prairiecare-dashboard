# PrairieCare POC build notes

## What was built
`/home/claude/prairiecare-poc/index.html` (about 1,040 lines, long lines): one self-contained file with inline CSS and one inline vanilla-JS script. It has no external resources and makes no network calls. It follows PLAN.md sections 0-11:
- Fictional raw EHR, LIS, RX and PACS data in deliberately different formats, plus normalizers and an MPI (PHN exact, then Name+DOB scoring).
- Alert engine with 4 rules and ack-with-note.
- Simulated RBAC login for 4 roles, an append-only frozen audit log with CSV export, and 15-minute idle timeout.
- Hash router and views: login, patient search, profile with 7 tabs, alerts worklist, audit, admin integration/MPI explorer.
- SVG lab chart and sparklines.
- Restricted data is never emitted into the DOM.

## Deviations / judgement calls
- `if (typeof document === 'undefined')` at the end exposes a `globalThis.__PC` test hook instead of booting the UI. It is not used in browsers.
- Lab y-axis tick labels use the step's decimals. The domain pulls in critical limits within 1.5x the value span, so the Chen potassium axis starts near 2.
- The scheduling alert title for Nilsson includes "on metformin", exactly as PLAN section 7 specifies. The scheduler therefore sees that one drug name inside that alert's title only.
- Unit conversion: Alvarez glucose is sent as mg/dL in the LIS and converted to mmol/L (/18.016) during normalization.
- The tab arrow-key handler re-focuses the selected tab after the route re-renders.
- Not browser-tested (no browser or jsdom here): event wiring and focus behaviour were reviewed by reading only.

## Self-test (node v22, script extracted and run in `vm` with the data layer and view functions)
- `node --check` on the extracted script: OK.
- 8 patients: PASS.
- Whitehorse LAB link is Name+DOB, score 100 (RX link Name+DOB, score 93 for "Dan"): PASS.
- Nilsson has EHR-100611 plus merged duplicate EHR-200877 ("PHN exact (duplicate EHR registration merged)"), duplicatesMerged = 1: PASS.
- Exactly 1 UNMATCHED (SMITH, JORDAN, "No match"): PASS.
- Exactly the 7 alerts from PLAN section 4: PASS. Alvarez has none.
- Physician sees 7 open alerts; an ack drops it to 6. Scheduler sees 2 (Tremblay imaging, Nilsson A1C). Admin sees 0 and locked views: PASS.
- Scheduler DOM across all patients and tabs contains no "6.4", "Amoxicillin", impressions, notes, drug names or lab names (the only drug name is "metformin" in the Nilsson scheduling alert title): PASS.
- Search: "chen", "margaret chen", "CHEN MARG", "987654321", "98765-4321" give Chen. "LB-60412" gives Whitehorse, "EHR-200877" gives Nilsson, "1985-01-22" gives Sharma. Empty query gives 8 and nonsense gives 0: PASS.
- Sharma penicillin allergy appears once with EHR+RX sources: PASS.
- Chen potassium chart contains "H!!" and the Sharma amoxicillin row has class `row-conflict`: PASS.
- grep for `<link`, `src="http`, `@import`, `fetch(`: none found.
