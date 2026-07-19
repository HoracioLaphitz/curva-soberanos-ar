# Cashflow Dataset Specification

## Purpose

Provide a static, versioned, per-bond cashflow schedule (coupon +
amortization per 100 nominal), manually sourced once from official
prospectus/BYMA documentation, as the deterministic input required by
bond-math computations.

## Requirements

### Requirement: Static Versioned Schedule Storage

The system MUST store, per in-scope bond ticker, a versioned cashflow
schedule expressed per 100 nominal value, including at minimum: payment
date, amortization amount, coupon/interest amount, and residual value after
payment.

#### Scenario: Schedule available for an in-scope ticker

- GIVEN a bond ticker is in the static cashflow dataset
- WHEN its schedule is loaded
- THEN the system returns an ordered list of cashflow events with dates,
  amortization, and coupon amounts summing consistently to 100 nominal
  amortized over the schedule
- AND the dataset version/source reference is retrievable alongside it

### Requirement: Schema Validation on Load

The system MUST validate every cashflow record against a defined schema
when the dataset is loaded, before any record is used in computation.

#### Scenario: Valid dataset loads successfully

- GIVEN a cashflow dataset file conforming to the schema
- WHEN the dataset is loaded
- THEN all records pass validation
- AND are available for bond-math consumption

#### Scenario: Malformed record rejected at load

- GIVEN a cashflow dataset file contains a record with a missing required
  field, negative amortization, or a non-chronological payment date
- WHEN the dataset is loaded
- THEN the system rejects the load with a validation error identifying the
  offending record
- AND does not silently proceed with partial or corrupted data

### Requirement: CER Base Value for CER-Linked Bonds

The system MUST require and store a `CER_emision` (CER value at issuance)
base value for every CER-linked bond in the dataset, used to compute the
`CER_actual / CER_emision` adjustment factor.

#### Scenario: CER-linked bond has a base value

- GIVEN a bond is classified as CER-linked in the dataset
- WHEN its schedule is loaded
- THEN a positive numeric `CER_emision` value is present

#### Scenario: CER-linked bond missing base value rejected

- GIVEN a bond is classified as CER-linked but has no `CER_emision` value
  (or a non-positive one)
- WHEN the dataset is loaded
- THEN validation fails for that record
- AND the bond is excluded from the CER-adjusted universe until corrected

#### Scenario: Hard-dollar bond does not require a CER base value

- GIVEN a bond is classified as hard-dollar (non-CER-linked)
- WHEN its schedule is loaded
- THEN the absence of `CER_emision` does not fail validation
