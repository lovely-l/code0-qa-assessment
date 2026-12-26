# DOC-003 — Inconsistent feature naming (`Functions` vs `Feature Mapping`)

- **Bug ID:** `DOC-003`
- **Type:** Documentation / Consistency Defect
- **Severity:** Low
- **Priority:** Low
- **Status:** Confirmed
- **Verified Date:** 2026-12-26
- **Environment:** Marketplace v2.3.9 vs. official CodeZero documentation

## Description
The Marketplace listing names the code-tracing workflow **Functions** (`CodeZero: Functions`), while the official documentation index and *Install and connect* guide call it **Feature Mapping** (*"Trace a product feature"*), without indicating whether they are the same feature.

## Steps to Reproduce
1. Open the [CodeZero Marketplace listing](https://marketplace.visualstudio.com/items?itemName=frigga.code0) and read the **Functions** section.
2. Open [CodeZero guides](https://www.frigga.cloud/docs/code0) and read item `04 · Feature Mapping — Trace a product feature`.
3. Open [Install and connect](https://www.frigga.cloud/docs/code0/install-and-connect) and note the reference to `Feature Mapping`.

## Expected Result
Consistent feature terminology across Marketplace copy, Command Palette commands, and official documentation (or an explicit note if the feature was renamed).

## Actual Result
Marketplace uses `Functions`; official docs use `Feature Mapping` with no cross-reference connecting the two terms.

## Evidence / Sources
- https://marketplace.visualstudio.com/items?itemName=frigga.code0
- https://www.frigga.cloud/docs/code0
- https://www.frigga.cloud/docs/code0/install-and-connect
