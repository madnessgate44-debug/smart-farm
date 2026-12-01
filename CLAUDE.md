Read AGENTS.md first, then docs/BUILD-METHOD.md, docs/STATUS.md and docs/TICKETS.md (if present). Skills are in .agents/skills/.

App: Smart Farm (المزرعة الذكية), an Arabic RTL farm management app. The README says it is built for "الأستاذ أحمد باشا". Native Android app in Kotlin (package com.ahmedpasha.smartfarm, `app/`).

Modules named in the README: land and crops, workers and attendance, finance (purchases, sales, cash, debts), warehouses, livestock, irrigation and water logs, reports and charts, and the assistant "الأستاذ بليغ" (code in `app/src/main/java/com/ahmedpasha/smartfarm/balegh/`, spec in `SMART_FARM_BALEGH_MASTER_SPEC.md`).

CI workflows: build-apk, deploy-pages, unit-tests, engineering-execution-os-compliance.

Claude's role here: write tickets in the repo's ticket format, audit PRs (first line PASS or BLOCK, a BLOCK names file, line and reason), keep docs/STATUS.md current. Label every claim Verified / Observed-not-verified / Hypothesis / Blocked. Do not invent test results, paths or deploys.

Known gaps (from docs/STATUS.md): which modules are complete and which are stubs is not confirmed; whether the Android app and the web version share data is not confirmed; no test run has been recorded. README download link is still a placeholder.
