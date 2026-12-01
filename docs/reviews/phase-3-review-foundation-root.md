# Foundation / Root Standalone Modules
**Scope:** `src/trend_analysis/*.py` — the 17 root modules not covered by `audit-03b` or another subsystem review

> **What this covers.** `audit-03b` reviewed the four root modules that had changed (`time_utils`, `schedules`, `regimes`, `data`). `verify-03` recorded that Day 3 produced a function-reference list rather than findings, gave a short first pass over the two then-new files (`identity`, `regime_utils`), and explicitly deferred the rest. This is that deferred pass — a first-time review for 15 of these modules, and a second look at `identity` / `regime_utils`.
>
> Three modules named in the original scope — `rebalancing.py`, `run_analysis.py`, `run_multi_analysis.py` — no longer exist anywhere under `src/`, along with `typing.py`. Nothing here replaced them under another name that I could find; they appear to have been deleted outright.

---

## Subsystem Summary

| File | Lines | Role |
|------|-------|------|
| `presets.py` | 465 | YAML-backed preset registry |
| `tool_layer.py` | 336 | Sandboxed config-operation wrappers |
| `signals.py` | 330 | Trend signal generation + `TrendSpec` |
| `universe.py` | 307 | Dated membership windows |
| `logging.py` | 243 | Structured JSONL run logger |
| `config_contract.py` | 173 | Shared config-resolution contract |
| `universe_catalog.py` | 169 | Named universe loading |
| `identity.py` | 146 | Entity identity resolution |
| `signal_presets.py` | 140 | Signal-only view over `presets.py` |
| `timefreq.py` | 106 | Frequency alias constants |
| `logging_setup.py` | 99 | Root logging configuration |
| `selector.py` | 69 | Rank / z-score selector plugins |
| `script_logging.py` | 60 | Script logging wrapper |
| `regime_utils.py` | 25 | Regime key normalisation |
| `constants.py` | 22 | Shared defaults and tolerances |
| `_typing.py` | 19 | NumPy typing aliases |
| `cash_policy.py` | 17 | `CashPolicy` dataclass |

**~2,730 lines.** No single file is oversized — the largest is 465 lines. The problems here are not size; they're boundaries.

---

## Positive / Clean

### `signals.py` documents its own footgun
`clear_signal_cache` (`:58`) carries a nine-line docstring explaining that pandas propagates `attrs` through column selection, `astype` and `to_frame`, so a derived frame inherits a memo keyed only on window parameters — never on contents — and callers building adapter frames must clear it. That is exactly the kind of non-obvious hazard that normally gets discovered twice, in production. Writing it down is the right call.

The caching design itself is still fragile (correctness depends on every caller remembering), but a documented trap beats an undocumented one.

### `signal_presets.py` explains why it exists
A thin view module over `presets.py` is the sort of thing that looks like dead weight to the next reader. Its module docstring (`:1`) says plainly that `presets` owns the full payloads and that this preserves a smaller type for older CLI call sites. That saves someone a half-hour of archaeology.

### `cash_policy.py`, `constants.py`, `_typing.py` are appropriately small
Three files under 25 lines that do one thing each. Worth noting because the instinct to fold tiny modules into bigger ones is usually wrong, and this codebase resisted it.

### `timefreq.py` writes down the reasoning, not just the answer
The module docstring explains *why* monthly is `"ME"` for timestamp indices and `"M"` for period indices — pandas raises `ValueError` on `period_range(freq="ME")`. Constants alone would have left the next person to rediscover that. (The module has a separate problem; see ⑤.)

---

## Findings

### ① Four hand-rolled frequency-alias maps, all different, next to the module meant to own them — Medium

`audit-03b` flagged this as Low with "≥4 modules." It's still open, and the copies have diverged enough to be worth re-rating:

```python
src/trend_analysis/schedules.py:58          {"M":"ME", "Q":"QE", "A":"YE", "Y":"YE"}
src/trend/reporting/unified.py:112          {"SM":"SME", "M":"ME", "Q":"QE", "A":"YE", "Y":"YE"}
src/data/contracts.py:113                   {"M":"ME", "BM":"BME", "Q":"QE", "A":"YE", "Y":"YE"}
src/trend_analysis/multi_period/scheduler.py:17   FREQ_MAP — 17 keys, incl. "monthly"/"MONTHLY"/"Monthly"
```

