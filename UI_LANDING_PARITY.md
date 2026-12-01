# App UI ↔ Landing Mockup Parity

Goal: make `app.crontinel.com` Live Monitor look close to landing feature mockups.
Later: replace landing mockups with real screenshots.

Constraint: do **not** hardcode model/provider names in UI or copy.

## Landing shows → App today → Task

| Landing mockup | App today | Gap |
|---|---|---|
| Horizon: per-supervisor name + status + workers | count only | `ui-horizon-supervisors` |
| Queues: depth, failed, health + oldest job age | depth + failed only | `ui-queue-oldest-health` |
| Cron: command / last run / status table | run list only | `ui-cron-command-summary` |
| Cron: historical chart per command | none | `ui-cron-history-chart` |
| Queue sparklines / worker grid | none | `ui-queue-sparklines` |
| Polished Live Monitor cards | basic cards | `ui-dashboard-polish` |

## Implementation notes
- Data already partially present: ingest accepts `horizon.supervisors`, `queues.*.oldest_job_age_seconds`
- MCP already returns oldest job age + supervisors
- Work in `app` repo only for UI parity
- Feature branch workflow; no direct main commits
- Prefer real payload fields; no fake demo numbers in production UI

## Suggested order
1. Horizon per-supervisor rows
2. Queue oldest age + health
3. Cron command summary
4. History chart
5. Sparklines
6. Polish
