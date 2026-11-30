# Config System
**Scope:** `trend/config_schema.py`, `trend_analysis/config/*`

> **Timing note:** phase-3 has moved since `phase-3-verify-02-config-system.md` was written (head now `1cd642df`). Several of that document's verdicts are out of date — `legacy.py` no longer exists, and four of its open items have since been closed. This review reflects the current tree.

---

## Subsystem Summary

| File | Lines | Role |
|------|-------|------|
| `config/validation.py` | 1212 | Structural validation (JSON Schema + business rules) |
| `config/models.py` | 1133 | Full `Config` model, presets, column mapping |
| `config/model.py` | 766 | Startup validation (`TrendConfig`, `DataSettings`, …) |
| `config/schema_generator.py` | 708 | Generates `config.schema.json` from defaults |
| `config/ui_mapping.py` | 591 | Streamlit UI state → `Config` |
| `config/patch.py` | 565 | NL-driven config patching, risk flags |
| `trend/config_schema.py` | 331 | Lightweight stdlib validator (`CoreConfig`) |
| `config/lint_keys.py` | 253 | Config key linting |
| `config/coverage.py` | 205 | Runtime read/validate coverage tracker |
| `config/bridge.py` | 138 | Streamlit ↔ CLI payload sync |
| `config/__init__.py` | 61 | Re-exports |
| `config/schema_validation.py` | 57 | JSON Schema runner |
| `config/turnover.py` | 4 | *(stub)* |

**~6,000 lines**, up from ~5,100 when `verify-02` was written.

Largest functions:

| Lines | Function | Location |
|------:|----------|----------|
| **274** | `build_config_from_ui_state` | `ui_mapping.py:318` |
| 148 | `_validate` | `models.py:661` |
| 122 | `_validate_portfolio_controls` | `models.py:421` |
| 117 | `_check_portfolio_feasibility` | `validation.py:770` |
| 103 | `validate_core_config` | `config_schema.py:218` |

---

## Day 2 recommendations — six of nine now closed

| Day 2 item | Priority | Status |
|------------|----------|--------|
| Rename `DataSettings` to break the Tier-1/Tier-2 collision | HIGH | ✅ Resolved — now `ResolvedDataSettings` |
| Rename `validation.ValidationError` → `ConfigIssue` | HIGH | ✅ Done, exact name |
| Remove `builtins._TREND_CONFIG_CLASS` caching | MEDIUM | ✅ Gone (0 matches) |
| Expand `bridge.validate_payload` to Tier-2 | MEDIUM | ✅ Still in place |
| Document the `0.15` vol-target risk threshold | LOW | ✅ Resolved, better than suggested |
| Migrate off `legacy.Config` | extra | ✅ `legacy.py` deleted, no consumers |
| Remove required-field checks duplicated by JSON Schema | MEDIUM | ❌ Still both passes |
| Document silent coercion in `build_config_from_ui_state` | LOW | ❌ Still no docstring |
| Move coverage activation out of production | LOW | ⚠️ Partial (unchanged) |

Two of these deserve specific credit.

**The `DataSettings` collision was fixed by better naming than I proposed.** I suggested `CoreDataSettings` — a name that only says "this is the core tier." The code went with `ResolvedDataSettings` (`config_schema.py:57`), which says what the object actually *is*: data settings whose paths have been resolved. That's the more useful name, and it kills the collision just as effectively.

**The hardcoded threshold became a policy object.** I asked for a comment explaining `_VOL_TARGET_RISK_THRESHOLD = 0.15`. Instead `patch.py` now has:

```python
VOLATILITY_TARGET_RISK_POLICY = VolatilityTargetRiskPolicy(confirmation_threshold=0.15)
```

with a docstring explaining that `target_vol` values are decimal annualized volatility, so `0.15` means 15%. A named, documented, configurable policy rather than a magic number with a comment taped to it. Better than the recommendation.

---

## Positive / Clean

### The three-tier design is now legible
With `legacy.py` gone, the tiers read cleanly: `config_schema.py` (stdlib, fast, `CoreConfig`), `config/model.py` (Pydantic startup validation, `TrendConfig`), `config/models.py` (full runtime `Config`). Previously there was a fourth, half-dead layer muddying the picture. Removing it did more for comprehensibility than any rename.

### `lint_keys.py` exists at all
253 lines dedicated to linting config keys. Most codebases in this situation accumulate key typos silently; having a module whose job is catching them is a good instinct — and it's the natural home for the alias-precedence problem flagged in the multi-period review.

### Only three duplicated helper names across 13 files
For a ~6,000-line subsystem that's low, and two of the three are trivial private coercion helpers.

---

## Findings

### ① `build_config_from_ui_state` is 274 lines with no docstring — Medium

`ui_mapping.py:318`. The largest function in the subsystem, and it has no docstring at all — the body starts immediately after the signature.

That matters more here than it usually would, because of what the function does. It reads loosely-typed Streamlit widget state and silently coerces it: `coerce_positive_float`, `coerce_positive_int`, clamps, and `or`-defaults throughout. Feed it `vol_target = -1.0` and you get `0.0`, not an error. Feed it a malformed `lookback` and you get the default.

