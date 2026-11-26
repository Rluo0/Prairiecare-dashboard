# PrairieCare — Unified Patient Dashboard (POC)

A proof-of-concept centralized healthcare patient dashboard. It brings fragmented patient data (EHR, lab, imaging, pharmacy) into one unified patient profile.

> **Demo only.** All data is fictional. Login is simulated, so this is not real authentication. Do not use it with real patient data.

## Priority features
1. **Patient search**: by name, PHN, MPI ID, source-system ID or date of birth.
2. **Unified patient summary**: simulated source systems are normalized and matched through a master patient index (MPI), with deduplication and source badges on every item.
3. **Lab results with trends**: SVG trend charts with reference ranges, critical limits and abnormal flags.
4. **Medication and allergy list**: active and discontinued meds, plus allergy–drug conflict flagging.
5. **Critical alerts**: critical labs, allergy conflicts and overdue follow-ups, in a worklist where staff acknowledge each alert with a note.
6. **Role-based login**: Physician, Nurse, Scheduler and Admin. Restricted data is never rendered for roles without access.
7. **Audit log**: an append-only record of logins, searches, views, access denials and acknowledgements, with filters and CSV export for admins.

## Run locally
It is a single static file with no dependencies or build step.

```bash
cd prairiecare-poc
python3 -m http.server 8000     # or: python -m http.server 8000 on Windows
```
On Windows you can instead double-click `start-localhost.bat`, which starts the server and opens the page.

Then open <http://localhost:8000>.

You can also double-click `index.html` to open it directly.

## Demo accounts (password: `demo`)
| Username | Role |
|---|---|
| dr.singh | Physician |
| rn.okafor | Nurse |
| sched.morin | Scheduler / Care Coordinator |
| admin.lee | Privacy & Systems Admin |

## Project files
- `index.html`: the app (inline CSS and vanilla JS)
- `PLAN.md`: architecture and implementation plan
- `BUILD_NOTES.md`: build notes and self-test results
- `VERIFICATION.md`: results against the 43-item acceptance checklist
- `diagram/`: diagram mapping the problems to the features that solve them
