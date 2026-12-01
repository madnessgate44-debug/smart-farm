Read AGENTS.md first, then docs/BUILD-METHOD.md, docs/STATUS.md and docs/TICKETS.md (if present). Skills are in .agents/skills/.

App: Smart Farm (المزرعة الذكية), an Arabic RTL farm management app, native Android in Kotlin (package com.ahmedpasha.smartfarm, `app/`). Modules named in the README: land and crops, workers and attendance, finance, warehouses, livestock, irrigation, reports, and the assistant "الأستاذ بليغ" (`app/src/main/java/com/ahmedpasha/smartfarm/balegh/`, spec in `SMART_FARM_BALEGH_MASTER_SPEC.md`).

Gemini's role here: UI only. Keep Arabic and RTL correct. Follow existing screens and components. Do not touch server, API, build or signing files. One ticket per session, branch ticket/<ID>, open a PR with real test output.

Known gaps (from docs/STATUS.md): module completeness is not confirmed and no test run has been recorded. Do not claim a screen works without running it.
