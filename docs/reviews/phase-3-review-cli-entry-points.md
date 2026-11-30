# CLI & Entry Points
**Scope:** `trend/cli.py`, `trend/cli_commands.py`, `trend/cli_support.py`, `trend/cli_helpers.py`, `trend/spec.py`, `trend/commands/*`, `trend/_demo_guard.py`

> **Note on timing:** the phase-3 branch moved forward substantially while this review series was running (head is now `1cd642df`, was `f8124372`). The CLI has been rewritten since `phase-3-verify-01-cli-layer.md` was written, so that document's verdicts are stale. This review reflects the current tree.

---

## Subsystem Summary

| File | Lines | Role |
|------|-------|------|
| `trend/cli.py` | 1144 | Parser construction, `main` dispatch, config/data loading |
| `trend/commands/report_export.py` | 670 | `report` command: pipeline run, artifacts, turnover ledger |
| `trend/spec.py` | 324 | Backtest spec construction |
| `trend/commands/nl.py` | 287 | `nl` command, replay |
| `trend/cli_commands.py` | 271 | Command implementations (`run`, `report`) |
| `trend/commands/explain.py` | 199 | `explain` command |
| `trend/cli_helpers.py` | 126 | Shared helpers (preset, universe mask, universe paths) |
| `trend/cli_support.py` | 105 | Support utilities |
| `trend/commands/llm_support.py` | 66 | LLM wiring for commands |
| `trend/_demo_guard.py` | 19 | Demo guard |

**~2,700 lines total**, down from roughly 4,500 at the time of the Day 1 review.

Largest functions:

| Lines | Function | Location |
|------:|----------|----------|
| **381** | `main` | `cli.py:754` |
| **275** | `build_parser` | `cli.py:141` |
| 105 | `run_analysis_command` | `cli_commands.py:105` |
| 81 | `_write_trend_run_artifacts` | `commands/report_export.py:332` |
| 81 | `_run_pipeline` | `commands/report_export.py:149` |

---

## Day 1 recommendations — now largely resolved

`verify-01` found one partial and four not applied. That has changed:

| Day 1 item | Priority | Status now |
|------------|----------|------------|
| Deduplicate `trend_analysis/cli.py` against `trend/cli.py` | HIGH | ✅ **Resolved** — the file is gone |
| Extract `_load_configuration` (3 copies → 1) | MEDIUM | ✅ **Resolved** — one copy, `cli.py:733` |
| Evaluate retiring `trend_model/` | LOW | ✅ **Done** — package removed |
| Document deprecation timeline for compat entry points | LOW | ✅ **Resolved by removal** |
| Extract `_json_default` (4 copies → 1) | MEDIUM | ❌ Still 4 copies |

The five functions that were duplicated between the two CLIs — `_resolve_returns_path`, `_ensure_dataframe`, `_run_pipeline`, `_print_summary`, `_write_report_files` — now each exist in exactly one place.

`[project.scripts]` went from eight console entry points to two (`trend`, `trend-llm-proxy`). The six deprecated commands (`trend-analysis`, `trend-multi-analysis`, `trend-model`, `trend-app`, `trend-run`, `trend-quick-report`) and `compat_entrypoints.py` are all gone — which resolves the deprecation-timeline item more decisively than documenting a timeline would have.

Also worth noting, because it was the thing I disliked most about the old `cli.py`: the `_register_fallback` / `_legacy_callable` / `_refresh_legacy_cli_module` machinery is **completely gone** (zero matches in the package). That was a dynamic module-reload indirection whose only purpose was bridging to the legacy CLI; removing the legacy CLI removed the reason for it to exist.

---

## Positive / Clean

### The decomposition is real, not cosmetic
This isn't a 2,364-line file split arbitrarily. The `commands/` package is organised by command (`explain`, `nl`, `report_export`), with `llm_support.py` holding the LLM wiring those commands share. `cli_commands.py` holds command bodies, `cli_helpers.py` the config-mutation helpers, `cli_support.py` the utilities, `spec.py` the spec construction. The boundaries follow the CLI's own surface.

