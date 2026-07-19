# Bond Math Specification

## Purpose

Provide deterministic, project-owned, unit-testable fixed-income analytics
(YTM, modified duration, CER real-yield adjustment, spread vs UST, and
inflation breakeven) operating on validated cashflow and price inputs,
independent of live network data.

## Requirements

### Requirement: Dirty Price and Accrued Interest Calculation

The system MUST compute a bond's accrued interest and dirty price from its
cashflow schedule, settlement date, and clean market price.

#### Scenario: Accrued interest between coupon dates

- GIVEN a bond's cashflow schedule and a settlement date between two coupon
  payment dates
- WHEN accrued interest is computed
- THEN the result is proportional to elapsed days since the prior coupon
  date and non-negative
- AND dirty price equals clean price plus accrued interest

### Requirement: Yield to Maturity via Root-Finding

The system MUST compute YTM as the discount rate that equates the present
value of the remaining cashflow schedule to the dirty price, via root-finding
on the schedule.

#### Scenario: YTM golden-value scenario

- GIVEN a documented golden bond fixture (fixed cashflow schedule, known
  dirty price, and a precomputed expected yield)
- WHEN YTM is computed for that fixture
- THEN the result matches the documented expected yield within a stated
  numerical tolerance (e.g., 1e-6)

#### Scenario: No root exists within the search bracket

- GIVEN a dirty price outside the range producible by any yield within the
  configured search bracket
- WHEN YTM is computed
- THEN the system raises an explicit computation error rather than
  returning an unconverged or out-of-bracket value

### Requirement: Modified Duration via Numerical Derivative

The system MUST compute modified duration as the numerical derivative of
price with respect to yield, evaluated at the bond's computed YTM.

#### Scenario: Modified duration golden-value scenario

- GIVEN the same golden bond fixture used for the YTM scenario
- WHEN modified duration is computed at the fixture's YTM
- THEN the result matches a documented expected value within a stated
  numerical tolerance

### Requirement: CER Real-Yield Adjustment

For CER-linked bonds, the system MUST adjust the cashflow schedule by the
factor `CER_actual / CER_emision`, where `CER_actual` is resolved using the
T-10-business-day convention, before computing a real yield.

#### Scenario: CER adjustment applied before yield computation

- GIVEN a CER-linked bond, its `CER_emision`, and a `CER_actual` value
  resolved for settlement date minus 10 business days
- WHEN the real yield is computed
- THEN the cashflow schedule used for root-finding is scaled by
  `CER_actual / CER_emision` before the yield is derived

#### Scenario: CER_actual unavailable

- GIVEN the required T-10 CER value cannot be retrieved (per
  bcra-ingestion's unavailable state)
- WHEN a CER real yield is requested for that bond
- THEN the system returns an explicit "unavailable" result rather than a
  computed value

### Requirement: Spread vs UST (Simple Differential)

The system MUST compute spread vs UST as a simple yield differential
(bond YTM minus the comparable UST yield), not a full Z-spread or
option-adjusted spread. The UST yield input MUST be validated at the
ingestion boundary before use.

#### Scenario: Spread computed with valid UST input

- GIVEN a bond's computed YTM and a validated comparable UST yield
- WHEN the spread is computed
- THEN the result equals bond YTM minus UST yield, expressed in the same
  unit (e.g., basis points or decimal)

#### Scenario: UST yield input missing or invalid

- GIVEN no valid UST yield is available for the comparison
- WHEN the spread is requested
- THEN the system returns an explicit "unavailable" result rather than a
  spurious or zero-defaulted spread

### Requirement: Inflation Breakeven

The system MUST compute inflation breakeven as the differential between a
comparable hard-dollar bond's YTM and a comparable CER bond's real yield.

#### Scenario: Breakeven computed from paired bonds

- GIVEN a hard-dollar bond's YTM and a CER bond's real yield for a
  comparable tenor
- WHEN breakeven is computed
- THEN the result equals hard-dollar YTM minus CER real yield

### Requirement: Deterministic, Golden-Value Testability

All bond-math functions MUST be pure/deterministic (no network I/O, no
hidden global state) and MUST be verifiable against documented golden-value
fixtures independent of live data availability.

#### Scenario: Repeated computation is deterministic

- GIVEN identical cashflow, price, and settlement-date inputs
- WHEN a bond-math function is invoked twice
- THEN both invocations return bit-identical results
