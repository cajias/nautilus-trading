# PR 8.5 Scope Tracker

A hygiene/chore PR to batch small corrections that accumulated during sub-project A's main refactor PRs. Each item below has a traceable origin so Planner/Worker can reconstruct intent when PR 8.5 gets drafted.

**Status:** IN PROGRESS as of 2026-04-20. Branch `subproject-a/pr8.5-hygiene-sweep` off `origin/main@2e62b40` (PR #18 merge, closing PR 8 / sub-project A). 10 active items after 8.5 dropped.

**Numbering note:** 8.1 and 8.2 belong to PR 8 proper (resolving the dynamic import in `cli/live.py` — plan line 3003+). PR 8.5 items start at 8.3.

---

## Items (in numeric order)

### 8.3 — ruff sweep (F401 unused imports + F841 unused locals)

**Origin:** dead-code audit (Task #16, completed). Audit agent flagged unused imports / unused locals across the repo; held over because sub-project A's PR whitelists didn't authorize cross-file sweeps.

**Scope:** At PR 8.5 open, re-run `uv run ruff check --select F401,F841 .` to get a fresh inventory — the numbers from Task #16 (17 auto-fix + 3 manual) may have drifted across subsequent PRs. Apply `--fix` for the auto-fixable ones; review the manual ones individually.

**Why:** These are CI-clean under current config (F401/F841 aren't in the default ruleset for this repo) but they clutter diffs and hint at dead branches. Cleanup is low-risk but broad-touch, so it got deferred.

---

### 8.4 — Pin pytest temp dir + gitignore

**Origin:** user prompt 2026-04-19 ("why not remove such tmp directories?"). Root cause: no `--basetemp` set in `nautilus/pyproject.toml:72` (`addopts`), so pytest drops `pytest-of-<user>/` at cwd.

**Scope:**
- Edit `nautilus/pyproject.toml:72` — add `--basetemp=./.pytest-tmp` to `addopts`.
- Edit `.gitignore` — add `pytest-of-*/` and `.pytest-tmp/`.
- Verify: run `uv run pytest` from `nautilus/`, confirm temp artifacts land under `./.pytest-tmp/` and `pytest-of-*/` is no longer created at cwd.

**Why:** Clean working tree after test runs. Currently `git status` always shows the untracked `pytest-of-rc/` dir post-run.

---

### 8.5 — `patched_round_config` fixture fix (4 call sites) — **SUPERSEDED BY Task #21 (2026-04-20)**

> **Dropped from PR 8.5 scope.** Task #21 (queued, blocked on PR 8.5 merge) will delete `tests/competition/test_timi_orchestrator.py` wholesale as part of removing `competition/` + `tests/competition/` + `strategies/crypto/hybrid_sma_r10.py`. Fixing the fixture in a file about to be deleted is pure churn. Item preserved below for historical traceability; do not action in PR 8.5.
>
> **Bonus side-effect:** the pre-existing `tests/competition/test_timi_orchestrator.py` collection error (1 error observed during PR 8 baseline, unrelated to PR 8's scope) also self-resolves when Task #21 deletes the file.

**Origin:** test-suite hygiene observation during PR 3 loop.

**Scope:** File `tests/competition/test_timi_orchestrator.py` — 4 sites use a stale fixture pattern. Worker should `grep -n "patched_round_config" tests/competition/test_timi_orchestrator.py` to confirm the sites before editing, then apply the updated fixture consistently across all 4.

**Why:** Keeps competition tests aligned with the current fixture conventions established in later PRs.

---

### 8.6 — Reinstate `test_run_backtest_end_to_end_ema_cross` smoke test

**Origin:** `docs/superpowers/deferred/post-refactor-tasks.md` — "Reinstate `test_run_backtest_end_to_end_ema_cross`" section. Task list item #7 tracks this.

**Scope:** Restore the smoke test as drafted in `docs/superpowers/plans/2026-04-17-subproject-a-implementation.md` Task 1.6 — `test_run_backtest_end_to_end_ema_cross`. Assertions `len(results) == 1` and `results[0].elapsed_time >= 0` should pass against the existing `crypto_catalog_path` fixture (Bar-only catalog) after PR 5's builder registry landed the dispatch-on-data-type refactor.

**Why:** End-to-end coverage was deferred from PR 1 because the QuoteTick hardcode at `runner.py:79` blocked Bar-fixture runs. PR 5 (builder registry) resolved the blocker.

**Acceptance:** Test passes with `@pytest.mark.integration` marker.

---

### 8.7 — mypy `tests/` scope errors (3 sites)

**Origin:** `docs/superpowers/deferred/post-refactor-tasks.md` — "Clean up `mypy tests/` scope errors" section.

**Scope:**
- `nautilus/tests/test_data_providers.py:14` — `Cannot instantiate abstract class "DataProvider"`. Fix: instantiate a concrete test double (subclass implementing `name` + `ensure_catalog`) rather than the ABC.
- `nautilus/tests/test_backtest_runner.py:32` — `Item "None" of "BacktestEngineConfig | None" has no attribute "strategies" [union-attr]`. Fix: `assert config.engine is not None` before `.strategies` access, or restructure the assertion.
- `nautilus/tests/test_backtest_runner.py:58` — same error as `:32`.

**Note on file paths:** Task 6.4 moved these test files to top-level `tests/` (verify paths before editing — `nautilus/tests/` no longer exists). The errors themselves carry over.

**Acceptance:** `cd nautilus && uv run mypy src/ tests/` exits 0. Future Briefs may then restore the broader `mypy src/ tests/` gate.

---

### 8.8 — Kronos module docstring rewrites

**Origin:** PR #14 Copilot feedback (2026-04-19), captured in `docs/superpowers/deferred/post-refactor-tasks.md`.

**Scope:**
- `strategies/crypto/kronos/backtest.py:1` — current reads "thin composition of kronos/backtest_config.py builders" (ambiguous). Reword to accurately describe the runner script, e.g., "Runner script that composes `kronos/backtest_config.py` builders into a BacktestEngine invocation."
- `strategies/crypto/kronos/_fetch_binance.py` — current describes module as "pure conversion helper" but performs network I/O (Binance REST calls). Reword to reflect fetch-and-convert, e.g., "Fetches OHLCV data from the Binance public REST API and converts it to NautilusTrader Bar objects."

**Acceptance:** Docstrings reworded, `ruff check` clean, no other changes.

---

### 8.9 — Kronos `try/finally engine.dispose()`

**Origin:** PR #14 Copilot feedback (2026-04-19), captured in `docs/superpowers/deferred/post-refactor-tasks.md`.

**Scope:** Wrap `engine.run()` in `try/finally: engine.dispose()` in `strategies/crypto/kronos/backtest.py`. Exact location: the `main()` override at lines 105-125 — currently calls `self.run(engine)` → `self.print_results(results)` which disposes; a mid-run exception skips dispose and leaks engine resources.

**Why:** Not a regression (pre-refactor code had the same leak), but the fix is correct. Team-lead deferred through PR 4/5/6/7 because each PR would potentially restructure this file; now that kronos refactoring has settled, PR 8.5 is the right home.

**Acceptance:** Exception path covered; existing unit tests still pass; `ruff check` clean.

---

### 8.10 — Drop default `main()` from `BacktestRunner` ABC (Option D)

**Origin:** Task 6.5 CANCELLED at 2026-04-19T~19:00Z when PR #16 was merged as-is. Full Brief preserved in `.agent/history/task-6.5-CANCELLED-pre-merge.md`.

**Scope:** Delete the current `main()` body in `nautilus/src/nautilus_trading/backtest/runner_base.py:37-54`. Replace with `@abstractmethod def main(self) -> None: ...`. Remove the `from nautilus_trader.backtest.engine import BacktestEngine` import (only used in the deleted body). Update class docstring to drop "Default composition: ..." section.

**Why:** PR #16 Copilot Finding #3 (the `engine.add_venue(**venue.__dict__)` brittleness). Option D eliminates the contract rather than patching around it. Both concrete subclasses (`EMABacktestRunner`, `KronosBacktestRunner`) already override `main()`, so no subclass changes needed.

**Absorbs previously-separate item — "falsy-check fix":** An earlier planning note tracked a standalone fix for `runner_base.py:48` (the `if engine_cfg else BacktestEngine()` truthiness bug — empty dict silently gets replaced with default config). Verified 2026-04-19 against the current source: line 48 exists exactly as described, and deleting the entire default `main()` body under Option D deletes line 48 as a side effect. No separate item needed — 8.10's deletion is the fix.

**Test fallout:** `tests/test_runner_base.py:45-77` (`test_main_calls_lifecycle_in_order`) constructs a concrete subclass without overriding `main()`. Must be either deleted OR rewritten as `test_main_is_abstract` using `pytest.raises(TypeError)`. Also: add `"main"` to the method-existence tuple at `tests/test_runner_base.py:15-19`.

---

### 8.11 — Characterization test: `KronosBacktestRunner.main()` honors empty `engine_cfg`

**Origin:** Task 6.5 CANCELLED. Full test skeleton preserved in `.agent/history/task-6.5-CANCELLED-pre-merge.md`.

**Scope:** New file `tests/test_kronos_backtest_runner.py`. Single test `test_kronos_runner_main_passes_empty_engine_cfg` that stubs `BacktestEngine`, monkeypatches `runner.build_config()` to return `{"engine_cfg": {}, ...}`, and asserts `recorded["config"] == {}` (i.e. empty dict reaches the engine constructor, doesn't get silently dropped by a truthiness check).

**Why:** PR #16 Copilot Finding #4 — regression guard anchoring on the one class that still composes `BacktestEngine(config=config["engine_cfg"])` via direct dict access.

---

### 8.12 — Plan-doc fix: stale helper names in PR 7 section

**Origin:** Task 7.3 Brief (2026-04-19T19:32Z). Identified while drafting Brief against plan lines 2928-2934.

**Scope:** Edit `docs/superpowers/plans/2026-04-17-subproject-a-implementation.md` lines 2928-2934. Replace the illustrative import block:
```python
from strategies.crypto._grid_math import (
    bucket_price_into_level,    # STALE — no such function
    calibration_coverage,        # STALE
    compute_grid_levels,         # STALE
    half_kelly_fraction,         # STALE
)
```
with the actual names landed in commit 91c83d0 (Task 7.2):
```python
from strategies.crypto._grid_math import (
    compute_atr_adjusted_step,
    compute_calibration_coverage,
    compute_kelly_size,
    compute_uniform_grid_levels,
)
```

**Why:** Plan was written before Task 7.2 landed; illustrative names weren't updated. Future re-readers shouldn't chase phantom function names.

---

### 8.13 — Plan-doc fix: unrealistic `<400 LOC` target on `timesfm_grid.py`

**Origin:** Task 7.3 Brief (2026-04-19T19:32Z). Plan line 2946-2952 sets `wc -l` expectation to `<400`.

**Scope:** Edit `docs/superpowers/plans/2026-04-17-subproject-a-implementation.md` lines 2946-2952. Current text: "Expected: < 400. If not, review whether any additional pure function can be extracted — but don't force it." Change to: "Record `wc -l`. Expected range: ~515-525 after lifting the 4 helpers (538 baseline minus ~15-20 LOC). The original `<400` target was aspirational; achieving it would require structural changes beyond PR 7's scope and is deferred to a future LOC-reduction task if/when a clean extraction seam emerges."

**Why:** Realistic savings from lifting just the 4 identified helpers ≈ 15-20 LOC. The original `<400` target implied structural refactoring that would have ballooned PR 7's scope. Team-lead concurred on 2026-04-19 that `<400` should not be a gate.

---

## Related but NOT PR 8.5 items

- **Task #17 — Round-named files audit** (`*_r10`, per-round strategies, `competition/archive`). Pending user go-ahead. Discovery audit that may *feed into* 8.5 or a later PR, but is not itself part of 8.5.

---

## When to open PR 8.5

After PR 8 merges to main (sub-project A's final structural PR). PR 8.5 is explicitly a hygiene/chore PR — no behavior changes, only corrections + test-only additions + doc fixes.

## Suggested format for future additions

```
### 8.NN — <one-line title>

**Origin:** <task ref or commit hash + date>

**Scope:** <what to change, with file:line where possible>

**Why:** <the triggering reason>
```
