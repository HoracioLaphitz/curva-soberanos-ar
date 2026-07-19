# Design: sovereign-curve-mvp — Argentine sovereign bond curve analytics

Status: DRAFT
Date: 2026-07-18
Change name: `sovereign-curve-mvp`
Project: `curva-soberanos-ar`
Inputs: `proposal.md` (§4 deferred decisions), `explore.md`, Engram `sdd/curva-soberanos-ar/proposal`

This document resolves every architectural decision deferred in proposal §4 and
records ADR-style entries for the ones that are expensive to reverse. It defines
the HOW at the architectural level only; concrete implementation steps belong to
`sdd-tasks`.

Non-negotiable constraints carried from context:
- Strict TDD: the bond-math core must be **pure** (no I/O, no network, no clock)
  so golden-value tests drive it deterministically.
- The dashboard reads computed artifacts through a **service layer**; UI code
  never calls external APIs directly.
- Validate-at-boundary: every third-party response is untrusted and is validated
  and normalized at the ingestion edge before entering compute logic.
- All artifacts in English, neutral register. No secrets required (all sources
  are public / no-auth).

---

## 1. Architecture overview

Pattern: **hexagonal-lean** (ports-and-adapters, trimmed for a single-process
MVP). Four concentric responsibilities, dependencies point inward only:

```
                +---------------------------------------------+
                |                dashboard/                   |  (UI, Streamlit)
                |   reads artifacts only, never adapters      |
                +----------------------+----------------------+
                                       | calls
                +----------------------v----------------------+
                |                 services/                   |  (application layer)
                |   orchestrates: fetch -> load -> compute    |
                +------+----------------+-----------------+----+
                       |                |                 |
         +-------------v----+   +-------v--------+   +----v-------------+
         |   adapters/      |   |  cashflows/    |   |    domain/       |
         |  (I/O, untrusted |   |  static store  |   |  PURE core       |
         |   -> validated)  |   |  YAML -> model |   |  bond-math, no   |
         |  data912 BCRA    |   |                |   |  I/O, no clock   |
         |  REM UST http    |   |                |   |                  |
         +------------------+   +----------------+   +------------------+
```

Dependency rule (enforced by layering and by mypy import discipline):
- `domain/` imports nothing from `adapters/`, `cashflows/`, `services/`, or
  `dashboard/`. It depends only on the stdlib + `numpy`/`scipy` for math.
- `adapters/` and `cashflows/` may import `domain/` (to emit domain models) but
  not each other, not `services/`, not `dashboard/`.
- `services/` imports `adapters/`, `cashflows/`, and `domain/`.
- `dashboard/` imports `services/` only.

This keeps the core deterministic and unit-testable independent of live network
data, and guarantees the UI-never-calls-APIs constraint structurally rather than
by convention.

### 1.1 Package layout

```
curva_soberanos/                 # importable package (src-layout)
  domain/                        # PURE — no I/O, no network, no datetime.now()
    models.py                    # frozen dataclasses (domain contracts)
    bondmath/
      ytm.py                     # IRR / root-finding (brentq, Newton fallback)
      duration.py                # modified duration via numerical price derivative
      accrued.py                 # settlement accrued interest
      cer.py                     # CER real-yield adjustment (CER_actual/CER_emision)
      spread.py                  # spread vs UST (simple yield differential)
      breakeven.py               # inflation breakeven (hard-USD YTM vs CER real yield)
  adapters/                      # I/O edge — untrusted -> validated -> domain
    http.py                      # shared client: SSL policy, timeouts, disk cache
    raw_schemas.py               # pydantic v2 models for raw API payloads
    data912.py                   # bond prices (primary)
    byma.py                      # bond prices (fallback, non-blocking for MVP)
    bcra.py                      # CER + FX + monetary stats
    rem.py                       # REM expectations (unofficial, best-effort)
    ust.py                       # US Treasury par yield curve
  cashflows/
    store.py                     # loads data/cashflows/*.yaml -> domain schedules
    schema.py                    # pydantic loader/validator for the YAML files
  services/
    curve_service.py             # composes fetch + load + compute -> artifacts
    freshness.py                 # DataAsOf assembly and propagation
  dashboard/
    streamlit_app.py             # UI entrypoint; imports services only
    components/                  # chart/table render helpers (pure of I/O)
data/
  cashflows/                     # static versioned dataset (AL30.yaml, GD30.yaml, ...)
  cashflows/_manifest.yaml       # index + dataset version
  certs/bcra_chain.pem           # bundled BCRA intermediate CA chain (ADR-004)
  cache/                         # local dev disk cache (gitignored)
docs/
  decisions/                     # ADR-001..ADR-005 (extracted from §5 below)
tests/
  unit/                          # pure-core golden tests, no network
  integration/                   # adapters against recorded fixtures, no live net
  fixtures/                      # committed recorded API payloads
```

