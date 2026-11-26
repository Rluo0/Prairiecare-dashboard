# PrairieCare POC: verification against PLAN section 13

Verifier: Opus (independent of the coder). Date: 2026-11-26.

**Method.** I drove the real UI in headless Google Chrome (`/usr/bin/google-chrome`) through Playwright and loaded `index.html` from `file://`. The test scripts are in `/tmp/pctest/` (`t.js` = 47 checks, `e.js` = keyboard flows, `s.js` = chart screenshots). The tests log in with each role, type into search, open profiles, switch tabs with the arrow keys, acknowledge alerts through the inline form, apply alert and audit filters, download the CSV, resize to 1440/900/375, simulate idle timeout and reload. They also capture console errors, page errors and every non-`file:` network request. Final run: 47/47 checks pass, with no console errors and no network requests.

**Results:** 36 PASS · 7 FIXED · 0 FAIL · 0 NOT-TESTABLE-HERE. The caveats are listed at the end.

| # | Item | Status | Note |
|---|---|---|---|
| 1 | Single file, no network, no console errors | FIXED | Normal flows were clean (0 errors, 0 requests). A malformed URL (`#/patient/%E0%A4%A/...`) threw an uncaught URIError, and `#/patient/constructor/...` threw a TypeError through a prototype lookup. Both now show "Patient not found". |
| 2 | No external link/script/@import/fonts/fetch | PASS | grep found none. The only URL is the SVG `xmlns`. |
| 3 | DEMO banner on every screen | PASS | Sticky banner sits outside `#app`. Checked on login, patient, audit and integration screens. |
| 4 | Reload resets acks & audit | PASS | After reload: 0 acks, 4 seeded audit entries, logged out. |
| 5 | Logged-out hash → login | PASS | `#/patients` redirects to `#/login`. |
| 6 | Demo buttons fill fields; `demo` works ×4 | PASS | Each button fills both fields and focuses Sign in without logging in. All 4 accounts log in. |
| 7 | Wrong password → message + LOGIN_FAILED | PASS | `role=alert` text "Invalid username or password." and `LOGIN_FAILED` with the typed username and role `-`. |
| 8 | Header name+role; logout → login + LOGOUT | PASS | "Dr. Anika Singh" and "Physician" appear in the header. Logout goes to `#/login` and logs `LOGOUT` "User logout". |
| 9 | Scheduler: no lab values/drug names/notes/impressions in DOM | FIXED | Searched the `#app` HTML across all 8 patients × 7 tabs, the patient list and the worklist. The Nilsson scheduling alert title contained "on metformin", which leaked to the scheduler's DOM and into ALERT_ACK audit text. That context now renders only with `meds.view`. Now: no drug names, notes, impressions, problems or "6.4". Allergies, encounter dates and imaging follow-up ("Overdue by 50 days") are visible. Worklist = Tremblay CT and Nilsson HbA1c only. |
| 10 | Nurse/physician see all | PASS | Nurse sees labs, values and notes, with no locked placeholders. |
| 11 | Admin: demographics + Sources only, clinical locked, alerts locked, integration + full audit | PASS | Summary cards are all locked, Labs/Meds/Encounters/Imaging/Alerts tabs are locked, Sources shows match methods, the worklist is locked, and the "Data integration" nav item is present. |
| 12 | Non-admin: no integration nav; direct URL locked + ACCESS_DENIED | PASS | Scheduler: no nav item. `#/integration` shows the locked placeholder and logs exactly 1 ACCESS_DENIED. |
| 13 | Empty search → 8 | PASS | |
| 14 | "chen", "margaret chen", "CHEN MARG" → MPI-0001 | PASS | Typing keeps focus and the caret in the input. |
| 15 | PHN plain/formatted → Chen | PASS | |
| 16 | LB- id, EHR-200877, DOB → right patient | PASS | LB-60412 → Whitehorse, EHR-200877 → Nilsson, 1985-01-22 → Sharma. |
| 17 | Nonsense → empty state, count announced | FIXED | Shows "No patients match ‘zzqx’." and `#result-count` (aria-live) reads "0 patients found". Every keystroke was also announced a second time through `#live`; I removed the duplicate. |
| 18 | One SEARCH per settled query | PASS | Debounced at 600 ms. Exactly one `query="chen" results=1`; adding a trailing space does not re-log. |
| 19 | Header + MPI + source IDs; every clinical item badged | PASS | All Chen source IDs appear in the header. Every summary li, chip and tile has a source badge. |
| 20 | Whitehorse LAB Name+DOB ≥80; Nilsson 2 MRNs, 1 merged | PASS | LAB LB-60412 Name+DOB score 100 (RX "Dan" scores 93). EHR-200877 merged as a duplicate registration. |
| 21 | Sharma penicillin once, EHR+RX badges | PASS | One chip, "(severe)", with both badges. |
| 22 | Admin integration: counts, dup = 1, 1 unmatched, raw vs normalized | PASS | SMITH, JORDAN is the only unmatched record. The explorer shows `"birth": "02/07/1971"` next to `"dob": "1971-07-02"` and `20260901 0900` next to `2026-09-01T09:00`. |
| 23 | Chen Labs defaults K; band, dashed 6.0, 4 pts, "H!!" | FIXED | All required elements are present. Two legibility defects found in screenshots: the right-aligned "Critical >6.0" label overlapped the "6.4" latest-value label, and the last x-tick label was clipped at the SVG edge. Critical labels now sit at the left end of the line and the end ticks are anchored inside the plot. The 2.8 critical-low line also draws, which is correct per the §8 1.5× span rule. |
| 24 | Point tooltip | PASS | Exactly `2026-10-02 08:30 · Potassium 6.4 mmol/L · Critical high · Source: LAB (ACC-LB-55821-POT-4)`. |
| 25 | Creatinine redraw, orange H | PASS | 3 orange points with "H". Only the chart card re-renders, focus stays on the button and nothing is audited. |
| 26 | Results table; SVG role=img + title/desc | PASS | 4 rows. `aria-labelledby` points to the title and desc. |
| 27 | Summary tiles; chart at 375 | PASS | 3 tiles, each with value, flag pill, arrow and sparkline. The chart is 313 px wide at 375 with no overflow. |
| 28 | Sharma amoxicillin conflict row; severe | PASS | `tr.row-conflict` "⚠ Conflicts with documented allergy: Penicillin (severe)". |
| 29 | Discontinued collapsed | PASS | `<details>` is closed and contains Ibuprofen. |
| 30 | Exactly the 7 §4 alerts; Alvarez none | PASS | |
| 31 | Physician bell 7, pills, red banners | PASS | The bell count is red. |
| 32 | Ack with note → greyed, who/role/time/note, counts, banner, ALERT_ACK | PASS | Bell goes 7→6, the banner disappears, the note is HTML-escaped and the audit detail is "<title> \| note: …". |
| 33 | Scheduler acks scheduling only | FIXED | `ackAlert()` refuses clinical IDs and only scheduling cards have buttons. Alert and audit filters persisted across logout, so a physician who left Category=Clinical gave the next user (scheduler) an empty worklist with "All" shown in the select. Filters and selected test are now reset on logout. |
| 34 | Filters work | PASS | All=7, Warning=2, Scheduling=2, Acknowledged=1. |
| 35 | Physician sequence visible to admin | PASS | LOGIN → SEARCH → VIEW_PATIENT → VIEW_SECTION(Summary) → VIEW_SECTION(Labs) → … ALERT_ACK → … LOGOUT, all in order. |
| 36 | No dup VIEW_SECTION on test switch/ack | PASS | Test switch: 0 new entries. Ack re-render: 0 new entries. |
| 37 | Scheduler Labs → ACCESS_DENIED | PASS | Shows "Restricted — your role (Scheduler) does not have access to Lab results.", with the tab aria-label "Labs (restricted)". |
| 38 | Non-admin own only; admin filters | PASS | Scheduler sees only own rows and the note. Admin user, action, patient and text filters all work, and focus stays in the text filter. |
| 39 | CSV + EXPORT_AUDIT; no edit/delete | PASS | `prairiecare-audit-20261126.csv`, 125 lines, quoted fields. EXPORT_AUDIT is logged. Entries are frozen and there is no edit or delete UI. |
| 40 | Keyboard operable, skip link | FIXED | Three defects. (a) The skip link `href="#main"` went through the hash router and navigated to `#/patients`; it now focuses `<main>` in place. (b) Tabbing out of the search box fired `change`, which re-rendered the results and dropped focus to `<body>`; `change` is now handled only for `<select>`. (c) Confirm, Cancel and Esc on the ack form dropped focus to `<body>`; focus now returns to the card or its Acknowledge button, or to `<main>` if the card was filtered out. Verified: keyboard login, Tab to a row then Enter opens the profile, ←/→ tabs with wrap-around keep focus on the selected tab, and the ack form works by keyboard. |
| 41 | Not colour-only; labels; AA contrast | FIXED | Flags and severities carry text (H, H!!, CRITICAL, "Overdue by N days"). Every input, select and textarea has a label. Contrast check: `.pill.ok` was 4.46:1, now `#166534` (≈6.3:1). `.alert-card.acked{opacity:.7}` dropped muted text to about 3:1; I removed the opacity, and acked cards are still distinguished by grey background, grey border and the "Acknowledged by" line. Other checked pairs are 4.6:1 or better. |
| 42 | 1440/900/375 no page h-scroll | PASS | `scrollWidth − clientWidth = 0` on patients, alerts, audit, integration, summary, labs, meds, encounters and sources, at all 3 widths. Wide tables scroll inside `.table-wrap`. |
| 43 | Idle timeout logs 'Session timeout' | PASS | Simulated by setting `lastActivity` 16 min back and running `checkTimeout()`. Logs `LOGOUT` "Session timeout", goes to `#/login` and shows the inactivity message. |