No two agree. `schedules.py` handles neither `SM` nor `BM`. `unified.py` handles `SM` but not `BM`. `contracts.py` handles `BM` but not `SM`. `scheduler.py` handles neither but is the only one that accepts word forms like `"quarterly"`. So the same input string normalises differently, or not at all, depending on which code path reaches it first.

What makes this worth fixing rather than tolerating: `timefreq.py` already exists for precisely this purpose, and it's imported in six places — every one of them for the bare constant `MONTHLY_DATE_FREQ`. Nobody uses it for alias normalisation because it doesn't offer a normaliser. The designated home has the wrong API, so four private copies grew up around it.

**Recommendation:** add `normalise_freq_alias(value) -> str` to `timefreq.py` with the union of all four key sets, and replace the four dicts with calls to it.

### ② `mapping_get` and `_config_value` are the same function with different type checks — Medium

`config_contract.py:51` and `signals.py:151`. Same duck-typed config reader, same nested `try`/`except TypeError`/`except KeyError` ladder, same `getattr` fallback. The bodies are line-for-line identical except:

```python
# config_contract.py:54
if isinstance(section, Mapping):
# signals.py:156
if isinstance(section, dict):
```

Both end up correct for ordinary dicts, so this hasn't broken anything. But it means a `MappingProxyType`, `ChainMap` or custom `Mapping` takes the fast path in one module and the duck-typed `.get` path in the other — and the duck-typed path has its own behaviour around one-argument `get` implementations.

`signals.py` is also internally inconsistent about this: `trend_spec_from_mapping` (`:180`) checks `isinstance(signals, Mapping)` for its alias check, then hands the same object to `_config_value`, which checks `isinstance(section, dict)`. Two different notions of "is this a mapping" applied to one object, eight lines apart.

**Recommendation:** one implementation, in `config_contract.py` since that module's whole job is the config-reading contract. Have `signals.py` import it.

### ③ `normalise_metric_weights` exists twice and the two disagree about what they return — Medium

```python
src/trend_analysis/presets.py:69       def _normalise_metric_weights(raw: Mapping[str, Any]) -> dict[str, float]
src/trend_analysis/config/ui_mapping.py:204  def normalise_metric_weights(raw: Mapping[str, Any]) -> dict[str, float]
```

Same name modulo an underscore, same signature, same return annotation — and four behavioural differences:

| | `presets` | `ui_mapping` |
|---|---|---|
| key matching | aliases through `normalise_metric_key` | exact `METRIC_REGISTRY` membership |
| zero / negative weights | kept | dropped |
| nothing matched | returns `{}` | returns equal thirds of sharpe / return_ann / drawdown |
| scaling | raw values, any sum | divided by total, sums to 1 |

So one returns whatever numbers you gave it and the other returns a probability distribution. A reader who has seen one and then encounters the other by name has no reason to suspect the difference, and the type annotations are identical so nothing catches it.

This is the same shape as the `_normalize_text` and `_coerce_series` findings from the earlier reviews, but the behavioural gap is wider than either of those.

**Recommendation:** rename by what they return — `collect_metric_weights` (raw) and `normalise_metric_weights` (sums to 1) — and have the second call the first.

### ④ `trend_analysis` imports from `trend` in ten places — Medium

The package layout says `trend` is the CLI layer and `trend_analysis` is the core engine, and `trend` imports from `trend_analysis` 74 times. But the arrow also runs backwards:

```
trend_analysis/config_contract.py:8        from trend.config_schema import CoreConfigError
trend_analysis/pipeline_helpers.py:9       from trend.config_schema import CoreConfigError
trend_analysis/config/bridge.py:8          from trend.config_schema import CoreConfigError, validate_core_config
trend_analysis/multi_period/engine.py:30   from trend.config_schema import CoreConfigError
trend_analysis/diagnostics.py:10           from trend.diagnostics import ...
trend_analysis/data.py:10                  from trend.input_validation import ...
trend_analysis/api.py:15,22                from trend.diagnostics / trend.validation
trend_analysis/pipeline_entrypoints.py:10  from trend.diagnostics import DiagnosticResult
trend_analysis/multi_period/engine.py:31   from trend.diagnostics import DiagnosticResult
```

Four of the ten are reaching for one exception class, `CoreConfigError`. That's the cheapest possible thing to move.

The practical cost: `trend_analysis` can't be installed or imported without `trend`, so the layering in the directory names is aspirational rather than enforced. It also means neither package can be reasoned about on its own — a change in the CLI's `config_schema.py` can break the engine.