`streamlit_app.py` at the package root or exposed via a thin repo-root
`streamlit_app.py` shim for Streamlit Community Cloud discovery (see §4.8).

---

## 2. Typed contracts between layers

Two distinct typing technologies, chosen per layer by purpose:

| Layer | Technology | Why |
|---|---|---|
| Ingestion edge (`adapters/raw_schemas.py`, `cashflows/schema.py`) | **pydantic v2** | Untrusted external data must be validated (types, ranges, required fields, coercion) at the boundary. pydantic gives declarative validation + clear error surfaces. |
| Pure core + inter-layer artifacts (`domain/models.py`) | **frozen `@dataclass(frozen=True, slots=True)`** | The core must stay dependency-light, deterministic, hashable, and free of validation/I/O concerns. Frozen dataclasses are immutable (matches the immutability rule), fast, and trivial to construct in golden tests without a validation runtime. |

Decision: **pydantic at the edges, frozen dataclasses in the core.** Adapters
own the pydantic→domain mapping; nothing downstream of an adapter ever sees a
pydantic model. This is recorded as **ADR-001**.

### 2.1 Domain models (contracts)

Frozen dataclasses, all amounts per 100 nominal value (VN) unless noted:

```python
# domain/models.py  (illustrative signatures — not implementation)

@dataclass(frozen=True, slots=True)
class Cashflow:
    payment_date: date
    coupon: float          # coupon payment per 100 VN on this date
    amortization: float    # principal repaid per 100 VN on this date

@dataclass(frozen=True, slots=True)
class CashflowSchedule:
    ticker: str
    currency: str          # "USD" (hard-dollar) | "ARS-CER"
    law: str | None        # "NY" | "AR" (informational)
    issue_date: date
    cer_base: float | None # CER_emision — required for CER bonds, None otherwise
    flows: tuple[Cashflow, ...]

@dataclass(frozen=True, slots=True)
class BondPrice:
    ticker: str
    clean_price: float
    source: str            # "data912" | "byma"
    as_of: datetime        # UTC, from the source payload or fetch time

@dataclass(frozen=True, slots=True)
class YieldCurvePoint:
    tenor_years: float
    par_yield: float       # decimal, e.g. 0.0432

@dataclass(frozen=True, slots=True)
class CerValue:
    date: date
    value: float

@dataclass(frozen=True, slots=True)
class BondMetrics:
    ticker: str
    currency: str
    settlement: date
    price: float
    ytm: float                 # nominal for USD bonds; real for CER bonds
    modified_duration: float
    tenor_years: float
    spread_vs_ust_bps: float | None
    breakeven_inflation: float | None

@dataclass(frozen=True, slots=True)
class DataAsOf:
    # one per source, aggregated per artifact for UI disclosure
    source: str
    fetched_at: datetime       # UTC
    payload_as_of: datetime | None
    is_official: bool
    is_stale: bool
    note: str | None           # e.g. "educational data, ~2h cache"

@dataclass(frozen=True, slots=True)
class CurveArtifact:
    hard_dollar: tuple[BondMetrics, ...]
    cer: tuple[BondMetrics, ...]
    rem: RemSnapshot | None    # None => degrade gracefully in UI
    as_of: tuple[DataAsOf, ...]
```

`CurveArtifact` is the single object the service layer hands to the dashboard.
It is fully serializable and fully computed — the UI does no computation beyond
formatting.

### 2.2 Core function contracts (pure)

