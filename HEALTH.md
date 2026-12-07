# CRS refresh health

**UNHEALTHY**

Watchdog checked UTC: 2026-12-07T03:39:50.606521+00:00

Monitor commits are NOT source refreshes. No new reports can be normal; stale verification is not.

| Production stage | Last source/verification receipt (UTC) |
|---|---|
| crs-backup.yml | 2026-11-16T02:15:21.477049+00:00 |
| official-reconcile.yml | 2026-12-07T03:35:35.823362+00:00 |
| coverage-audit.yml | 2026-12-07T03:39:31.917397+00:00 |

## Findings

Collector has unresolved required failures

## Recovery

No recovery dispatch required.

Hourly checks; overdue after 26 hours; retry at most once per stage per six hours and four times total per 24 hours.
A GitHub-wide outage can also stop this watchdog. External monitoring is a separate safety net.