**Recommendation:** move `CoreConfigError`, `DiagnosticResult` / `DiagnosticPayload` into `trend_analysis` (they're engine concepts, not CLI concepts) and have `trend` import them from there. That alone reverses nine of the ten.

### ⑤ `logging_setup.RUNS_ROOT` resolves to a path that only exists in a source checkout — Medium

```python
logging_setup.py:11  _REPO_ROOT = Path(__file__).resolve().parents[2]
logging_setup.py:12  RUNS_ROOT = _REPO_ROOT / "perf" / "runs"
```

From `src/trend_analysis/logging_setup.py`, `parents[2]` is the repo root. From an installed `site-packages/trend_analysis/logging_setup.py`, `parents[2]` is `lib/python3.13`. `setup_logging` then calls `RUNS_ROOT.mkdir(parents=True, exist_ok=True)` (`:67`) and writes the log file there.

`pyproject.toml` declares a real setuptools distribution (`trend-model`, `packages.find` over `src`), so a non-editable install is a supported path, and on that path this either raises `PermissionError` or writes run logs into the interpreter's library directory.

It fails at call time rather than import time, which is the better of the two — but `report_export.py:28` imports `setup_logging` into the CLI, so it's on a user-facing path.

**Recommendation:** resolve the run directory from an environment variable or CLI argument with a CWD-relative default, not from `__file__`.

### ⑥ Three logging modules, three unrelated concepts, overlapping names — Low

`logging.py` (structured JSONL run log), `logging_setup.py` (root logger configuration), `script_logging.py` (a wrapper that calls `logging_setup`). Nothing in the names tells you which is which, and `trend_analysis/logging.py` shadows the stdlib module name — `cli_support.py:15` has to write `from trend_analysis import logging as run_logging` to keep it straight, which is a good instinct but also a sign the name is wrong.

Three smaller things inside `logging.py`:

- `LogRecordSchema` (`:18`) is a dataclass with zero references anywhere in `src/` or `tests/`. The JSONL payload is built as a dict literal at `:42` and never goes through it. Dead.
- `latest_errors` (`:164`) says "most recent first" and returns `errs[-limit:]` — correct selection, wrong order. The slice preserves file order, so it's oldest-first within the window. `logfile_to_frame` *does* sort descending, so the two readers of the same file disagree.
- `__all__` sits at `:178`, before `logfile_to_frame` (`:190`) and `error_summary` (`:227`) are defined. It lists them, so it works, but the file reads as if it ends halfway through.

**Recommendation:** rename to `run_log.py` / `log_config.py` / `script_log.py`, delete `LogRecordSchema`, fix the `latest_errors` ordering, move `__all__` to the bottom.

### ⑦ `timefreq.py` ships a source-code linter inside the library — Low

`assert_no_invalid_period_aliases_in_source` (`:74`) takes a list of paths, opens each `.py` file and regex-scans it for `period_range(..., freq="ME")`. It hardcodes `/.venv/`, `/.autofix-venv/`, `/site-packages/` as skip tokens and special-cases its own filename.

This is a lint rule living in the shipped package. Neither it nor `_validate_no_invalid_period_alias` (`:60`, docstring: "Internal guard used by tests") appears in `__all__`, which lists only the four constants and two range helpers — so the module already knows these aren't part of its public surface.

Two smaller things in the same function: `import re` at `:83` is a function-level import, and `:95` opens a file without a context manager, so the handle stays open until GC.

**Recommendation:** move both guards to `tests/` or a `tools/` lint script. Same category as the `config/coverage.py` activation finding.

### ⑧ `DEFAULT_OUTPUT_FORMATS` is a mutable list exported as a constant — Low

```python
constants.py:9  DEFAULT_OUTPUT_FORMATS = ["xlsx"]
```

`report_export.py:112` does `out_formats = export_cfg.get("formats", DEFAULT_OUTPUT_FORMATS)` and returns it, so when a config omits `formats` the caller receives the module-level list object itself, not a copy. Any downstream `.append()` would mutate the default for the rest of the process.

I searched the export path and found no code that mutates it, so this is a latent hazard rather than a live bug. It costs one character to remove.

The module docstring also claims it "centralizes all hardcoded default values," which five constants plainly don't — worth softening so nobody trusts it as an index.

**Recommendation:** `("xlsx",)`.

### ⑨ Coercion helpers have multiplied past the point of tracking — Low

Three int coercers that do the same job with three different signatures:

```python
presets.py:83        def _coerce_int(value, default, minimum=1)
regimes.py:43        def _coerce_positive_int(value, default, *, minimum=1)
config/ui_mapping.py:41  def coerce_positive_int(value, *, default, minimum=1)
```

Note `default` is positional in two and keyword-only in the third — so you can't swap one for another without touching every call site. Floats are worse: `presets._coerce_optional_float`, `regimes._coerce_float(value, default)`, `config/validation._coerce_float(value)`, `config/ui_mapping.coerce_positive_float(value, *, default)`, and `trend/config_schema._coerce_float`.

`_resolve_path` is now defined four times:

```python
config/model.py:42          (value, *, base_dir)
config/validation.py:1101   (value, base)
universe_catalog.py:31      (value, *, base_dir)
monte_carlo/registry.py:231 (value, *, base_dir, search_dirs=None)
```

Path resolution has already been shown to diverge between copies — the Day 2 review found `config/model.py`'s version doing multi-root search and traversal guards that the CLI's did not. A fourth copy is a fourth chance for that.

**Recommendation:** these belong in `util/`. That package is well built and under-used, and this is the clearest case for it in the codebase.

### ⑩ `signals.py` silently corrects invalid input, like the other two config readers — Low

`trend_spec_from_mapping` (`:172`) wraps every coercion in `try/except (TypeError, ValueError, OverflowError)` and falls back to a default on failure — `window = 63`, `lag = 1`, `min_periods = None`, `vol_target = None`, `zscore = False`. Nothing is logged. A typo'd `window: "sixtythree"` produces a working `TrendSpec` with the default window and no indication anything was ignored.

`TrendSpec.__post_init__` (`:138`) does raise on bad values — but `trend_spec_from_mapping` has already sanitised everything before the constructor sees it, so the validator can only fire for callers who build `TrendSpec` directly.

This is the third place in the codebase with this shape (`build_config_from_ui_state` and the `presets` coercers being the others), and the third with no docstring saying so. It's defensible as a policy; it just isn't written down anywhere.

**Recommendation:** log at `WARNING` when a coercion falls back, and say so in the docstring. The logger already exists at `:24`.

### ⑪ `signal_presets.py` has a hardcoded allowlist its docstring says it doesn't — Low

```python
signal_presets.py:58  _SIGNAL_PRESET_SLUGS = ("aggressive", "balanced", "conservative")
```

`_ordered_presets_items` (`:61`) filters the YAML registry down to these three, and its docstring says "this tuple selects the current preset surface, not a second registry: each returned payload is still derived from the single YAML-backed owner."

The payloads are, but the *membership* isn't. Add a signal-compatible preset to the YAML and it won't appear until someone edits this tuple, with nothing to indicate why. `get_trend_spec_preset` (`:117`) then raises `KeyError(f"Unknown trend preset: {name}")` for a preset that exists perfectly well — the message is wrong about what happened.

Two smaller things: `@lru_cache(maxsize=32)` on `_signal_view` (`:84`) caches the construction of a frozen three-field dataclass, keyed on a four-tuple that includes another dataclass. For a three-element registry the cache lookup almost certainly costs more than the constructor it's avoiding.

**Recommendation:** mark signal compatibility in the YAML and filter on that field; change the error message to say the preset isn't signal-compatible.

### ⑫ `selector.py` reuses one column name for two different quantities — Low

Both selectors return a log frame with a column called `reason`:

```python
selector.py:29   "reason": ranked   # a rank: 1, 2, 3, ...
selector.py:54   "reason": z        # a z-score: -1.4, 0.3, ...
```

Neither is a reason, and anything consuming both has to know which selector produced the frame to interpret the number. The module also has no docstring, and `create_selector_by_name` (`:59`) is a one-line pass-through to `create_selector` that adds nothing but a second name for the same call.

One robustness note: `ZScoreSelector` guards against zero sigma with `sigma if sigma else 1.0` (`:50`), which doesn't catch `NaN` — `if NaN` is truthy, so a single-row or all-identical frame divides by `NaN`.

**Recommendation:** name the column `score` or `rank_value`, drop the pass-through, use `if sigma and np.isfinite(sigma)`.

### ⑬ `config_contract` weighting-name sets need an audit — Low

`SUPPORTED_PORTFOLIO_WEIGHTING_NAMES` (`:25`) contains both `"ew"` and `"equal"`, and both `"robust"` and `"robust_mv"` — while `PORTFOLIO_WEIGHTING_NAME_ALIASES` (`:12`) maps `ew → equal` and `robust → robust_mv`. So the supported set carries names that normalise to other names already in it. It also carries `"robust_mean_variance"`, which is a registered engine (`weights/robust_weighting.py:134`) but has no alias entry, so it stays as-is while its two siblings get folded.

`SCORE_BASED_PORTFOLIO_WEIGHTING_NAMES` (`:13`) has zero importers anywhere in `src/` or `tests/`. Dead.

Separately, `multi_period/engine.py:192` does `_SUPPORTED_WEIGHTING_NAMES = SUPPORTED_PORTFOLIO_WEIGHTING_NAMES` — a private alias for an imported name, used nowhere else.

**Recommendation:** decide whether the set holds pre- or post-normalisation names and make it consistent; delete the unused frozenset and the alias.

### ⑭ `signals.py` builds key strings by concatenation to hide them from something — Low

```python
signals.py:181
removed_aliases = {
    "trend_" + "window": "window",
    "trend_" + "lag": "lag",
    ...
}
```

Six entries, every one assembled from two literals that could be one. Nothing in the surrounding code needs this; the only reason to write `"trend_" + "window"` instead of `"trend_window"` is to keep the literal from matching a grep or a lint rule that bans those names.

Whatever the rule is, this defeats it silently. The next person to search the codebase for `trend_window` to see whether it's still referenced will find nothing and conclude it's gone.

**Recommendation:** write the literals plainly and, if a lint rule objects, suppress it on the line with a comment explaining why this is the one legitimate place the old names appear.

### ⑮ `_typing.py`'s docstring isn't a docstring — Low

```python
_typing.py:1   from __future__ import annotations
_typing.py:3   from typing import Any  # isort: skip
_typing.py:4   import numpy as np      # isort: skip
_typing.py:6   """Central NumPy typing aliases (float64 focused). ..."""
```

The string sits after the imports, so it's a no-op expression and `_typing.__doc__` is `None`. The two `# isort: skip` comments suggest someone moved the imports up to satisfy a tool and the docstring got stranded.

Also: `VectorF` and `MatrixF` are both plain aliases of `FloatArray`, so they carry intent for a reader but are interchangeable to a type checker. That's fine as self-documentation — just worth knowing it buys no checking.

**Recommendation:** move the string above the imports.

### ⑯ `regime_utils.alias_regime_key` flips rather than canonicalises — Low

```python
regime_utils.py:19  aliases = {"riskon":"calm", "riskoff":"stress", "calm":"riskon", "stress":"riskoff"}
```

The map is symmetric, so `alias_regime_key("calm")` is `"riskon"` and `alias_regime_key("riskon")` is `"calm"` — calling it twice returns you to where you started. It answers "what's the other name for this?", not "what's the canonical name?", and a caller wanting the latter can't get it from this function. Neither function has a docstring.

This module got a brief look in `verify-03` as a then-new file; it's unchanged since.

**Recommendation:** if there's a canonical spelling, add `canonical_regime_key`; if the two vocabularies are genuinely peers, say so in a docstring.

---

## Verdict

No module here is in bad shape on its own. Fifteen of the seventeen are under 350 lines, several are genuinely well-documented (`clear_signal_cache`, `timefreq`'s policy note, `signal_presets`' rationale), and three of the small ones are exactly as small as they should be.

The problems are all at the seams. Four frequency-alias maps that disagree (①) with the module built to own them sitting unused next door. The same config reader written twice with different type checks (②). A metric-weight normaliser whose two copies return different *kinds* of number under the same name and signature (③). Four `_resolve_path`s and three int coercers with incompatible signatures (⑨). The core engine importing from the CLI layer ten times, four of those for a single exception class (④).

If I had to order the work: **④ first**, because moving `CoreConfigError` and the diagnostic types into `trend_analysis` is a mechanical change that reverses nine of the ten inversions and makes the package boundary mean something. Then **③**, because two functions with the same name, same signature and different return semantics is the kind of thing that bites during a refactor months from now. Then **①**, which is a genuine behaviour difference today — the same frequency string normalises differently depending on which path reaches it.

**⑤** is worth a quick look regardless of priority, because it's the only finding here that fails outright rather than degrading: an installed copy of the package writes run logs into the Python library directory.

The recurring theme from the earlier reviews holds. `util/` is well built and under-used, and findings ②, ③ and ⑨ are all the same story — a helper needed in two places, copied instead of shared, then quietly diverging. That's now visible in the config subsystem, the pipeline, the reporting layer and here. It's less a per-subsystem finding than a standing one.