All bond-math functions are pure: `inputs -> value`, no I/O, no `datetime.now()`
(settlement date is always passed in). This is what golden tests bind to.

```python
# domain/bondmath — illustrative
def price_from_yield(schedule, settlement, y) -> float: ...
def ytm(schedule, settlement, dirty_price) -> float: ...          # brentq on [ -0.5, 5.0 ]
def modified_duration(schedule, settlement, y, *, bump=1e-4) -> float: ...
def cer_adjust(schedule, cer_actual, cer_base) -> CashflowSchedule: ...  # returns new schedule
def spread_vs_ust(bond_ytm, ust_curve, tenor_years) -> float: ...  # bps, linear interp
def breakeven_inflation(hard_ytm, cer_real_ytm) -> float: ...
```

Rationale for `brentq` primary: bracketed root-finding is robust and
deterministic on monotone price-yield curves; Newton is a documented fallback
for speed when a good initial guess exists. CER adjustment returns a **new**
schedule (immutability), never mutates.

---

## 3. Data flow and integration points

```
  data912 /live/arg_bonds ──┐
  BYMA (fallback)           ├─ adapters ─ pydantic validate ─ map ─▶ BondPrice[]
  BCRA /monetarias (CER,FX) ┤                                       CerValue[]
  REM workers.dev (unoff.)  ┤                                       RemSnapshot?
  US Treasury par curve     ┘                                       YieldCurvePoint[]

  data/cashflows/*.yaml ── cashflows.store ── pydantic validate ──▶ CashflowSchedule[]

  services.curve_service:
     universe   = intersect(data912 tickers, cashflow store tickers)   # live-derived
     for bond in universe:
        sched = store[bond]
        if CER: sched = cer_adjust(sched, cer_actual(T-10), sched.cer_base)
        m = compute metrics via domain.bondmath (pure)
        m.spread = spread_vs_ust(m.ytm, ust_curve, m.tenor) if USD
        m.breakeven = breakeven_inflation(usd_ytm, cer_real_ytm) per matched tenor
     assemble DataAsOf per source
     -> CurveArtifact

  dashboard.streamlit_app:
     artifact = curve_service.build_curve(settlement=today)  # cached via st.cache_data
     render curves, per-bond tables, spreads, breakevens, REM, data-as-of footer
```

