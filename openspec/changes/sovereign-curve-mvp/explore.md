# Explore: sovereign-curve-mvp — Argentine sovereign bond curve analytics

## 1. BCRA public API

Two distinct systems exist — do not confuse them:

**A. Official free BCRA API** (`api.bcra.gob.ar`)
- Base: `https://api.bcra.gob.ar/estadisticas/v4.0/monetarias` (v3.0 also live, v4.0 is current, adds Informe Monetario Diario series back to 2003 for M1/M2/M3/rates).
- No API key / auth required — public and free.
- `GET /monetarias` lists all variable IDs+descriptions; `GET /monetarias/{idVariable}?desde=YYYY-MM-DD&hasta=YYYY-MM-DD&limit=3000&offset=0` returns the series. CER is listed as a monetary variable ("CER Base 2.2.2002=1").
- KNOWN QUIRK: SSL/TLS cert chain issues are widely reported; multiple community wrappers (e.g. Jaldekoa/BCRA-Wrapper, gauss314/Bursatil-Argentina-Python) call `requests.get(..., verify=False)` as a workaround. Risk: disabling verification is an MITM exposure — better fix is bundling BCRA's intermediate CA or using `certifi` update; must be decided explicitly, not silently disabled, per project security rules.
- No official free JSON endpoint found for REM (inflation expectations). BCRA publishes REM only as PDF/XLSX monthly reports (bcra.gob.ar/publicaciones/relevamiento-de-expectativas-de-mercado-rem-{month}-2026/).
- Community/third-party REM API: `facundoallia/rem-bcra-api`, deployed at `https://bcra-rem-api.facujallia.workers.dev` — unofficial, automates Excel→JSON pipeline, no auth, exposes inflation forecast + FX forecast endpoints plus `_top10` variants (best-forecaster subset). Unaffiliated with BCRA — acceptable as MVP source but must be documented as unofficial/best-effort.

**B. estadisticasbcra.com** (third-party mirror, NOT official BCRA)
- Requires bearer token via signup; 100 requests/day free tier; tokens expire yearly.
- Endpoints: `/cer`, `/inflacion_esperada_oficial`, `/usd_of`, `/usd_of_minorista`. Response shape `{"d":"YYYY-MM-DD","v":value}` — same shape as official API.
- Explicit disclaimer of no reliability guarantee. Useful as a documented fallback for CER/official FX only, not primary (rate-limited, needs signup/token management).

**Recommendation**: primary = official `api.bcra.gob.ar` v4.0 for CER + FX + monetary stats (free, no auth, but must handle the SSL quirk explicitly). REM inflation expectations: use the unofficial `bcra-rem-api.facujallia.workers.dev` as best-effort source with a documented fallback to manual PDF parsing since no official JSON exists.

## 2. Free bond price sources — comparison

| Source | Coverage | Frequency | History | Rate limits/ToU | Auth |
|---|---|---|---|---|---|
| **data912.com** | Arg stocks/options/cedears/notes/corp debt/bonds via `/live/arg_bonds`, `/live/arg_notes`, `/live/arg_corp`; also OHLC historical series by ticker, US ADR panels, MEP/CCL | Explicitly NOT real-time — "educational/hobby" data, ~2h Cloudflare cache | OHLC historical endpoint exists but depth unverified | No stated hard rate limit; ToU says "do whatever you want with the data" (permissive) | None — fully open |
| **Docta Capital API** (doctacapital.com.ar) | Bond analytics incl. `/api/v1/bonds/analytics/{symbol}/cashflow` (AL30, GD30 confirmed; full ticker list not published) | EOD/analytics-oriented | Not specified | Not specified | **Bearer token required** — likely paid/gated |
| **open.bymadata.com.ar (BYMA official open data)** | Official BYMA snapshot/delayed/EOD APIs; `bymadata-api-wrapper` (matiasgleser) covers `TITULOSPUBLICOS` group incl. sovereign fixed income | 20-min delayed for free tier per BYMA's own announcement; EOD available | 3 years of historical series per BYMA's public statement | Official exchange data — most authoritative but wrapper docs don't confirm CER-bond granularity or rate limits | client ID + secret required (registration) |
| **rava.com** | Web cotizaciones + "Análisis de bonos" (TIR/duration/parity) pages; no documented public JSON API found | Real-time on site | N/A (scraping only) | Unknown — would require scraping, ToU risk | None documented (no official API) |
| **IOL/PPI** | Brokerage APIs exist but require account + auth; not explored in depth (out of free/open scope) | N/A | N/A | Account-gated | Yes |
| **yfinance (ADR proxies)** | Only useful for CEDEAR/ADR-linked instruments, not native Bonar/Global bonds | EOD | Deep | Community lib, unofficial Yahoo scraping, known to break | None |

