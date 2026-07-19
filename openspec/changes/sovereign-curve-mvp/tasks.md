# Tasks: sovereign-curve-mvp — Argentine Sovereign Bond Curve Analytics

## Review Workload Forecast

| Field | Value |
|-------|-------|
| Estimated changed lines | ~3,000–3,800 (9 slices × ~300–420 lines: code + golden tests + fixtures + YAML data) |
| 400-line budget risk | High |
| Chained PRs recommended | Yes |
| Suggested split | PR1 → PR2 → PR3 → PR4 → PR5 → PR6 → PR7 → PR8 → PR9 (sequential, dependency-ordered) |
| Delivery strategy | auto-chain |
| Chain strategy | pending — user has not chosen; recommend feature-branch-chain given the strict dependency chain (domain → cashflows → adapters → services → dashboard); orchestrator resolves at apply time |

Decision needed before apply: No
Chained PRs recommended: Yes
Chain strategy: pending
400-line budget risk: High

### Suggested Work Units

| Unit | Goal | Likely PR | Focused test command | Runtime harness | Rollback boundary |
|------|------|-----------|----------------------|-----------------|-------------------|
| 1 | Reproducible toolchain, CI, ADRs | PR1 | `uv run ruff check . && uv run mypy curva_soberanos` | N/A — config-only, no runtime behavior yet | Remove `pyproject.toml`, `.github/workflows/ci.yml`, `docs/decisions/*`; nothing depends on it |
| 2 | Domain contracts (9 frozen dataclasses incl. `RemSnapshot`) | PR2 | `uv run pytest tests/unit/domain/test_models.py -v` | N/A — pure dataclasses, unit tests are the harness | Delete `domain/models.py` + test; unused by anything else yet |
| 3 | Bond-math core A: accrued interest + YTM | PR3 | `uv run pytest tests/unit/domain/bondmath/test_accrued.py tests/unit/domain/bondmath/test_ytm.py -v` | N/A — pure functions; golden tests are the harness | Delete `accrued.py`, `ytm.py`, tests, golden fixtures |
| 4 | Bond-math core B: duration, CER, spread, breakeven | PR4 | `uv run pytest tests/unit/domain/bondmath -v` | N/A — pure functions | Delete `duration.py`, `cer.py`, `spread.py`, `breakeven.py` + tests |
| 5 | Static cashflow dataset (schema, store, AL30/GD30 YAML) | PR5 | `uv run pytest tests/unit/cashflows -v` | `uv run python -c "from curva_soberanos.cashflows.store import load_all; load_all()"` — confirms real YAML parses | Delete `cashflows/` module + `data/cashflows/*.yaml`; nothing wired yet |
| 6 | Adapters A: HTTP/SSL client, data912, BCRA | PR6 | `uv run pytest tests/unit/adapters/test_http.py tests/unit/adapters/test_raw_schemas.py tests/integration/test_data912.py tests/integration/test_bcra.py -v` | Manual apply-time check against live `api.bcra.gob.ar` to confirm bundled-CA SSL fix (not automated; live network excluded from test suite) | Delete `adapters/http.py`, `raw_schemas.py`, `data912.py`, `bcra.py` + fixtures/tests |
| 7 | Adapters B: UST par curve, REM (best-effort) | PR7 | `uv run pytest tests/integration/test_ust.py tests/integration/test_rem.py -v` | Manual apply-time check hitting live UST feed + REM endpoint once to confirm format (documented, not automated) | Delete `adapters/ust.py`, `rem.py` + fixtures/tests |
| 8 | Services: curve composition + freshness | PR8 | `uv run pytest tests/unit/services -v` | `uv run python -c "from curva_soberanos.services.curve_service import build_curve"` against fixture-backed adapters | Delete `services/curve_service.py`, `freshness.py` + tests; adapters/domain unaffected |
| 9 | Dashboard + final polish | PR9 | `uv run pytest tests/unit/dashboard -v` | `uv run streamlit run streamlit_app.py` — manual visual check of curves/table/spread/breakeven/disclosure | Delete `dashboard/` module + repo-root shim; services layer unaffected |

---

## Phase 0: Bootstrap & Tooling (PR1)