Integration point notes:
- **Bond universe is derived live** (proposal risk #3): the tradable set is the
  intersection of tickers data912 actually returns and tickers present in the
  static cashflow store. A bond with a price but no committed schedule is
  surfaced as "schedule missing" (not silently dropped); a schedule with no live
  price is omitted from the curve. This handles matured tickers (e.g. TZX26)
  without hardcoding.
- **CER convention**: `cer_actual` uses the T-10-business-day value pulled from
  BCRA (proposal §3); the lag is a named constant, not a magic number.
- **Third-party responses are untrusted**: every adapter validates shape/types
  and rejects/flags anomalies before mapping to domain models.

---

## 4. Resolved decisions (proposal §4)

### 4.1 Package layout & typed contracts — RESOLVED (ADR-001)
Hexagonal-lean, four layers, inward-only dependencies (§1). pydantic at edges,
frozen dataclasses in the core (§2). See ADR-001.

### 4.2 Static cashflow dataset schema — RESOLVED (ADR-002)
Format: **YAML, one file per bond**, plus a `_manifest.yaml` index. YAML chosen
over JSON because the data is **hand-authored from prospectus/BYMA documents**;
YAML allows inline provenance comments and is diff-friendly for manual review.
Per-bond files keep diffs small and make provenance auditable per ticker.

Per-bond file shape:

```yaml
# data/cashflows/AL30.yaml
schema_version: 1
ticker: AL30
currency: USD              # USD | ARS-CER
law: NY                    # informational
issue_date: 2020-09-04
cer_base: null             # required (float) for CER bonds, null for USD bonds
source: "MECON 2020 restructuring prospectus; BYMA especie sheet"
last_verified: 2026-07-18
flows:                     # per 100 nominal value
  - payment_date: 2026-07-09
    coupon_rate: 0.375     # coupon amount per 100 VN paid on this date
    amortization: 4.0      # principal per 100 VN repaid on this date
  - payment_date: 2027-01-09
    coupon_rate: 0.375
    amortization: 4.0
  # ...
```

`_manifest.yaml`: `dataset_version` (semver), list of included tickers, and a
`generated_notes` field. Versioning strategy: bump `dataset_version` minor on any
data correction/addition; `schema_version` per file bumps only on shape changes.
Refresh is manual (proposal risk #4) and budgeted as an explicit task. See
ADR-002. Note for tasks: `coupon_rate` field name carries the **paid amount per
100 VN**, not an annualized rate — name is kept for continuity with the
`rendimientos-ar` reference but documented to avoid ambiguity.

### 4.3 UST yield-curve source — RESOLVED (ADR-003)
Source: **US Treasury daily par yield curve** published at home.treasury.gov
(the Treasury XML/CSV feed), **no API key**. Chosen over **FRED** because FRED
requires an API key — that means secret management, which adds friction on
Streamlit Community Cloud and contradicts the "no secrets, all public" posture.
The Treasury feed is the authoritative primary source and par yields are directly
usable for the simple yield-differential spread (MVP scope, not Z-spread).
FRED is documented as a later fallback. **Verify exact endpoint URL/format at
apply time** (no web access this session). See ADR-003.

### 4.4 BCRA SSL handling — RESOLVED (ADR-004)
**Bundle the BCRA intermediate CA chain** in `data/certs/bcra_chain.pem` and pass
it as `verify=<path>` to the HTTP client; `certifi` remains the baseline trust
store. This fixes the actual root cause (an incomplete server-sent chain) without
weakening verification. **Never silent `verify=False`.** An insecure escape hatch
exists **only** as an opt-in env var `BCRA_INSECURE_SSL=1`, off by default, which
emits a loud `WARNING` log line every request and is never set in deployed
config. See ADR-004.

### 4.5 Caching / freshness — RESOLVED (design decision)
Two-tier:
- **Canonical (deployed):** `st.cache_data(ttl=...)` around service calls. This
  is the authoritative freshness mechanism because Streamlit Community Cloud has
  an **ephemeral filesystem** (a disk cache would not reliably persist across
  restarts). TTL is a named constant per source class (e.g. prices short,
  UST/REM longer).
- **Local dev convenience:** an optional JSON/parquet disk cache under
  `data/cache/` (gitignored) via `adapters/http.py`, keyed by request; JSON for
  small payloads, parquet only if a payload is large/tabular.

"Data as of" propagation: every adapter stamps `fetched_at` (UTC) and, when the
payload carries one, `payload_as_of`. `services/freshness.py` aggregates these
into the `DataAsOf` tuple on the `CurveArtifact`. The dashboard renders them in a
persistent footer / data-limitations panel, including the data912
"educational, ~2h cache, not investment-grade" note and the REM
"unofficial/best-effort" label. Staleness is a computed boolean (`fetched_at`
older than TTL), surfaced visually.

### 4.6 Quality tooling — RESOLVED (design decision)
- **uv** for env + dependency management; `pyproject.toml` single source of truth;
  Python 3.12.
- **ruff** for lint + format (replaces black/isort/flake8); ruleset includes
  pycodestyle, pyflakes, isort, bugbear, comprehensions. Line length 100.
- **mypy** in strict mode on `curva_soberanos/` (the pure core especially);
  pydantic plugin enabled for the adapter schemas.
- **pytest** with `tests/unit/` (pure-core golden tests — the TDD heart) and
  `tests/integration/` (adapters against **recorded fixtures** in
  `tests/fixtures/`). **No live network in any test.** Recorded payloads captured
  once and committed; adapters tested via `respx`/`responses` (HTTP mocking) or
  direct fixture loading. Coverage target ≥ 80%, with the bond-math core near
  full coverage.
- **CI:** minimal GitHub Actions workflow — one job: `uv sync`, `ruff check`,
  `ruff format --check`, `mypy`, `pytest`. Runs on push/PR. No deploy step (see
  §4.8).

### 4.7 REM fallback — RESOLVED (design decision)
**Document-only for MVP.** Do not build the PDF/XLSX parser. The unofficial
`bcra-rem-api.facujallia.workers.dev` is the sole structured source; the adapter
treats it as best-effort and **degrades gracefully** — on failure or absence the
`CurveArtifact.rem` is `None` and the UI shows a clear "REM source unavailable /
unofficial" state (matches proposal question #4 assumption). The manual PDF-parse
path is recorded as a documented future refinement, not MVP work.

### 4.8 Deployment — RESOLVED (design decision)
Target: **Streamlit Community Cloud**. Implications:
- **No secrets / config needed** — all sources are public/no-auth, so no
  `st.secrets`, no API keys. This is a deliberate simplicity win and reinforces
  the FRED-vs-Treasury choice (§4.3) and the no-`verify=False` SSL choice (§4.4).
- **Ephemeral filesystem** — drives the cache decision (§4.5): rely on
  `st.cache_data`, not disk persistence.
- **Repo structure** — a discoverable entrypoint. Streamlit Cloud points at a
  main script; expose `streamlit_app.py` (either at repo root as a thin shim
  importing `curva_soberanos.dashboard.streamlit_app`, or configure the app path).
  The bundled `data/cashflows/*.yaml` and `data/certs/bcra_chain.pem` ship with
  the repo and are available read-only at runtime.
- **Dependencies** — Streamlit Cloud installs from `pyproject.toml`/lock (or a
  generated `requirements.txt`). Keep the dependency set lean: streamlit, httpx
  (or requests), pydantic, pyyaml, numpy, scipy, pandas.

---

## 5. ADR entries (expensive-to-reverse)

No prior ADR convention exists in this greenfield repo. This change establishes
`docs/decisions/NNNN-title.md` (Markdown, sequential). The entries below are the
authoritative source; a task will extract each into its own file.

### ADR-001: Hexagonal-lean layout with a pure bond-math core
**Status:** Accepted · **Date:** 2026-07-18
**Context:** Strict TDD requires deterministic, network-free math; the dashboard
must not call APIs directly; external data is untrusted.
**Decision:** Four inward-only layers (domain / adapters+cashflows / services /
dashboard). Pure core with frozen dataclasses; pydantic validation only at the
ingestion edge; adapters own pydantic→domain mapping.
**Alternatives considered:**
- *Flat modules, validate everywhere:* simpler to start, but couples math to I/O
  and validation, breaks deterministic golden tests. Rejected.
- *pydantic models throughout (incl. core):* uniform, but drags a validation
  runtime into the pure core, slows golden tests, and blurs the boundary.
  Rejected.
- *Full clean/onion with abstract ports+DI container:* over-engineered for a
  single-process MVP. Rejected (YAGNI).
**Consequences:** Structural guarantee of the two hard constraints; two type
systems to learn (edge vs core) but each is purpose-fit.

### ADR-002: Static YAML per-bond cashflow dataset
**Status:** Accepted · **Date:** 2026-07-18
**Context:** No free API returns full amortization+coupon schedules; data is
manually sourced from prospectus/BYMA docs (proposal risk #4).
**Decision:** YAML, one file per bond under `data/cashflows/`, plus
`_manifest.yaml`. Per-100-VN fields, provenance + `last_verified` per file,
`schema_version` per file, `dataset_version` in the manifest.
**Alternatives considered:**
- *Single JSON manifest (rendimientos-ar style):* one file, machine-friendly, but
  no comments for provenance, larger merge-conflict surface, harder manual review.
  Rejected for authoring ergonomics.
- *SQLite/parquet:* binary, poor diff/review for hand-curated data. Rejected.
**Consequences:** Human-auditable, small diffs, clear provenance; manual refresh
is an explicit recurring task; loader must validate every file at startup.

### ADR-003: UST par yield curve from US Treasury (no key) over FRED
**Status:** Accepted · **Date:** 2026-07-18
**Context:** Spread-vs-UST needs a free UST curve; simple yield differential only
(MVP). No web access this session to confirm endpoints.
**Decision:** Use the US Treasury daily par yield curve feed (home.treasury.gov),
no API key. Par yields feed the simple differential spread. Verify the exact
endpoint/format at apply time. FRED is a documented later fallback.
**Alternatives considered:**
- *FRED API (DGS2/DGS10 …):* rich, reliable, but **requires an API key** →
  secret management + Streamlit Cloud friction, contradicting the no-secrets
  posture. Rejected as primary.
- *Hardcoded/stale curve snapshot:* trivial but not a real pipeline; undermines
  the portfolio "genuine ETL" success criterion. Rejected.
**Consequences:** Zero-secret deployment preserved; a runtime dependency on the
Treasury feed's availability and an apply-time endpoint verification task.

### ADR-004: BCRA SSL via bundled CA chain, never silent verify=False
**Status:** Accepted · **Date:** 2026-07-18
**Context:** `api.bcra.gob.ar` sends an incomplete cert chain; community wrappers
use `verify=False` (MITM exposure), which project security rules forbid.
**Decision:** Bundle the BCRA intermediate CA in `data/certs/bcra_chain.pem`,
pass as `verify=<path>` over the certifi baseline. Optional opt-in
`BCRA_INSECURE_SSL=1` escape hatch, off by default, loud per-request WARNING,
never in deployed config.
**Alternatives considered:**
- *`verify=False` (silent):* forbidden — MITM exposure. Rejected.
- *`certifi` refresh only:* does not fix a server-side incomplete chain if the
  intermediate is missing from the trust store. Kept as baseline, insufficient
  alone.
- *`truststore` (OS trust):* platform-dependent behavior on Streamlit Cloud;
  less reproducible than a bundled chain. Rejected for the deployed path.
**Consequences:** Verified TLS in all normal operation; a bundled cert to refresh
if BCRA rotates its intermediate (documented gotcha).

### ADR-005: Project-owned bond math, no heavy pricing dependency
**Status:** Accepted · **Date:** 2026-07-18
**Context:** Generic PyPI bond libs do not handle CER real-yield adjustment or
Argentine step-up conventions; readable owned math is a deliberate portfolio
signal (proposal §3).
**Decision:** Implement YTM (brentq/Newton), modified duration (numerical
derivative), accrued interest, CER adjustment, spread, and breakeven as thin,
tested numpy/scipy code in `domain/bondmath`, porting the `rendimientos-ar`
methodology. No heavy generic bond-pricing dependency.
**Alternatives considered:**
- *`jrvarma/bond_pricing` / `BONO`:* generic YTM/duration but no native CER or
  step-up handling; opaque for a portfolio piece. Rejected as core.
- *QuantLib:* powerful but heavyweight, steep, and overkill for MVP scope.
  Rejected (YAGNI).
**Consequences:** Full control + golden-testable transparency; the project owns
correctness of the math (mitigated by strict TDD golden values).

---

## 6. Risks, assumptions, and validation-at-apply

- **UST endpoint unverified** (ADR-003): exact Treasury feed URL/format must be
  confirmed at apply time; FRED fallback ready if the feed is unusable.
- **BCRA intermediate CA content** (ADR-004): the bundled `.pem` must be obtained
  and verified at apply time; rotation is a maintenance gotcha.
- **Cashflow data correctness** (ADR-002): manual sourcing is the single largest
  correctness risk; mitigated by golden tests using known market YTM/duration
  values for AL30/GD30 as regression anchors.
- **Live universe intersection** may yield a very small set (AL30/GD30 + a couple
  CER) — acceptable per proposal question #3 (correctness over breadth).
- **REM unofficial source** may disappear; graceful degradation designed in
  (§4.7).
- **data912 non-investment-grade / ~2h cache** surfaced via `DataAsOf` in the UI
  (§4.5), honest disclosure as a portfolio signal.

## 7. Handoff to sdd-tasks

Design defines the HOW; tasks will enumerate the WHAT-to-do, including:
scaffold uv/pyproject/ruff/mypy/pytest/CI; author `domain/models.py` + bondmath
with golden tests first (TDD); build adapters against recorded fixtures; curate
the static cashflow YAML dataset (budgeted manual work); obtain BCRA CA chain and
verify UST endpoint; build the service layer and Streamlit dashboard with the
data-as-of/limitations disclosure; extract ADR-001..005 into `docs/decisions/`.
