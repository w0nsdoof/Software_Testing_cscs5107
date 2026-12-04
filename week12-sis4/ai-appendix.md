# SIS 4 AI appendix

Level 1 disclosure: tools used, role split, prompts, output excerpts, and what changed and why.

## Role split and tools

| Area | Who handled it |
|---|---|
| Test goal and design | Me: chose `WORKERS = 10`, the five load levels (`100` to `300`), the 60 s steady-state requirement, and the Little's Law baseline |
| Brainstorming and review | Claude Code (`Claude Opus 5.5`), plus a second-opinion check (`Claude Fable 5.2`, `Gemini 4 Neon`) on edge cases (`--reset-stats`, offered load column, window length) |
| Implementation | Claude Code drafted `target.py`, `locustfile.py`, and `README.md` from my plan, ran the Locust commands locally, and applied the agreed fixes |
| Verification | Me: checked the final tables against `results/uN_stats.csv`, reviewed the gap reasoning, and approved the commits |

Tools used:

- **Claude Code (`Claude Opus 5.5`):** brainstorming the test setup, drafting files, running the planned Locust commands, and checking numbers against the CSVs.
- **Read-only review pass (`Claude Opus 5.5`, `Claude Fable 5.2`, `Gemini 4 Neon`):** single-pass sanity check on the plan before running and on the write-up after the runs.

## Prompts

1. **Scope and requirements check:** Attached the Week 12 handout and asked what SIS 4 requires, how it connects to previous assignments, and what the final deliverable is.
2. **Plan simplification and prediction:** Asked to keep the plan straightforward while covering every rubric item, and to lay out the Little's Law prediction clearly before running any load tests.
3. **Pre-run and post-run review:** Asked for one review pass on the plan before running and one on the results write-up afterward to catch math, timing, or reproducibility gaps.

## Raw output excerpts

### Initial prediction (before the first run)