## Fixes made to index.html
1. **RBAC leak:** `OVERDUE_MONITORING` titles no longer include the drug name. The drug context now lives in `alert.medContext` and renders in the card only when `can('meds.view')`. This also keeps the drug out of the ALERT_ACK audit detail. It deliberately departs from the example title in PLAN §7, because §13 item 9 takes precedence.
2. **Session bleed:** `logout()` resets `alertFilters`, `auditFilters` and `selectedTest`.
3. **Skip link:** a click handler calls `preventDefault()` and then `focusMain()`.
4. **Focus loss on blur:** `onInput` ignores `change` events from non-`<select>` elements.
5. **Ack focus restore:** new `focusAlert(id, toButton)` runs after confirm, cancel and Esc. Alert cards get `tabindex="-1"` and `data-alert-id`.
6. **Route robustness:** new `getPatient()` with an own-property check, and `decodeURIComponent` wrapped in try/catch.
7. **Double live announcement** in search removed (the `aria-live` on `#result-count` stays).
8. **Contrast:** `.pill.ok` text colour changed and opacity removed from `.alert-card.acked`.
9. **Chart labels:** critical-limit labels moved to the left end of the line (the plan said right-aligned; changed because they collided with the latest value), and the first and last x-ticks are anchored inside the plot.

