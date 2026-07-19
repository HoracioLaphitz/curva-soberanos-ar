# BCRA Ingestion Specification

## Purpose

Retrieve CER, FX, and monetary series from the official `api.bcra.gob.ar` v4.0
API as a validated, typed boundary input for downstream bond-math and
dashboard capabilities.

## Requirements

### Requirement: CER Series Retrieval

The system MUST retrieve the CER (Coeficiente de Estabilización de
Referencia) series from `api.bcra.gob.ar` v4.0 for a given date range.

#### Scenario: Successful CER series fetch

- GIVEN a valid date range within the API's available history
- WHEN the CER series is requested
- THEN the system returns a typed, date-ordered series of CER values
- AND each value is validated as numeric and non-negative

#### Scenario: CER value for a specific business day is required

- GIVEN a settlement date requiring the CER value T-10 business days prior
- WHEN the CER-adjustment convention resolves the reference date
- THEN the system returns the CER value published for that exact business day
- AND raises an explicit error if no value exists for that date

### Requirement: FX and Monetary Series Retrieval

The system MUST retrieve official FX and monetary-statistics series from
`api.bcra.gob.ar` v4.0 needed to support dashboard and spread computations.

#### Scenario: Successful FX series fetch

- GIVEN a valid `idVariable` and date range
- WHEN the series is requested
- THEN the system returns a typed, date-ordered series of values

### Requirement: Explicit TLS Certificate Validation

The system MUST use an explicit, documented TLS certificate validation
strategy (e.g., bundling the intermediate CA or an updated `certifi` store)
for all `api.bcra.gob.ar` connections. The system MUST NOT disable
certificate verification (e.g., `verify=False`) as a workaround.

#### Scenario: Certificate chain resolves via documented strategy

- GIVEN the documented TLS strategy is applied
- WHEN a request is made to `api.bcra.gob.ar`
- THEN the TLS handshake succeeds without disabling verification

#### Scenario: Certificate validation still fails

- GIVEN the documented TLS strategy is applied
- WHEN the TLS handshake fails despite the strategy
- THEN the system surfaces an explicit connection error
- AND MUST NOT silently retry with verification disabled

### Requirement: Response Boundary Validation

The system MUST validate the shape and types of every `api.bcra.gob.ar`
response before it enters compute logic, treating the response as untrusted
external data.

#### Scenario: Malformed response rejected

- GIVEN the API returns a response missing expected fields or with
  non-numeric values in a numeric field
- WHEN the response is parsed at the ingestion boundary
- THEN the system rejects it with a validation error
- AND no malformed data reaches bond-math or dashboard code

### Requirement: Unavailable/Error State Handling

The system MUST represent BCRA API unavailability (timeout, non-2xx status,
network failure) as an explicit typed error/unavailable state rather than
raising an unhandled exception or returning partial silent data.

#### Scenario: API timeout

- GIVEN `api.bcra.gob.ar` does not respond within the configured timeout
- WHEN a CER or FX series is requested
- THEN the system returns an explicit "unavailable" result
- AND the caller can distinguish this from an empty-but-valid series
