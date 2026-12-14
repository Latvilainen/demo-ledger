# demo-ledger

[![license: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

One row per run. No exceptions.

**The format is the product — the numbers are synthetic.** Every row in
[`LEDGER.md`](LEDGER.md) is invented demo data, clearly labeled. What this
repo ships is the practice: a single pipe-table that records every run in
the same twelve columns, written the day the run ends.

## Why one row per run

"The run probably went fine" is the most expensive sentence in agent
operations. It compounds: an unwritten cycle is a lost cycle, and after ten
of them you cannot reconstruct what happened.

A row is not a status report. It is the record that lets you compute:

- What fraction of runs pass first time — and whether that is improving.
- Which failure classes repeat (and which recovery actually works).
- What an agent-minute and an agent-token cost you, per run, per wave.
- Whether a change to the harness moved any of the above.

## From run to row

```mermaid
flowchart LR
    R["a run ends"]:::goal --> W["one row<br/>written the same day<br/>12 columns · unknown stays ?"]:::board
    W --> L[("LEDGER.md")]:::board
    L --> Q1["pass rate<br/>first-pass %"]:::consensus
    L --> Q2["failure classes<br/>what repeats"]:::consensus
    L --> Q3["cost per goal"]:::consensus
    L --> Q4["did the harness change move it?"]:::consensus

    classDef goal fill:#4f46e5,stroke:#4338ca,color:#fff
    classDef board fill:#475569,stroke:#334155,color:#fff
    classDef consensus fill:#7c3aed,stroke:#6d28d9,color:#fff

    linkStyle default stroke:#64748b,stroke-width:1.5px
```

## The columns

| Column | Meaning |
|---|---|
| `date` | The day the run ended (`MM-DD`). A run finishing after midnight belongs to the day it finishes. |
| `runId` | Unique run identifier. The duplicate guard keys on it. |
| `suffix` | Short human name for the run's purpose. |
| `engine` | What executed the work: `wave` (multi-wave engine) or `fast-lane` (single-shot dispatch). |
| `goals` | Goals attempted in the run. |
| `agents` | Agents spawned (provider-reported, not estimated). |
| `tok` | Output tokens spent, rounded (`410k`, `1.2M`). |
| `dur_min` | Wall-clock minutes. |
| `verdict` | `pass` / `fail` + the gate tally and any verdict hash, quoted verbatim. |
| `remediations` | Rounds of fix-and-rerun, with the reason kept short. |
| `telemetry` | Pointer to the raw trace (journal dir / run record). Raw traces beat summaries. |
| `notes` | One honest sentence. Post-mortems welcome. |

## The laws

1. **Written the day the run ends.** A row written later is a summary, and
   summaries drift.
2. **`?` beats a guess.** If you did not observe a cell, it stays `?`.
   An invented number poisons every curve computed from the ledger.
3. **The verdict is quoted, not paraphrased.** If the verifier produced a
   hash, the hash appears in the row. A rollup without the independent
   verifier's hash is a rumor.
4. **A completed run is all-pass, even if failure strings were quoted
   along the way.** Completion outranks failure signatures.
5. **Failures are recorded as classes.** `provider-abort`, `provider-429`,
   `timeout`, `gate-fail` — so the same class can be counted and routed.

## Emitting rows

[goal-guardian](https://github.com/Latvilainen/goal-guardian)'s
`fast_goal_closeout.py` emits exactly this shape for single-shot runs, with
`?` cells left honest (run from a goal-guardian checkout):

```bash
python3 scripts/fast_goal_closeout.py \
  --goal goal.json --run-id demo-run-001 --ledger LEDGER.md
```

```markdown
| 01-09 | demo-run-001 | health-probe | fast-lane | ? | ? | ? | ? | pass guardian=<64-hex> | — | closeout via fast_goal_closeout | single-shot run |
```

Single-shot runs have no engine telemetry for goals/agents/tokens/duration.
Those cells stay `?` — that is the format working, not the format failing.

## Adopting it

1. Copy [`LEDGER.md`](LEDGER.md) (header + separator) into your repo.
2. Append one row when each run ends. Markdown pipes only — no tooling
   required.
3. When you have ten rows, sum the pass rate and the token column. That is
   your baseline. Recompute after any harness change.

## Use it with your harness

No framework, no database — a markdown table. Any agent loop that can
append a line to a file can keep it: Claude Code, a cron script, CI, your
own runner. Hand-written rows for multi-wave runs,
[`fast_goal_closeout.py`](https://github.com/Latvilainen/goal-guardian)
for single-shot runs, the same twelve columns either way.

---

**Part of the loop:** [goal-guardian](https://github.com/Latvilainen/goal-guardian) — produces the verdict hash in each row · [goal-contract](https://github.com/Latvilainen/goal-contract) — the format the gates come from · [delm](https://github.com/Latvilainen/delm) — the engine that runs the waves.

## License

Apache-2.0. See [LICENSE](LICENSE).
