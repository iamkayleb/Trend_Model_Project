# Public API & Server
**Scope:** `trend_analysis/api.py`, `trend_analysis/api_server/*`, `trend_analysis/tool_layer.py`

*Previously unreviewed. This bucket was missing from the original subsystem map — `api.py` appears in none of the earlier 22 review documents despite being the package's main entry point.*

---

## Subsystem Summary

| File | Lines | Role |
|------|-------|------|
| `api.py` | 724 | Public entry point: `run_simulation`, `RunResult`, multi-period delegation |
| `tool_layer.py` | 340 | Sandboxed tool wrappers (`apply_patch`, `validate_config`, `preview_diff`, `run_analysis`) |
| `api_server/__init__.py` | 208 | FastAPI server exposing config-patch endpoints |
| `api_server/__main__.py` | 7 | Module entry |

Largest functions:

| Lines | Function | Location |
|------:|----------|----------|
| **356** | `run_simulation` | `api.py:369` |
| 124 | `_run_multi_period_simulation` | `api.py:131` |
| 52 | `_risky_change_guard` | `api_server/__init__.py:76` |
| 46 | `run_analysis` | `tool_layer.py:283` |
| 45 | `_build_multi_period_portfolio` | `api.py:291` |

`run_simulation` has six consumers — `trend/cli.py`, `trend_analysis/cli.py`, `tool_layer.py`, `run_analysis.py`, and the Streamlit `demo_runner`/`analysis_runner` components.

---

## Positive / Clean

### `tool_layer.py` takes security seriously
The best part of this subsystem. `ToolLayer` wraps every operation in `_wrap_result` (`:175`), giving uniform status/message/elapsed envelopes and structured logging, and it does three things that are genuinely careful:

- **Path sandboxing** (`_sandbox_path`, `:121`) — rejects `..` segments explicitly, resolves, then verifies the result is under an allowed root, with `SecurityError:` prefixed messages.
- **Secret redaction before logging** (`_sanitize_value`, `:67`) — checks keys against `_SENSITIVE_KEYS` (`password`, `token`, `secret`, `credential`, `api_key`, `apikey`, `access_key`) and substitutes `***redacted***`.
- **Rate limiting** (`_enforce_rate_limit`, `:144`) — per-tool call caps.

Logged payloads are summarised rather than dumped (`_summarize_value`, `:50`), so a DataFrame becomes `DataFrame(rows=…, cols=…)` instead of a full serialisation.

### `api_server/` is small and modern
208 lines. It uses the `lifespan` context manager with an explicit comment that this replaces the deprecated `on_event` approach (`:41-44`), defines request bodies as Pydantic models (`ConfigPatchRequest`, `:34`), and keeps endpoints thin by delegating to `ToolLayer`. For a FastAPI surface this is the right size and shape.

### Multi-period delegation is a clean early branch
`run_simulation` checks for multi-period config and hands off immediately (`api.py:398-401`) rather than threading a mode flag through the body. Good separation.

---

## Findings

### ① `run_simulation` is 356 lines and is the package's front door — High

`api.py:369-724`. Six modules call it, including both CLIs and the Streamlit app, so this is the most widely-depended-upon function in the codebase — and it's the third-largest.

Reading it, it moves through roughly eight phases inline: multi-period dispatch, config extraction, execution-lag checks, pipeline invocation, result coercion with early exits, stats/benchmark assembly, "best-effort" logging, portfolio-series construction, and JSON sanitisation. It also defines two closures near the end — `_stringify_key` (`:684`) and `_sanitize_keys` (`:703`) — so the sanitisation logic can't be tested without calling the whole simulation.

**Recommendation:** extract the phases as module-level helpers, starting with the JSON-sanitisation block (self-contained, pure, and the easiest win — the two closures become testable functions). The file already has module-level helpers (`_build_multi_period_turnover`, `_build_combined_portfolio_series`) so the pattern is established.

### ② The risky-change guard is implemented twice, and the code says so — High

Confirmation that a risky config patch was explicitly approved is enforced in two unrelated places:

| Location | Mechanism | Failure mode |
|----------|-----------|--------------|
| `tool_layer.py:89` `_ensure_risky_confirmation` | raises `ValueError` | exception |
| `api_server/__init__.py:76` `_risky_change_guard` | FastAPI middleware | HTTP 400 |

Both call `risky_patch_flags()` and both decide whether `confirm_risky` was set. The `tool_layer` version carries this comment:

```python
# Keep this centralized confirmation check aligned with API middleware behavior.
```

