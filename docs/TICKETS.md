TICKET SF-1 — Audit

Tool: ChatGPT
Goal: Read every file in the repo and write accurate findings into docs/STATUS.md.

Files to touch: docs/STATUS.md

Files not to touch: All source, all config, all gradle/build files

Behaviour:

Read all Kotlin source files: list modules by name, confirm implemented vs stubbed
Read web version files: list pages/screens, confirm implemented vs stubbed
Confirm: do Android and web share an API/backend or are they separate codebases?
Confirm: is there a database schema? List tables/collections found
Confirm: Arabic locale — is it hardcoded strings or a strings file?
Write findings as flat list under ## Audit Findings in docs/STATUS.md

Proving command:


cat docs/STATUS.md

Paste full output in PR body.

Out of scope: Fixing anything. Adding anything.

Done means: PR open, STATUS.md pasted in PR body, ready for Claude audit.

TICKET SF-2 — Workers Attendance Screen (Web)

Tool: ChatGPT
Goal: A working attendance screen: list workers, mark present/absent for today, save to localStorage.

Files to touch: Web version only — one new screen file + update navigation to include it

Files not to touch: Android source, any existing screens, any finance module

Behaviour:

Arabic UI labels
Worker list hardcoded as JSON array for now (names only)
Each worker: toggle present/absent, default absent
Save state to localStorage key attendance_YYYY-MM-DD
Load saved state on page open if date matches today
Mobile-first layout (single column, large touch targets)

Proving command:
Open in browser → mark 2 workers present → reload page → confirm state persists.
Paste screenshot description or DOM dump in PR body showing persisted state.

Out of scope: Backend, Android, finance, adding new workers via UI.

Done means: PR open, persistence confirmed in PR body, ready for Claude audit.

TICKET SF-3 — Finance Entry Form (Web)

Tool: ChatGPT
Goal: A form to log one financial transaction: type (purchase/sale/expense), amount, note, date. Saves to localStorage list.

Files to touch: Web version only — one new screen file + update navigation

Files not to touch: Android source, attendance screen, any other module

Behaviour:

Arabic UI labels
Fields: type (dropdown), amount (number), note (text), date (defaults to today)
Submit saves to localStorage key finance_entries as append-only JSON array
After submit: clear form, show last 5 entries below form
Mobile-first layout

Proving command:
Add 3 entries of different types → reload page → confirm all 3 appear in list.
Paste entry list output (console.log or visible DOM) in PR body.

Out of scope: Charts, reports, Android, backend, deleting entries.

Done means: PR open, 3-entry persistence confirmed in PR body, ready for Claude audit.