**Recommendation**: primary = **data912.com** (`/live/arg_bonds` for hard-dollar AL/GD + CER-linked tickers, confirmed working via community repo `arisbdar/rendimientos-ar`'s `soberanos.js` proxy) — free, no auth, permissive ToU, already proven in a real Argentine-bonds project. Fallback = **BYMA open data (bymadata-api-wrapper)** for official/delayed EOD confirmation when data912 is stale/down, accepting the client-credential registration cost. Do NOT rely on rava.com (no API, scraping-only, ToU risk) or Docta (paywalled bearer token) as primary/fallback.

## 3. Current bond universe (July 2026) — needs runtime re-verification, not hardcoding at design time

- Hard-dollar sovereigns actively trading per July 2026 coupon-payment coverage (Infobae, 13 Jul 2026; IOL, 8 Jul 2026 cutoff): **AL30, GD30** confirmed actively paying coupons 8 Jul 2026 (~USD 4.385bn total: USD 1.693bn interest + USD 2.691bn amortization split Bonares/Globales). AL29, AL35, AE38, AL41, GD29, GD35, GD38, GD41, GD46 referenced in general market descriptions but individual July-2026 payment confirmation not obtained per-ticker — MUST verify still-outstanding status and exact remaining amortization schedule per ticker before coding (some early maturities like AL29/GD29 could be fully amortized/matured by mid-2026 given the 2020 restructuring's step-down schedule).
- CER-linked sovereigns: **TX26** confirmed (BONCER 2% $, matures 9/11/2026 — still trading in July 2026), **TX28** confirmed (matures 2028). **TZX26** matures 30/06/2026 — this is BEFORE the current date (18 Jul 2026), meaning **TZX26 has already matured and should be EXCLUDED from the live universe**; treat its presence in older docs as a caveat, not current fact. **DICP** confirmed (Discount CER, matures 2033). **PARP** and **CUAP** referenced by community repo config (`arisbdar/rendimientos-ar`) alongside TZX27/TZX28/TZXO6/TZXD6/TZXM6/TZXM7/TZXD7 but not independently confirmed as currently-listed/outstanding — treat as candidates requiring verification, not confirmed universe.

**Action required before coding**: build the bond universe list by querying data912's live endpoint response directly (which tickers actually return live prices) rather than hardcoding from any single blog/aggregator source, since maturities and step-downs change the outstanding set over time and this is July 2026 — well past several original tranche dates.

## 4. Cashflow schedules (coupon/amortization) — no free structured API exists

- No free/open API returns full amortization+coupon schedules. Confirmed pattern from `arisbdar/rendimientos-ar`: cashflows are **hardcoded in a static `config.json` per 100 nominal value**, sourced originally from official prospectus/BYMA documentation, not fetched live.
- Docta Capital's `/bonds/analytics/{symbol}/cashflow` endpoint would return structured cashflow (issue_date, payment_date, capital, interest_rate, interest_amount, residual_value, cash_flow) but is bearer-token gated (likely paid) — not free.
- **Recommendation**: follow the `rendimientos-ar` pattern — build a static, versioned cashflow schedule dataset (YAML/JSON per bond) sourced once from official prospectus data (BYMA/Ministerio de Economía 2020 restructuring documents) and committed to the repo, refreshed manually when new issuances/step-ups are confirmed. This is the de facto standard approach in the Argentine open-source bond-tooling ecosystem (no project found that fetches cashflows live for free).
- For CER bonds specifically: real yield/TIR requires adjusting the static cashflow by `CER_actual / CER_emisión` (confirmed pattern from rendimientos-ar) — CER_actual comes from the BCRA API (10-business-day lag convention, "CER T-10" is the standard used).

## 5. Bond math approach and reusable libraries

- **YTM (dirty price → yield)**: standard IRR/Newton-Raphson on the cashflow schedule adjusted for settlement date accrued interest; well-covered generically by `jrvarma/bond_pricing` (PyPI, general bond pricing/YTM/zero-curve, not Argentina-specific) and the `BONO` PyPI package (basic bond valuation, Macaulay duration, YTM, cashflow generation, generic).
- **Argentina-specific reusable code**: `gauss314/Bursatil-Argentina-Python` (didactic examples, not a library — bcra.py, opcionesByma.py) and `arisbdar/rendimientos-ar` (JS/Node serverless, not Python, but its TIR-via-Newton-Raphson + Macaulay Duration + CER-adjustment methodology is directly portable to Python). No mature, actively maintained Python **package** specifically for Argentine sovereign bonds (Bonar/Global step-ups) was found — closest matches are generic bond-math libraries plus scattered example scripts.
- **Recommendation**: do NOT adopt a heavy generic bond-pricing dependency; write bond math (YTM via scipy.optimize.brentq or Newton on the static cashflow schedule, modified duration via numerical derivative of price w.r.t. yield, CER-adjustment for real yield, breakeven inflation = hard-dollar YTM vs CER real yield differential) as thin, tested, project-owned pandas/numpy code — port the proven methodology from `arisbdar/rendimientos-ar` rather than the generic PyPI libs, since they don't natively handle CER real-yield adjustment or Argentine step-up coupon conventions. Spread vs UST: pull UST yield curve from a standard free source (not yet explored — flag as open item for spec phase) and compute simple yield-differential spread, not full Z-spread, for MVP scope.

## Open items / risks to carry into propose phase

1. SSL handling for `api.bcra.gob.ar` must be an explicit, documented decision (not silent `verify=False`).
2. REM data has no official JSON API — unofficial third-party API is the only structured free source; must be labeled as best-effort/unofficial in docs and have a manual-PDF-parse fallback path considered.
3. Bond universe must be derived live from data912's actual returned tickers at build/run time, not hardcoded from blog posts — several commonly-cited tickers (TZX26) have already matured as of July 2026.
4. Cashflow schedules require one-time manual sourcing from official prospectus/BYMA docs into a static versioned dataset — this is unavoidable manual work, budget it explicitly in tasks.
5. data912.com is "hobby/educational, not real-time" — must be documented as a known limitation for a recruiter-facing portfolio project (not investment-grade data).
6. BYMA open data requires client credential registration — treat as a fallback, not blocking for MVP.