> **Prediction (Little's Law, L = λ × W)**
>
> - Capacity = 10 workers / 0.05 s = **200 req/s**
> - One user = 1 / (1.0 s mean think + 0.05 s) ≈ **0.95 req/s**
> - Knee ≈ 200 / 0.95 ≈ **210 users**
> - Above it, the extra users just queue: at 300 users, 300 = 200 × (1.0 + R) → R ≈ **0.5 s**, so the response time should jump from ~50 ms to ~500 ms.
>
> **Requirement:** With 100 concurrent users on the 7:3 `GET /items` / `GET /items/[id]` mix: p95 < 100 ms, p99 < 150 ms, errors < 1%, sustained 60 s, on localhost (WSL2, 12 cores, 15 GB), no data (stateless endpoints).

### Plan review (consolidated key points)

<details><summary>Key findings raised before running</summary>

- **Offered load vs. throughput:** Add `Offered req/s = users / 1.05` next to measured throughput (`Requests/s`) so saturation is explicit (e.g., ~286 offered vs. ~199 achieved at 300 users).
- **Load levels:** Three levels (`100, 200, 300`) leave 200 right on the bend; use five levels (`100, 150, 200, 250, 300`) to show two points below the knee and two on the plateau.
- **Steady-state window:** Pass `--reset-stats` and run for `70s` so ramp-up (1–5 s) is excluded from `*_stats.csv` and at least 65 s of post-spawn data remain.
- **Per-level predictions:** Commit expected throughput and response time for every level beforehand so "prediction vs. measured" is a row-by-row check.
- **Mean vs. median:** `N = X(Z + R)` gives **mean** response time `R`, with `p50` expected near it for an approximately FIFO queue.
- **0% error rate:** Note that a closed model without client timeouts queues rather than fails, so 0% errors above the knee does not mean healthy; add an explicit per-level pass/fail verdict against the requirement.
- **Reproducibility and gap analysis:** Pin `locust==2.48.0` (with both `uv` and plain `pip` instructions), confirm whether Locust printed a CPU warning, and explain the gap from measured service time (`10 / plateau req/s`) and `target.py`'s `with gate:` block rather than generic guesses.

</details>

### Results review (consolidated key points)

<details><summary>Key findings raised after running</summary>

- **Window length on p99 pass:** At 100 users, cumulative p99 in `u100_stats_history.csv` is 170 ms at 60 s and settles to 120 ms over the full ~69 s window due to the start-up connection tail (`p95` is 51 ms, `p98` is 56 ms). Clarify this explicitly.
- **History timestamps:** In `u100_stats_history.csv`, the `1399 ms` max already appears 2 s into the run (not 3 s after reset), and p99 stays at 1100–1300 ms until ~20 s before dropping to 300 ms at 21 s and 120 ms at the end.
- **Precision claims:** Locust rounds sub-100 ms percentiles (`51 ms` median vs. `50.3 ms` gated time), so describe client + ungated overhead as "about 1 ms" rather than "under 1 ms".
- **Unverifiable claims:** Drop the `BrokenPipeError` / `ConnectionResetError` counts because stderr was not saved in `results/`, and avoid claiming `WORKERS = 10` "doubled" a measured 5-worker baseline when only the 10-worker version was run here (compare against the class theoretical 100 req/s instead).
- **Consistency:** Update `Offered req/s` description to `users / 1.05` (matching the rounded table values), fix spawning time to 1–5 s, and collapse the five repeated commands into one `for` loop that records the 10 s pause.

</details>

## What changed and why

### Plan refinements (before the first run)

| Change | Why |
|---|---|
| 5 levels (100 to 300) instead of 3 | Two points on each side of the knee, so the plateau is measured and not guessed from one row |
| `--reset-stats` and 70 s runs | Excludes ramp-up from `Requests/s` and percentiles |
| Offered load column next to throughput | Separates user demand (`users / 1.05`) from server capacity (`198.9 req/s` at 300 users) |
| Predicted throughput and response time for every level, committed before the first run | Enables row-by-row comparison, with git history showing commit `6f71e1a` at 00:32:38 before the first Locust sample at 00:32:44 |
| "Mean about 500 ms" instead of "median jumps to 500 ms" | Little's Law gives the mean; measured mean and p50 turned out close |
| Gap explained from measured service time (`10 / 198.9 = 50.3 ms`) and the `with gate:` block | Grounds the analysis in `target.py` instead of generic reasons |
| Locust pinned to 2.48.0, plain `pip` route added | Reproducibility |
| "my laptop" changed to "my PC" | The test machine is a desktop Ryzen 5 7500F |

### Write-up fixes (after checking the CSVs)

| Change | Why |
|---|---|
| Requirement verdict notes p99 was 170 ms at 60 s and 120 ms over the full window | Pass depends on the window length, and the tail comes from start-up only |
| Outlier paragraph timings fixed (max already 2 s into the run, p99 1100 to 1300 ms until 20 s) | Earlier draft misread elapsed seconds in `stats_history` |
| "under 1 ms" changed to "about 1 ms" | Locust rounds percentiles to whole milliseconds, so the data cannot prove under 1 ms |
| `BrokenPipeError` paragraph removed | Terminal stderr counts were not saved in the repo, so they cannot be verified |
| Offered load described as `users / 1.05` | Matches the rounded values in the results table |
| "Doubled the capacity" reworded | The 5-worker baseline was not measured in this repo |
| Five run commands replaced by one loop | Shorter, and records the 10 s pause between runs |
| Spawning time 1 to 5 s, "at least 65 s of data after spawning ends" | Matches the actual spawn rate (50 users/s) and reset behavior |

What I did not do: timing inside the request handler to split the extra 0.3 ms between `sleep` overshoot and sending the response. It is listed as not verified in the README.

I verified every number in the results table against the `Aggregated` row of each `results/uN_stats.csv`. No percentile was averaged across runs or levels.
