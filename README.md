# NC Inspection Camera Audit

Form for auditing NC state inspections from the store cameras. Live at
https://cisait.github.io/nc-inspection-audit/

- 10 checks, each worth the same. The page shows the score as you go.
- On submit, the audit is emailed to the store inbox and its district manager, with Robert and Tripp copied.
- Open the page with `?test=1` to send a test that only goes to it@cisalubes.com.

## Where things live

- **Page:** `index.html` in this repo (GitHub Pages).
- **Backend:** the `NCInspectionAudit.gs` file inside the **JL Supply Orders** Apps Script project on
  cisalubes@gmail.com. The page posts `{ action: "ncAudit", ... }` to that project's web app (same URL as the
  supply order page), and `doPost` routes it to `ncAuditSubmit_()`.

## Changing stores, DMs, recipients or questions

1. Edit `NC_AUDIT` in `NCInspectionAudit.gs`, then Deploy > Manage deployments > edit (pencil) >
   Version: New version > Deploy.
2. If you changed the stores or the questions, update the `STORES` / `QUESTIONS` lists in `index.html` to match.
