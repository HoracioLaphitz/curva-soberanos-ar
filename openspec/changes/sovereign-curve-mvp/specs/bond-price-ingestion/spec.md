# Bond Price Ingestion Specification

## Purpose

Retrieve live Argentine sovereign bond prices from data912's
`/live/arg_bonds` endpoint and derive the tradable bond universe used by
downstream bond-math and dashboard capabilities, treating the response as
untrusted external data.

## Requirements

### Requirement: Live Bond Price Retrieval

The system MUST retrieve current bond price quotes from data912's
`/live/arg_bonds` endpoint as the primary bond-price source.

#### Scenario: Successful price fetch

- GIVEN data912's `/live/arg_bonds` endpoint responds successfully
- WHEN bond prices are requested
- THEN the system returns a typed collection of ticker-to-price records
- AND each record includes the "as of" timestamp reported or inferred

### Requirement: Bond Universe Derivation

The system MUST derive the tradable bond universe at runtime as the
intersection of tickers returned by data912's live endpoint and tickers
present in the static cashflow dataset. The system MUST NOT hardcode the
universe from external documentation or blog sources.

#### Scenario: Ticker present in both sources included

- GIVEN a ticker is returned by data912 and has a cashflow schedule entry
- WHEN the bond universe is computed
- THEN the ticker is included in the universe

#### Scenario: Ticker missing a cashflow schedule excluded

- GIVEN a ticker is returned live by data912 but has no cashflow schedule
  entry
- WHEN the bond universe is computed
- THEN the ticker is excluded from the universe
- AND the exclusion is recorded for visibility (not silently dropped)

#### Scenario: Matured ticker with schedule but no live price excluded

- GIVEN a ticker exists in the cashflow dataset but is not returned by
  data912's live endpoint (e.g., matured since the dataset was versioned)
- WHEN the bond universe is computed
- THEN the ticker is excluded from the universe

### Requirement: Stale Data Detection

The system MUST detect and surface when bond price data exceeds a defined
staleness threshold, given data912 is documented as non-real-time
(~2 hour cache).

#### Scenario: Data within freshness threshold

- GIVEN the price "as of" timestamp is within the configured staleness
  threshold
- WHEN the price is surfaced to a consumer
- THEN it is marked as current, with the "as of" timestamp attached

#### Scenario: Data exceeds freshness threshold

- GIVEN the price "as of" timestamp exceeds the configured staleness
  threshold
- WHEN the price is surfaced to a consumer
- THEN it is marked as stale
- AND the "as of" timestamp is still attached for display

### Requirement: Response Boundary Validation

The system MUST validate the shape and types of data912 responses before
they enter compute logic.

#### Scenario: Malformed record rejected

- GIVEN the API returns a record with a non-numeric price field or missing
  ticker symbol
- WHEN the response is parsed at the ingestion boundary
- THEN the malformed record is rejected and excluded from the universe
- AND valid records in the same response are still processed

### Requirement: Source Unavailable Handling

The system MUST represent data912 unavailability as an explicit typed
error/unavailable state rather than raising an unhandled exception or
silently returning stale/empty data as if fresh.

#### Scenario: Primary source unreachable

- GIVEN data912's `/live/arg_bonds` endpoint is unreachable or returns a
  non-2xx status
- WHEN bond prices are requested
- THEN the system returns an explicit "unavailable" result
- AND downstream consumers can distinguish this from zero available tickers
