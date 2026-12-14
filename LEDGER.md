# Demo ledger

**SYNTHETIC — every row below is invented demo data.** The format is the
product; the numbers are illustrations. Copy the header and the practice,
not the values.

| date | runId | suffix | engine | goals | agents | tok | dur_min | verdict | remediations | telemetry | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 01-05 | demo-run-001 | api-refresh | wave | 3 | 12 | 410k | 38 | pass 3/3 all-lens | — | journal demo-001 | clean first pass |
| 01-07 | demo-run-002 | export-csv | wave | 2 | 9 | 285k | 26 | fail 1/2 | 1 — fixed pagination edge, re-ran gates | journal demo-002 | export retried after row-cap fix |
| 01-09 | demo-run-003 | health-probe | fast-lane | ? | ? | ? | ? | pass guardian=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | — | closeout via fast_goal_closeout | single-shot run; telemetry cells stay ? |
| 01-10 | demo-run-004 | mobile-nav | wave | 4 | 16 | 610k | 55 | infra: provider-abort waves 1–2 banked | — | journal demo-004 | resumed next day, pass; message said failure, disk said banked |
| 01-11 | demo-run-005 | docs-pass | fast-lane | ? | ? | ? | ? | pass guardian=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | — | closeout via fast_goal_closeout | gate hash reproduced on re-run |
| 01-12 | demo-run-006 | auth-sweep | wave | 2 | 7 | 198k | 19 | fail 2/2 | 2 — contract had an unsatisfiable gate; amended, not "fixed forward" | journal demo-006 | a failing locked check was a contract bug, not worker failure |
| 01-14 | demo-run-007 | search-index | wave | 3 | 11 | 355k | 31 | pass 2/3 | 1 — one lens red on a flaky timeout; re-ran the deterministic gates, zero code edits | journal demo-007 | infra failure class, not a defect |
| 01-15 | demo-run-008 | schema-diff | fast-lane | ? | ? | ? | ? | pass guardian=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | — | closeout via fast_goal_closeout | dry-run first, then the real closeout |

The repeated hash in the demo rows is the well-known sha256 of the empty
string — recognizable as a placeholder, never a real run's verdict.
