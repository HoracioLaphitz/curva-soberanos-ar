# Dashboard Specification

## Purpose

Present, via a Streamlit application, the hard-dollar (AL/GD) and CER
sovereign curves, per-bond metrics, spreads, inflation breakevens benchmarked
against REM, and an explicit methodology/data-limitations disclosure, so a
domain-literate recruiter can verify the pipeline's output in minutes.

## Requirements

### Requirement: Dual Curve Visualization

The dashboard MUST render both the hard-dollar (AL/GD) yield curve and the
CER real-yield curve using currently available bond universe and computed
YTM values.

#### Scenario: Both curves render with available data

- GIVEN bond-math has computed YTM for at least one hard-dollar and one
  CER-linked bond
- WHEN the dashboard loads
- THEN both curves render with the available points plotted by tenor

### Requirement: Per-Bond Metrics Table

The dashboard MUST display a table with, at minimum, ticker, YTM, and
modified duration for every bond in the current universe.

#### Scenario: Table reflects current universe

- GIVEN the bond universe and computed metrics for the current run
- WHEN the dashboard loads
- THEN the table lists exactly the bonds in the derived universe with their
  YTM and modified duration values

### Requirement: Spread and Breakeven Visualization

The dashboard MUST display spread-vs-UST per bond and an inflation-breakeven
chart comparing computed breakeven against the REM survey forecast.

#### Scenario: Spread and breakeven render with REM available

- GIVEN spread and breakeven values are computed and REM data was
  successfully retrieved
- WHEN the dashboard loads
- THEN spreads are shown per bond and the breakeven chart plots computed
  breakeven alongside the REM forecast, both labeled by source

#### Scenario: Breakeven renders when REM is unavailable

- GIVEN computed breakeven values exist but REM data returned an
  "unavailable" state
- WHEN the dashboard loads
- THEN the computed breakeven is still shown
- AND the REM comparison series is replaced with a visible "unofficial REM
  source unavailable" indicator instead of being silently omitted

### Requirement: Methodology and Data-Limitations Disclosure

The dashboard MUST include a visible section disclosing data sources,
known freshness/staleness characteristics, unofficial/best-effort source
labels, and a non-investment-grade disclaimer.

#### Scenario: Disclosure section always present

- GIVEN the dashboard has loaded, regardless of upstream data availability
- WHEN a user views the page
- THEN the methodology/data-limitations section is visible
- AND names each data source, its freshness characteristics, and whether it
  is official or unofficial/best-effort

### Requirement: Graceful Degradation Display for Unavailable Sources

The dashboard MUST distinguish, per section, between data that is present,
stale, and unavailable, and MUST NOT render a section as if fresh data were
available when the underlying source returned an unavailable state.

#### Scenario: BCRA or bond-price source unavailable

- GIVEN bond-price or BCRA ingestion returned an "unavailable" state for a
  given run
- WHEN the dashboard loads
- THEN the affected section (curve, table, or spread) displays an explicit
  "data unavailable" indicator instead of stale or blank content presented
  as current