- [ ] 0.1 Create `pyproject.toml` (Python 3.12; deps: streamlit, httpx, pydantic, pyyaml, numpy, scipy, pandas; dev: pytest, ruff, mypy) — design §4.6
- [ ] 0.2 Init `uv` env (`uv sync`), add `.python-version`
- [ ] 0.3 Configure ruff (line-length 100; pycodestyle/pyflakes/isort/bugbear/comprehensions) in `pyproject.toml`
- [ ] 0.4 Configure mypy strict on `curva_soberanos/`, enable pydantic plugin
- [ ] 0.5 Configure pytest (`tests/unit`, `tests/integration`, `tests/fixtures`), coverage target ≥80%
- [ ] 0.6 Scaffold package dirs per design §1.1 (`domain/`, `domain/bondmath/`, `adapters/`, `cashflows/`, `services/`, `dashboard/`, `dashboard/components/`) with `__init__.py`
- [ ] 0.7 Scaffold `data/cashflows/`, `data/certs/`, `data/cache/` (cache gitignored)
- [ ] 0.8 Add `.gitignore` (`data/cache/`, `__pycache__`, `.venv`)
- [ ] 0.9 Add `.github/workflows/ci.yml`: `uv sync`, `ruff check`, `ruff format --check`, `mypy`, `pytest`
- [ ] 0.10 Extract ADR-001..005 into `docs/decisions/0001-hexagonal-lean-layout.md` … `0005-project-owned-bond-math.md` from design §5
- [ ] 0.11 Add root `README.md` stub (purpose, run instructions placeholder)
- [ ] Checkpoint: `uv sync && uv run ruff check . && uv run mypy curva_soberanos && uv run pytest` green

## Phase 1: Domain Models (PR2)

- [ ] 1.1 RED `tests/unit/domain/test_models.py`: all 9 frozen dataclasses (`Cashflow`, `CashflowSchedule`, `BondPrice`, `YieldCurvePoint`, `CerValue`, `BondMetrics`, `DataAsOf`, `CurveArtifact`, **`RemSnapshot`**) construct, are frozen/slotted, raise on mutation
- [ ] 1.2 GREEN implement `domain/models.py` per design §2.1, including `RemSnapshot` (survey_date, forecast tenor/value points, unofficial-source label) — gap not defined in design, resolved here from rem-ingestion spec §Unofficial Source Labeling
- [ ] 1.3 Verify `uv run mypy curva_soberanos/domain/models.py` strict clean

## Phase 2: Bond-Math Core A — Accrued & YTM (PR3)

- [ ] 2.1 RED `test_accrued.py`: accrued proportional/non-negative between coupons; dirty = clean + accrued (bond-math §Dirty Price and Accrued Interest)
- [ ] 2.2 GREEN implement `domain/bondmath/accrued.py`
- [ ] 2.3 RED `test_ytm.py`: golden AL30/GD30 fixture matches expected yield within 1e-6; out-of-bracket price raises explicit error (bond-math §YTM via Root-Finding, both scenarios)
- [ ] 2.4 GREEN implement `domain/bondmath/ytm.py` (brentq primary, Newton fallback)
- [ ] 2.5 Author `tests/fixtures/golden_al30.json`, `golden_gd30.json` with documented known-market YTM/duration anchors (design §6 risk mitigation)

## Phase 3: Bond-Math Core B — Duration, CER, Spread, Breakeven (PR4)

- [ ] 3.1 RED `test_duration.py`: modified duration golden-value scenario at fixture YTM
- [ ] 3.2 GREEN implement `duration.py` (numerical derivative, bump=1e-4)
- [ ] 3.3 RED `test_cer.py`: schedule scaled by CER_actual/CER_emision before yield; CER_actual unavailable → explicit unavailable result (bond-math §CER Real-Yield Adjustment, both scenarios)
- [ ] 3.4 GREEN implement `cer.py`
- [ ] 3.5 RED `test_spread.py`: spread = YTM − UST yield; missing/invalid UST → unavailable (bond-math §Spread vs UST, both scenarios)
- [ ] 3.6 GREEN implement `spread.py`
- [ ] 3.7 RED `test_breakeven.py`: breakeven = hard-USD YTM − CER real yield
- [ ] 3.8 GREEN implement `breakeven.py`
- [ ] 3.9 RED `test_determinism.py`: repeated calls bit-identical (bond-math §Deterministic, Golden-Value Testability)
- [ ] 3.10 Verify `uv run pytest tests/unit/domain --cov=curva_soberanos.domain --cov-report=term-missing` — near-full coverage

## Phase 4: Cashflow Dataset (PR5)

- [ ] 4.1 RED `test_schema.py`: valid record loads; missing field/negative amortization/non-chronological date rejected with identifying error (cashflow-dataset §Schema Validation)
- [ ] 4.2 GREEN implement `cashflows/schema.py` (pydantic loader/validator)
- [ ] 4.3 RED `test_store.py`: CER-linked bond requires positive `CER_emision`; hard-dollar bond doesn't require it; schedule sums to 100 nominal (cashflow-dataset §CER Base Value, §Static Versioned Schedule Storage)
- [ ] 4.4 GREEN implement `cashflows/store.py`
- [ ] 4.5 **MANUAL SOURCING** (explicit, largest correctness risk — design §6): author `data/cashflows/AL30.yaml` and `GD30.yaml` from MECON 2020 restructuring prospectus / BYMA especie sheets, full coupon+amortization schedule, `cer_base: null`, `source` + `last_verified` fields
- [ ] 4.6 Author `data/cashflows/_manifest.yaml` (dataset_version, ticker list, generated_notes)
- [ ] 4.7 Cross-check AL30/GD30 loaded schedules against golden fixtures from 2.5

## Phase 5: Adapters A — HTTP/SSL, data912, BCRA (PR6)

