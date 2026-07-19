# REM Ingestion Specification

## Purpose

Retrieve BCRA REM (Relevamiento de Expectativas de Mercado) inflation
expectations from the unofficial `bcra-rem-api.facujallia.workers.dev`
source on a best-effort basis, since no official free JSON endpoint exists,
while ensuring the headline breakeven-vs-REM feature degrades gracefully
when the source is unavailable.

## Requirements

### Requirement: Best-Effort REM Data Retrieval

The system MUST attempt to retrieve inflation-expectations forecast data
from the unofficial REM API.

#### Scenario: Successful REM fetch

- GIVEN the unofficial REM API responds successfully
- WHEN REM inflation-expectations data is requested
- THEN the system returns a typed forecast series
- AND the response is validated at the ingestion boundary before use

### Requirement: Unofficial Source Labeling

The system MUST tag all REM data it surfaces (to the dashboard or any
consumer) with an explicit "unofficial / best-effort" label distinguishing
it from data sourced directly from BCRA.

#### Scenario: REM data carries source label

- GIVEN REM data was successfully retrieved
- WHEN it is passed to a consumer (e.g., dashboard)
- THEN the data is accompanied by a label identifying it as unofficial/
  best-effort, not an official BCRA publication

### Requirement: Graceful Degradation on Unavailability

The system MUST NOT fail, crash, or block the rest of the pipeline when the
unofficial REM source is unavailable. It MUST instead produce an explicit
typed "unofficial source unavailable" state.

#### Scenario: REM API unreachable

- GIVEN the unofficial REM API is unreachable, times out, or returns a
  non-2xx status
- WHEN REM data is requested
- THEN the system returns an explicit "unavailable" result
- AND does not raise an unhandled exception
- AND other pipeline capabilities (bond-math, curves) continue unaffected

#### Scenario: REM API returns malformed data

- GIVEN the unofficial REM API returns a response with unexpected shape or
  non-numeric forecast values
- WHEN the response is validated at the ingestion boundary
- THEN the malformed response is rejected
- AND the system falls back to the "unavailable" state rather than
  propagating invalid data
