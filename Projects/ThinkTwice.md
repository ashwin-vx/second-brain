---
status: active
area: CulturalPulse
---
# ThinkTwice

Repo: ~/CulturalPulse/thinktwice, branch `feature/learning-state` (uncommitted work was pending as of last save — check `git status` first).

## Next up (in order)
1. Wire real S3 image/video playback into the PWA demo (`resolveImageUrl` exists for images with placeholder fallback; video is still always a placeholder URL — nothing tested end to end).
2. Seed remaining lesson data (only "Emotional Language"/Tier 1 seeded so far). Template: `apps/api/migrations/lesson-seed-data-dictionary.json`.
3. Deploy: ECS service `thinktwice-dev-api` (cluster `thinktwice-dev`) is still on revision 6; task-def revision 7 (image tag b90fb42) is registered but undeployed. Also decide whether dev RDS needs another migration pass (new schema fields added locally, not yet pushed).
4. Update `thinktwice-pwa-demo/API-REFERENCE.md` — missing quote_text/technique_explanation fields and module_summary/module_success skip-logic sections.

## Important caveat
Local API (port 8000, PyCharm, no --reload) was still serving pre-change schema/code as of last check — **restart it first** before testing any of the day's new fields.

## Known open bug (parked)
PWA "Resume Module 1" still skips/doesn't show video correctly even after restart-module. A fix attempt (resumePlayer() doing a plain GET instead of calling /advance) did not fully resolve it.

## Dev RDS (thinktwice-dev-db / ttdb)
- Pre-change snapshot: `ttdb-pre-20261025-233903`
- EOD snapshot: `ttdb-eod-20261025-235018`
- Migrations applied as of EOD 10-25: ae43ac484877, b9c0c81c61ac, 310f1af986ca — does NOT include the two newer local migrations (f7ce348b1a05, ebe1adfcd727). Needs another migration pass before redeploy, plus a content reseed.

## Local infra checklist on resume
1. `docker ps` — db-1/redis should already be up.
2. Check PWA demo server on port 8300 (`ss -ltnp | grep 8300`); restart via `python3 serve.py` if not running.
3. Restart the local API (PyCharm) — required to pick up schema/seed/logic changes.
4. `git status` on ~/CulturalPulse/thinktwice — commit if still uncommitted.
5. Then work the numbered list above.

---
Migrated from ~/.hermes/notes/thinktwice_session_state.md (2026-10-26 save). See [[Home]].