That comment is the finding. The code knows the two must agree and delegates enforcement to whoever happens to read it. Nothing tests them together, and they're in different packages with different return types — so the HTTP path and the library path can diverge on what counts as "risky" or on what `confirm_risky` must look like, and the only signal would be a user getting a patch applied through one route that the other would have blocked.

This is a safety control, which is what makes it worth High rather than Medium.

**Recommendation:** have the middleware call `_ensure_risky_confirmation` and translate the `ValueError` into a 400, so there is one decision point and the HTTP layer only handles presentation. If the middleware must pre-parse the body for other reasons, at minimum add a shared test asserting both paths reject the same payload.

### ③ `RunResult` has 15 fields and documents 5 — Medium

`api.py:92-128`. The docstring covers `metrics`, `details`, `seed`, `environment`, and `fallback_info`. The other ten are undocumented:

```
analysis, portfolio, weights, exposures, turnover, costs,
metadata, details_sanitized, diagnostic, period_results, period_count
```

Eleven of the fifteen are optional with `None` defaults, so a consumer can't tell from the type which are populated when — `portfolio` and `weights` are set on some paths, `period_results`/`period_count` only on multi-period runs, `diagnostic` only on failures. `details_sanitized` is typed `Any | None`, which conveys nothing.

For the return type of the package's public entry point, consumed by six modules, this leaves callers guessing.

**Recommendation:** document every field and state which run modes populate it. Consider splitting multi-period-only fields into a nested object so the shape reflects the two modes, and give `details_sanitized` a real type.

### ④ Heavy defensive exception swallowing in the public API — Medium

`api.py` has **17 `try` blocks**, **12 `except Exception`**, and **4 that silently `pass`** (`:251`, `:614`, `:677`, `:722`). Eight blocks are marked `# pragma: no cover`, so they're excluded from coverage as well as from failing.

Several are labelled "best-effort" (logging, metadata attachment), which is a reasonable intent — a logging failure shouldn't abort a simulation. But at this density, in the function every consumer depends on, the aggregate effect is that a broad class of internal failures produces a `RunResult` that looks successful with quietly missing fields. Combined with ③ (optional fields with no documented population rules), a caller can't distinguish "this field doesn't apply to this run mode" from "populating it threw and we swallowed it."

**Recommendation:** narrow the caught exception types where the failure mode is known, and for the genuinely best-effort blocks, record the failure on `RunResult` (e.g. a `warnings: list[str]` field) rather than discarding it. That keeps the non-fatal behaviour while making it observable.

### ⑤ A third `*args/**kwargs` back-compat shim — Low

`api.py:41`:

```python
def _run_analysis(*args: Any, signals_cfg=None, vol_adjust_cfg=None, **kwargs: Any) -> Any:
    """Back-compat hook for tests while wiring signals into the pipeline."""
```

Same pattern already flagged in `pipeline.py` (binding shims) and `multi_period/engine.py` (`_run_analysis`, also `*args/**kwargs`, also justified by test monkeypatching). This is the third, and notably all three wrap the *same* underlying call into the analysis pipeline.

Three untyped shims around one boundary, each existing so tests can patch it, is a testing-seam problem rather than three independent code-style issues.

**Recommendation:** address these together — one explicit injection point for the analysis callable would let all three take real signatures.

### ⑥ `api_server` mutates a private framework attribute — Low

`api_server/__init__.py:94`:

```python
request._body = body
```

The middleware reads the request body to inspect it, then writes it back onto Starlette's private `_body` attribute so downstream handlers can re-read it. It works, and the comment explains the intent ("Preserve the body for downstream request parsing"), but it depends on a Starlette implementation detail that isn't part of its public API and can change across versions.

**Recommendation:** note the Starlette version assumption in a comment, or move the risk check into the endpoint handlers where the parsed body is already available — which ② would do anyway.

---

## Verdict

`tool_layer.py` is the strongest module here and an outlier for the codebase generally — path sandboxing with explicit traversal rejection, secret redaction before logging, and rate limiting are all present and done properly. `api_server/` is appropriately small and uses current FastAPI idioms.

The concerns are concentrated in `api.py`. It's a 356-line entry point behind six consumers, returning a 15-field dataclass that documents five of them, with a dozen broad exception handlers of which four discard silently. None of those is a defect on its own; together they make the package's public contract hard to reason about — a caller cannot tell from the signature, the docstring, or the result which fields to expect or whether anything was quietly skipped.

② is the one I'd fix first despite being smaller work: it's a security control duplicated across two packages, with an in-code comment asking humans to keep the copies aligned and nothing verifying that they are. Then ③ and ④ together, since they compound — documenting the fields is most of the work of deciding which silent failures need surfacing. ① is the larger refactor and gets easier once ④ clarifies what each block is actually for.