## Reviewed, no change needed
- Every interpolation of user-supplied text is escaped. Typed username → audit, search query → empty state, ack note → card, audit filters → inputs. XSS payloads in the login username and the search did not execute. Unescaped interpolations are internal values only (IDs, numbers, formatted dates).
- Restricted data is never built into the HTML: each section checks `can()` before building it, and nothing is hidden with CSS.
- The `lastViewKey` dedup works. `VIEW_PATIENT` fires only when you arrive from outside the profile, and re-renders (test switch, ack, filters) never write to the audit log.

## Worth a manual check in a real browser
- **Screen reader** (NVDA or VoiceOver): confirm the result-count live region, the "Alert acknowledged" announcement and how the tablist is read. Only the DOM and ARIA attributes were verified here.
- **Chart at 375 px:** it fits without overflow, but the SVG text scales down to about 6 px, so look at it on a phone.
- **Real 15-minute idle:** only simulated here. Also note the timer counts mouse movement over the whole document, but key and click activity only inside `#app`.
- **Other browsers:** tested only in Chromium. Firefox and Safari, especially focus after `innerHTML` swaps, are untested.
- **Minor, not changed:** a "COPD" problem label is visible to schedulers via the encounter reason "COPD review", which `encounters.list` allows. The admin audit view shows clinical alert titles (for example "Critical potassium: 6.4") inside ALERT_ACK details, as PLAN §7/§9 specifies. Decide whether that is acceptable for the Privacy role.