- [ ] 5.1 **OBTAIN & VERIFY** (explicit apply-time task, ADR-004): download BCRA intermediate CA chain to `data/certs/bcra_chain.pem`; verify handshake against `api.bcra.gob.ar` succeeds with `verify=<path>`, never `verify=False`
- [ ] 5.2 RED `test_http.py`: SSL policy uses bundled CA + certifi baseline; `BCRA_INSECURE_SSL=1` opt-in logs loud WARNING, off by default, never silently retries unverified (bcra-ingestion §TLS, both scenarios)
- [ ] 5.3 GREEN implement `adapters/http.py` (shared client, timeouts, disk cache, SSL policy)
- [ ] 5.4 RED `test_raw_schemas.py`: pydantic models reject malformed/missing-field data912 and BCRA payloads
- [ ] 5.5 GREEN implement `adapters/raw_schemas.py`
- [ ] 5.6 Record fixtures `tests/fixtures/data912_live_arg_bonds.json`, `bcra_cer_series.json`
- [ ] 5.7 RED `tests/integration/test_data912.py` (fixture-driven): typed fetch w/ as-of timestamp; malformed record rejected, valid ones still processed; staleness within/exceeds threshold; unreachable → explicit unavailable (bond-price-ingestion, 4 scenarios)
- [ ] 5.8 GREEN implement `adapters/data912.py`
- [ ] 5.9 RED `tests/integration/test_bcra.py` (fixture-driven): typed/ordered CER+FX series; exact T-10 business-day value or explicit error; malformed rejected; timeout → unavailable (bcra-ingestion, 4 scenarios)
- [ ] 5.10 GREEN implement `adapters/bcra.py`

## Phase 6: Adapters B — UST, REM (PR7)

- [ ] 6.1 **VERIFY ENDPOINT** (explicit apply-time task, ADR-003): confirm exact US Treasury daily par yield curve feed URL/format at home.treasury.gov; document in `adapters/ust.py`; FRED documented as fallback plan if unusable
- [ ] 6.2 RED `tests/integration/test_ust.py` (fixture-driven): typed, validated par-yield points from recorded feed sample
- [ ] 6.3 GREEN implement `adapters/ust.py`
- [ ] 6.4 RED `tests/integration/test_rem.py` (fixture-driven): successful fetch tagged unofficial/best-effort; unreachable/timeout → unavailable, no exception, pipeline unaffected; malformed → rejected, falls back to unavailable (rem-ingestion, all 4 scenarios)
- [ ] 6.5 GREEN implement `adapters/rem.py`
- [ ] 6.6 Record fixtures `tests/fixtures/ust_par_yields.csv`, `rem_forecast.json`

## Phase 7: Services Layer (PR8)

- [ ] 7.1 RED `test_freshness.py`: `DataAsOf` aggregates `fetched_at`/`payload_as_of`/`is_official`/`is_stale` per source
- [ ] 7.2 GREEN implement `services/freshness.py`
- [ ] 7.3 RED `test_curve_service.py`: universe = intersect(data912 tickers, cashflow store tickers); missing-schedule ticker excluded+recorded; matured ticker excluded; CER adjustment applied per bond before yield; graceful degrade when BCRA/UST/REM unavailable (`CurveArtifact.rem = None`) — bond-price-ingestion §Universe Derivation, bond-math §CER, rem-ingestion §Graceful Degradation
- [ ] 7.4 GREEN implement `services/curve_service.py` (compose fetch → load → compute → `CurveArtifact`)
- [ ] 7.5 Verify `uv run pytest tests/unit/services -v`

## Phase 8: Dashboard & Final Polish (PR9)

- [ ] 8.1 RED `tests/unit/dashboard/test_components.py`: curves render w/ available points; table lists exactly universe bonds; spread/breakeven shown w/ REM labeled; breakeven shows "unofficial REM unavailable" indicator when `rem=None`; disclosure section always present; unavailable source shows explicit indicator, never stale-as-fresh (dashboard, all 6 requirements)
- [ ] 8.2 GREEN implement `dashboard/components/` (chart/table render helpers)
- [ ] 8.3 GREEN implement `dashboard/streamlit_app.py`: imports `services/` only; `st.cache_data(ttl=...)`; renders curves/table/spread/breakeven/methodology-disclosure footer
- [ ] 8.4 Add repo-root `streamlit_app.py` shim importing `curva_soberanos.dashboard.streamlit_app` (design §4.8)
- [ ] 8.5 Manual runtime smoke check: `uv run streamlit run streamlit_app.py` — confirm all sections render, disclosure footer visible, graceful degradation if a source is offline
- [ ] 8.6 Update `README.md`: run instructions, data sources, disclaimer, link to `docs/decisions/`
- [ ] 8.7 Final CI verification: `uv sync && uv run ruff check . && uv run ruff format --check . && uv run mypy curva_soberanos && uv run pytest --cov=curva_soberanos --cov-report=term-missing` — ≥80% coverage, bondmath near-full
