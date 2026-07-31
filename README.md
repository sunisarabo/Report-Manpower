# Report-Manpower — SmartShift Roster Bot

Google Apps Script project ("การมอบหมายรายงาน") that reads the daily PSA + LL
roster assignment files from Drive and produces:

- **Bot A** — a visual dashboard / timetable / SLA spreadsheet + a Google Chat
  summary + a live web-app dashboard (`doGet`).
- **Bot B** — a detailed monospaced Google Chat report + an A4 PDF, with
  MASTER-based OFF reconciliation.

Everything lives in the single-file build `Code.gs` (paste into one Apps Script
file). Configure `appsscript.json` with the Drive v2 advanced service and the
`Asia/Bangkok` timezone.

## Daily triggers

The time-based triggers call the two round entry points:

| Function        | Round     | Suggested time | Runs                              |
| --------------- | --------- | -------------- | --------------------------------- |
| `runMorning()`  | เช้า      | ~08:00         | Bot A + Bot B for today           |
| `runAfternoon()`| บ่าย      | ~14:00         | Bot A + Bot B for today           |

Run `setupTriggers()` once to (re)create these two daily triggers.

Each round runs both pipelines with isolated `try/catch` so a failure in one
does not stop the other; the report round (morning/afternoon) is detected
automatically from the clock.

> Historical note: earlier the project's triggers pointed at `runMorning` /
> `runAfternoon` while the code only defined `runDailyRosterReport` /
> `runLegacyToday`, so every scheduled run failed with
> *"ไม่พบฟังก์ชันสคริปต์: runMorning"*. Those round entry points are now
> defined in `Code.gs`.

## Manual runs

- `runRosterForDate(y, m, d)` — Bot A for a specific date.
- `runLegacyReport(y, m, d)` — Bot B for a specific date.
- `testRosterFromId(psaId, llId, y, m, d)` — smoke-test Bot A from a file id.
