# Proposal: sovereign-curve-mvp — Argentine sovereign bond curve analytics

Status: PROPOSED
Date: 2026-07-18
Change name: `sovereign-curve-mvp`
Project: `curva-soberanos-ar`

## 1. Intent

### Business problem
Horacio Laphitz is a data analyst targeting Argentine capital-markets fintech
recruiters (Cocos, Balanz, IOL, PPI). The differentiating skill these employers
struggle to hire for is the cross of technical data engineering (Python / SQL /
ETL / dashboarding) with local fixed-income domain knowledge — 63% of Argentine
fintechs report difficulty finding this combined profile. His current portfolio
(horaciolaphitz.vercel.app, Spanish, business-impact oriented) demonstrates the
technical half but not the local capital-markets domain half.

This change builds a visible, verifiable portfolio artifact that proves both
halves at once: an end-to-end pipeline that ingests real Argentine sovereign
bond and BCRA data, computes standard fixed-income analytics (YTM, modified
duration, spreads, inflation breakevens), and presents a sovereign-curve
dashboard a domain-literate recruiter can immediately recognize as competent.

### Why now
This is a portfolio positioning move, not a market need. The value is
demonstrating the rare technical + domain cross to a specific hiring audience
before/while applying. It is scoped as an MVP portfolio piece, not
investment-grade tooling.

### What success looks like
A recruiter or hiring engineer can, in a few minutes:
1. Open a live Streamlit dashboard showing the current hard-dollar (AL/GD) and
   CER sovereign curves with YTM and modified duration per bond.
2. See spread-vs-UST and CER-vs-hard-dollar inflation breakevens benchmarked
   against the BCRA REM survey.
3. Read a clearly stated, honest data-limitations section (source, freshness,
   known caveats) — the honesty itself is a deliberate portfolio signal of
   professional maturity.
4. Inspect a clean, tested Python codebase (strict TDD, pytest, uv, Python 3.12)
   where the bond math is project-owned and readable, not a black-box dependency.

## 2. Scope

### In scope (MVP)
- Ingestion of Argentine sovereign bond prices for hard-dollar (AL/GD series)
  and CER-linked bonds from a free, no-auth source.
- Ingestion of BCRA public data: CER series and monetary/FX statistics from the
  official `api.bcra.gob.ar` v4.0 API.
- Ingestion of REM inflation-expectations survey data (best-effort, unofficial
  source — see approach and risks).
- A static, versioned cashflow-schedule dataset (coupon + amortization per 100
  nominal) for the in-scope bonds, sourced once from official prospectus / BYMA
  documentation and committed to the repo.
- Project-owned bond math: YTM (IRR / root-finding on the cashflow schedule with
  settlement accrued interest), modified duration (numerical price derivative
  w.r.t. yield), CER real-yield adjustment, spread vs UST (simple yield
  differential), and inflation breakeven (hard-dollar YTM vs CER real yield).
- A Streamlit dashboard visualizing both curves, per-bond metrics, spreads, and
  breakevens vs REM.
- An explicit, user-facing data-limitations / methodology disclosure.
- Test suite (pytest) with strict TDD; project tooling bootstrap (pyproject.toml,
  uv, test runner, and lint/format config to be finalized in design).

### Out of scope (non-goals)
- Real-time or intraday pricing; MVP consumes delayed/EOD "educational" data.
- Investment-grade accuracy, trade execution, or any advice/recommendation.
- Full Z-spread or option-adjusted spread; MVP uses a simple yield differential.
- Corporate, provincial, or sub-sovereign debt; only national sovereigns
  (hard-dollar AL/GD + CER-linked).
- Brokerage-authenticated sources (IOL/PPI/Docta bearer-token/paid APIs).
- Automated live fetching of cashflow schedules (none exists free; handled via a
  manually curated static dataset).
- User accounts, persistence of user state, alerting, or backtesting.
- A full historical time-series / curve-history archive beyond what the chosen
  free sources readily expose (deep history is a possible later refinement).
- Non-English artifacts; all code/docs/specs in English, neutral register.

## 3. Approach