So the function's actual contract — *"invalid input is silently corrected, never rejected"* — is a deliberate and significant design decision that exists only as an emergent property of 274 lines of coercion calls. A caller has no way to know it without reading the whole thing, and the Pydantic validators one tier down behave the opposite way (they raise).

**Recommendation:** document the silent-coercion contract explicitly, then split by config section (`data`, `portfolio`, `vol_adjust`, `multi_period`) — the function is already organised that way internally.

### ② `validation.py` still runs two overlapping required-field passes — Medium

`validate_config` still calls both `_run_schema_validation` (`:118`) and `_run_required_validation` (`:126`), the latter reaching `_check_required_sections` (`:308`) and `_check_required_fields` (`:335`).

The JSON Schema already encodes `required`. The hand-written checks re-encode a subset of the same rules in Python, so a missing field can produce two messages, and the two definitions of "required" can drift with nothing detecting it. The `skip_required_fields` flag suppresses only the hand-written pass, which means callers using it still get schema-required errors — a confusing half-measure.

This was flagged on Day 2 and the file has since grown slightly while the structure stayed the same.

**Recommendation:** make the schema the single source of required-ness. Keep the hand-written pass only for rules the schema genuinely can't express (cross-field conditionals), and rename it to say so.

### ③ `models.py` and `validation.py` are both over 1,100 lines — Medium

They're the two largest files in the subsystem and both grew since Day 2 (`models.py` 901 → 1133, `validation.py` 1218 → 1212). `models.py` holds the `Config` model, its validators, presets, column mapping, and configuration state; `validation.py` holds schema validation, required checks, sample-split checks, portfolio feasibility, and error formatting.

Both are doing several jobs. `models.py`'s `_validate` (148) and `_validate_portfolio_controls` (122) are the largest functions in it.

**Recommendation:** split along the responsibilities already visible in the function names — `models.py` into model/presets/state, `validation.py` into schema/business-rules/formatting. Not urgent, but both are past the size where a reader can hold the file in their head.

### ④ `load_config` is defined twice with different contracts — Medium

```python
# config/models.py:1034
def load_config(cfg: Mapping[str, Any] | str | Path) -> ConfigProtocol:

# config/schema_validation.py:24
def load_config(config_path: Path) -> dict[str, Any]:
```

Same public name, same package. One accepts a mapping *or* a path and returns a full `Config` object; the other takes only a path and returns a raw dict. Both are importable from `trend_analysis.config.*`, so which one a caller gets depends entirely on which module they reached for.

This is the same shape as the `_normalize_text` and `_coerce_series` findings elsewhere in the codebase — a shared name hiding different behaviour — except here it's on a *public* name rather than a private helper.

**Recommendation:** rename the `schema_validation.py` one to `load_config_payload` or `read_config_yaml`, which is what it does.

### ⑤ `_coerce_float` and `_resolve_path` duplicated — Low

`_coerce_float` in `config_schema.py` and `validation.py`; `_resolve_path` in `model.py` and `validation.py`. Both small, both private.

`_resolve_path` is the one worth attention — path resolution has already proven to be a place where copies diverge (the Day 2 review found `model.py`'s version doing multi-root search and traversal guards that `config_schema.py`'s did not).

**Recommendation:** one copy each, in the tier that owns the concern.

### ⑥ `turnover.py` is a 4-line file — Low

New since Day 2 and essentially empty. Either a placeholder or a leftover from a move.

**Recommendation:** confirm it's intended; delete if not.

### ⑦ Coverage activation still in the CLI — Low (unchanged)

`activate_config_coverage` / `deactivate_config_coverage` appear nine times in `trend/cli.py`, with the deactivate calls spread across several `finally` branches. As noted in `verify-02`, it's gated behind the opt-in `--config-coverage` flag, so the practical concern is mild — but the scatter of deactivation points is a sign this wants to be a context manager.

**Recommendation:** wrap it in `contextlib.contextmanager` so activation and teardown live in one place rather than across six call sites.

---

## Verdict

Good trajectory. Both HIGH items from Day 2 are closed, the `builtins` caching is gone, the dead `legacy.py` tier has been deleted, and two of the fixes are better than what I recommended — `ResolvedDataSettings` is a more descriptive name than my `CoreDataSettings`, and turning the magic `0.15` into a documented `VolatilityTargetRiskPolicy` beats adding a comment.

What remains is mostly size and naming. The subsystem grew ~900 lines while those fixes landed, and the two biggest files are both past 1,100 lines doing several jobs each (③).

The two I'd act on first are ① and ④, for the same reason: both are cases where a caller can't tell what they're getting. `build_config_from_ui_state` silently corrects invalid input and says so nowhere, while the tier below it raises on the same input. And `load_config` returns either a `Config` object or a raw dict depending on which module you imported it from. Those are cheap to fix and they're the ones most likely to surprise someone.
