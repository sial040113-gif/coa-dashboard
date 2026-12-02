# COA Technical Support — Operations Dashboard

A self-contained, interactive dashboard for the Central Operating Area (COA) Technical
Support Department. One file, `index.html`, no server or installation required — open it
in any modern browser (double-click, or host it on any web server / SharePoint / intranet).

## Monitoring modules
1. Out-of-Service Equipment (aging, priority, category)
2. Overdue Planned Outages (auto "days overdue" from planned completion)
3. Projects Status & Progress (progress bars, On Track / At Risk / Delayed)
4. Technical Support Site Visit Reports (findings, recommendations, follow-up due)
5. DAWG Recommendations (owner, target date, overdue tracking)
6. Inspection & Audit Recommendations (risk rating, action due date)

## Features
- **Overview page** — KPI cards, open items by area, donut + bar charts, longest-OOS equipment.
- **Weekly updates** — every record has a 🗓️ button to log dated weekly progress notes;
  optionally update the record status at the same time. Full history is kept per record.
- **Weekly snapshots** — "Save Weekly Snapshot" records the open-item counts each week;
  the Weekly Report page shows a week-on-week trend chart and snapshot history.
- **Search, filter (status / area / overdue), column sorting** on every module.
- **Add / edit / delete** records with validated forms.
- **CSV export** per module (includes weekly update history).
- **JSON backup / restore** for sharing data between users or machines.
- **Print / PDF management report** — one-click formatted weekly report of all areas.
- **Dark / light theme**, responsive layout, data saved automatically in the browser.

## Usage
1. Open `index.html` in a browser.
2. Click **Load Sample Data** to explore, then **Reset All Data** to start fresh.
3. Use **Backup (JSON)** regularly to safeguard records, and to move data to another PC.
4. Each week: log 🗓️ updates on records, then click **Save Weekly Snapshot** and
   **Print Report** for management.

Note: data is stored in the browser's localStorage on the machine where it is used.
For a shared single source of truth, host the file on one intranet server and use the
JSON backup/restore as the exchange mechanism, or ask your IT team to add a backend later.
