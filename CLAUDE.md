# OnTrack Companion

Personal companion for Deakin OnTrack (Doubtfire). Builds a static dashboard and sends precise reminder emails. Runs fully in the cloud on GitHub. Owner: Rutwik.

## Architecture
- `ontrack_companion.py`: single script. `python3 ontrack_companion.py all` fetches data, writes `index.html`, sends reminders. Other commands: `test`, `dump [UNIT]`, `settoken <token>`, `dashboard`, `remind`.
- `.github/workflows/ontrack.yml`: runs `all` on `schedule: */30 * * * *` and `workflow_dispatch`. GitHub often delays schedules to 60-90+ min; this is a platform limit.
- GitHub Pages serves `index.html` from `main`. The repo MUST stay public (free Pages, free Actions minutes).
- `config.ini`: safe to be public. Secrets stay blank here and come from repo Secrets as env vars: `ONTRACK_USERNAME`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_TO`, `GIST_ID` (plus auto `GITHUB_TOKEN`). Never commit real secrets.
- The workflow has no git step: the script itself commits `index.html` and `reminder_state.json` via the GitHub Contents API using `GITHUB_TOKEN` (hence `contents: write`).
- `reminder_state.json`: dedup state (runners are ephemeral). Saved only after a reminder email sends successfully. Do not hand-edit unless resetting reminders.
- `manual_tasks.json`: hand-entered units/tasks not on OnTrack (currently SIT735). Filename must be exactly lowercase `manual_tasks.json`. Fails safe on bad JSON. Manual units never show target grades.

## OnTrack API (read-only)
- Base `https://ontrack.deakin.edu.au/api`. Auth needs BOTH `Auth-Token` and `Username` headers. If the header call gets 401/403/419, the client retries once with `?auth_token=&username=` query params. Expired token returns HTTP 419 (also treat 401/403 as auth failure).
- Only GET requests. Never add POST/PUT/DELETE against OnTrack. Tasks are important to the owner.

## Token refresh flow
- Token is not in browser storage. A browser bookmarklet (not in repo, lives in the owner's browser; source kept in his Claude outputs) intercepts the `Auth-Token` header from OnTrack's own fetch/XHR calls, PATCHes it into a secret Gist (`ontrack_token.txt`, needs gist-scoped classic PAT, 90-day expiry), then POSTs a `workflow_dispatch` using a fine-grained Actions PAT (no expiry).
- Each run reads the Gist with NO auth (`use_auth=False`; sending GITHUB_TOKEN gives 403).
- If runs fail with "Auth failed (419)", the token expired: owner must click the bookmarklet while logged into OnTrack.
- If dispatch returns 422 "disabled workflow", re-enable the workflow in the Actions tab (GitHub disables after 60 days inactivity).

## Reminder rules (keep exactly)
- Due-date emails only: when the due date is exactly 2 or 1 calendar days away by Melbourne date (`due_reminder_offsets_days = 2,1`; due dates have no time). If no run happens on that day, that reminder is skipped. Sent once per task per offset, only if not submitted/done/in review. Skip tasks above the unit's target grade.
- Email on new marker comments (only those OnTrack flags `is_new`), deduped by comment id.
- No auth-expiry alert emails (`send_auth_alert_email = false`), no start-date/overdue/digest emails.

## Dashboard behaviour
- Times are Melbourne (AEST/AEDT), computed from UTC without tzdata. 12h format.
- Default filter chip is "Current" (`current_units` in config.ini).
- Per-task status dropdown: manual overrides stored in browser localStorage only. Public page must never be able to write to GitHub/OnTrack. Override drops if OnTrack's real status changes.
- Past-due tasks that are not "not_started" fade into done/closed, unless manually overridden.
- Target grade is read-only, sourced from OnTrack; tasks above target are hidden (checkbox to show).

## Working here
- Test dashboard changes with a sample render plus Playwright before pushing. Template is `DASHBOARD_TEMPLATE` (Python `.format`, so CSS/JS braces are doubled `{{ }}`).
- Avoid editing the workflow file needlessly: edits can reset GitHub's schedule registration.
- Owner prefers brief, direct replies and minimal docs. No em dashes in text, code strings or emails.