### Zero duplicated helper names across the package
I checked all nine modules for repeated `def` names and found none. Given that duplication has been the recurring theme of every other subsystem in this series — 15 repeated names in Monte Carlo, 7 shared helpers reimplemented in the Streamlit runner — a freshly-restructured package with none is worth stating.

### Imports are at the top where they belong
Four function-level imports across the whole package, all in `nl.py` and `report_export.py`. Compare `multi_period/engine.py`'s nine uncommented deferred imports.

### Most modules are documented
Six of eight have module docstrings.

---

## Findings

### ① `main` is 381 lines and `build_parser` is 275 — Medium

Together they are 656 of `cli.py`'s 1,144 lines — 57% of the file in two functions.

`build_parser` at 275 lines is the more defensible of the two: argparse construction is inherently repetitive, and a long flat sequence of `add_argument` calls is readable even when it's long. It would still benefit from one sub-function per subcommand (`_add_run_parser`, `_add_report_parser`, …), which would also make the subcommand surface greppable.

`main` at 381 lines is the real target. It's the dispatch function — it resolves args, loads config and data, and routes to commands that now live in dedicated modules. Since `cli_commands.py` and `commands/` already exist as the home for command bodies, the dispatch should be thin.

**Recommendation:** split `build_parser` per subcommand; move whatever remains of command logic out of `main` into the `commands/` modules that already exist, leaving dispatch.

### ② `_json_default` — still four copies — Medium

The one Day 1 item not addressed. The copy formerly in `trend/cli.py` moved to `trend/commands/report_export.py` during the refactor rather than being consolidated:

```
trend/commands/report_export.py
trend_analysis/walk_forward.py
trend_analysis/backtesting/harness.py
trend_analysis/core/rank_selection.py
```

Four definitions of how this codebase serialises numpy/pandas types to JSON. This has now been flagged across four separate reviews (Day 1, metrics, pipeline, and here), which is itself the argument for doing it.

**Recommendation:** `util/json_compat.py`, imported by all four. It's a single small module and closes a finding that has survived a full CLI rewrite.

### ③ `report_export.py` is 670 lines — Low

Twice the size of the next-largest command module (`nl.py`, 287) and nearly three times `explain.py` (199). It carries the pipeline run, artifact writing, and the turnover ledger — three distinct responsibilities whose largest functions (`_write_trend_run_artifacts` 81, `_run_pipeline` 81, `_persist_turnover_ledger` 56) are already separate.

**Recommendation:** not urgent given the functions inside it are reasonably sized, but the turnover-ledger logic in particular looks like it belongs elsewhere — it's persistence, not report export.

### ④ `cli.py` and `cli_helpers.py` have no module docstring — Low

The other six modules in the package have one. `cli.py` is the package's entry point and `cli_helpers.py`'s name doesn't say what kind of helpers it holds (it's config-mutation helpers: preset application, universe masking, universe path attachment).

**Recommendation:** one line each. `cli_helpers.py` especially — a module named "helpers" earns its keep only if the docstring says which.

---

## Verdict

This is the best-improved subsystem in the series, and the improvement is substantive rather than cosmetic. An entire duplicate CLI was deleted, a legacy package retired, six deprecated entry points dropped, and the dynamic legacy-bridging machinery removed — then what remained was decomposed along the CLI's actual command boundaries with no duplicated helpers and imports kept at module top.

Four of the five Day 1 recommendations are resolved, three of them by deletion rather than refactoring, which is the better outcome.

What's left is modest: two oversized functions in `cli.py` (①), the stubborn `_json_default` quadruplication (②), and two missing docstrings. ② is the one I'd pick up first — not because it's the largest, but because it has now outlived a complete rewrite of the file it used to live in, and it's a ten-minute change.

---

## Note on the rest of the series

Because phase-3 moved while this series was in progress, other subsystems may have shifted too. `verify-01` is confirmed stale. Before acting on any earlier review, it's worth re-checking whether the code it describes still looks that way — I'd start with the subsystems reviewed earliest (Config, Foundation, Data I/O, Pipeline).