The pipeline is a straightforward ingest → normalize → compute → visualize flow,
with the deliberate design choice that the bond math and cashflow data are
project-owned and transparent (a portfolio signal) rather than delegated to an
opaque generic library.

### Data sources (per exploration recommendations)
- **Bond prices — primary: data912.com** (`/live/arg_bonds` for hard-dollar
  AL/GD and CER-linked tickers). Free, no auth, permissive ToU, already proven in
  a real Argentine-bonds open-source project. Known limitation: "educational /
  hobby, not real-time" (~2h cache) — must be disclosed to the user.
- **Bond prices — fallback: BYMA open data** (`open.bymadata.com.ar` via
  `bymadata-api-wrapper`) for official 20-min-delayed / EOD confirmation when
  data912 is stale or down. Requires client-credential registration; treated as
  fallback, not blocking for MVP.
- **CER + FX + monetary stats — official BCRA API** (`api.bcra.gob.ar` v4.0),
  free, no auth. The SSL/TLS cert-chain quirk must be handled by an explicit,
  documented decision (bundle the intermediate CA or refresh `certifi`), NOT a
  silent `verify=False`, per project security rules.
- **REM inflation expectations — best-effort unofficial API**
  (`bcra-rem-api.facujallia.workers.dev`), since no official free JSON endpoint
  exists (BCRA publishes REM only as PDF/XLSX). Must be labeled unofficial /
  best-effort in the UI and docs, with a manual PDF-parse fallback path
  considered but not necessarily built for MVP.

### Static cashflow dataset decision
No free/open API returns full amortization + coupon schedules. Following the de
facto standard in the Argentine open-source bond-tooling ecosystem, the MVP will
maintain a **static, versioned cashflow-schedule dataset** (per bond, per 100
nominal) sourced once from official prospectus / BYMA / Ministerio de Economía
2020-restructuring documents and committed to the repo, refreshed manually when
issuances/step-ups change. This is unavoidable manual sourcing work and must be
explicitly budgeted in tasks. CER bonds additionally require adjusting the static
cashflow by `CER_actual / CER_emisión`, using the standard T-10-business-day CER
convention with `CER_actual` pulled from the BCRA API.

### Bond-math ownership decision
Do NOT adopt a heavy generic bond-pricing dependency. Write the bond math as
thin, tested, project-owned pandas/numpy code, porting the proven
Newton-Raphson-TIR + Macaulay/modified-duration + CER-adjustment methodology
from the `arisbdar/rendimientos-ar` reference (generic PyPI libs do not natively
handle CER real-yield adjustment or Argentine step-up coupon conventions). This
transparency is intentional — the readable, tested math is itself a portfolio
signal. Root-finding via `scipy.optimize.brentq` (or Newton) on the static
schedule; modified duration via numerical derivative of price w.r.t. yield.

### Bond universe derivation
Do NOT hardcode the tradable bond universe from blog/aggregator sources. Derive
it at build/run time from the tickers that data912's live endpoint actually
returns, because maturities and step-downs change the outstanding set over time
(e.g., TZX26 already matured before the current date). Confirmed candidates as of
July 2026: AL30, GD30 (actively paying). Others (AL29/AL35/AE38/AL41/GD29/GD35/
GD38/GD41/GD46, CER: TX26/TX28/DICP, and PARP/CUAP) require runtime
still-outstanding verification before inclusion.

### Interface posture
Even though this is an internal analytics pipeline, module boundaries follow
contract-first, validate-at-boundaries discipline: all third-party API responses
(data912, BCRA, REM) are treated as untrusted and validated/normalized at the
ingestion boundary before entering compute logic. Internal metric functions
operate on validated, typed cashflow/price structures. This keeps the compute
core deterministic and unit-testable independent of live network data.

## 4. Key architectural decisions deferred to design

These are flagged now and should be resolved (with ADRs where they are expensive
to reverse) during `sdd-design`:
- Internal module boundary / package layout (ingestion adapters, cashflow store,
  bond-math core, dashboard) and the typed data contracts between them.
- Concrete schema/format of the static cashflow dataset (YAML vs JSON, per-bond
  file vs single manifest, versioning strategy).
- UST yield-curve source for the spread computation — not yet explored; open item
  for the spec phase (candidate free sources to be evaluated in design).
- Caching / freshness strategy and how "data as of" timestamps are surfaced.
- Exact SSL-handling mechanism for the BCRA API (CA bundling vs certifi refresh).
- Quality tooling selection (ruff / mypy) and CI wiring; test-runner config.
- REM manual-PDF-parse fallback: build now vs document-only for MVP.

## 5. Risks and open questions

Carried from the exploration phase (all six open items):
1. **BCRA SSL handling** must be an explicit, documented decision, not a silent
   `verify=False` (MITM exposure risk under project security rules).
2. **REM has no official JSON API** — the unofficial third-party API is the only
   structured free source; must be labeled best-effort/unofficial with a
   manual-PDF-parse fallback path considered.
3. **Bond universe must be derived live** from data912's actual returned tickers,
   not hardcoded from blogs — several commonly-cited tickers (e.g., TZX26) have
   already matured as of July 2026.
4. **Cashflow schedules require one-time manual sourcing** from official
   prospectus / BYMA docs into a static versioned dataset — unavoidable manual
   work; budget explicitly in tasks.
5. **data912.com is "hobby/educational, not real-time"** — must be documented as
   a known limitation for a recruiter-facing project (not investment-grade data).
6. **BYMA open data requires client-credential registration** — treat as a
   fallback, not blocking for MVP.

Additional open question surfaced here:
- **UST yield-curve source** for spread vs UST is not yet identified — must be
  resolved in the spec/design phase.

## 6. Success criteria (recruiter-verifiable)

The change is successful when a domain-literate recruiter can verify:
- A live Streamlit dashboard renders the current hard-dollar (AL/GD) and CER
  sovereign curves with per-bond YTM and modified duration.
- Spread vs UST and CER-vs-hard-dollar inflation breakevens are shown and
  benchmarked against the BCRA REM survey.
- A clear, honest data-limitations / methodology section is visible (sources,
  freshness, unofficial/best-effort labels, non-investment-grade disclaimer).
- The codebase demonstrates strict TDD (pytest, meaningful coverage of the
  bond-math core), Python 3.12 + uv, and readable, project-owned bond math.
- Data flows end-to-end from live BCRA + bond-price ingestion through the
  computed metrics to the dashboard, i.e., a genuine ETL + analytics pipeline,
  not a static mock.

## Proposal question round

This proposal was produced in a non-interactive executor context, so the
following product questions could not be asked live. They are recorded for the
user to confirm, correct, or expand (optionally triggering a second round). The
proposal currently assumes the answer noted in brackets:

1. **Audience depth**: Should the dashboard target a fixed-income-literate
   recruiter (assumes standard fixed-income vocabulary shown without heavy
   explanation) or also a generalist recruiter (would need more inline
   explanation)? [Assumed: domain-literate primary audience, with a concise
   methodology section for context.]
2. **Freshness expectation**: Is delayed/EOD "educational" data acceptable as the
   headline data source given honest disclosure, or is near-real-time framing
   important to the portfolio story? [Assumed: delayed data is acceptable;
   honest disclosure is itself a portfolio signal.]
3. **Breadth vs depth of the bond universe**: Prefer a smaller, fully verified
   and correct set of bonds (e.g., AL30/GD30 + a couple CER) over a broader set
   with weaker per-ticker verification? [Assumed: correctness over breadth —
   start with the verified set, expand as tickers are confirmed.]
4. **REM benchmark centrality**: Is the REM inflation-expectations comparison a
   must-have headline feature, or a nice-to-have that can degrade gracefully if
   the unofficial source is unavailable? [Assumed: headline feature but must
   degrade gracefully with a clear "source unavailable / unofficial" state.]
5. **Deployment**: Is a publicly hosted live dashboard (e.g., Streamlit Community
   Cloud) part of the deliverable, or is a runnable local repo + screenshots
   sufficient for the portfolio? [Assumed: public live hosting is desired since
   "recruiter can open it in minutes" is a success criterion — hosting mechanics
   to be settled in design.]
