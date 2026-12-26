# DOC-004 — Self-contradictory Git blame/history claim on comparison page

- **Bug ID:** `DOC-004`
- **Type:** Documentation / Consistency Defect
- **Severity:** Low
- **Priority:** Low
- **Status:** Confirmed
- **Verified Date:** 2026-12-26
- **Environment:** Official Frigga Cloud comparison page

## Description
On the official `CodeZero AI IDE vs Qoder` page, two comparison tables contradict each other about whether CodeZero supports inline blame, file history, and line history.

## Steps to Reproduce
1. Open [CodeZero AI IDE vs Qoder](https://www.frigga.cloud/docs/compare/codezero-vs-qoder).
2. Read row **"History as context"** in the **Code understanding** table.
3. Read row **"Blame, file history, line history"** in the **Git** table on the same page.

## Expected Result
Both tables consistently reflect CodeZero's documented Git blame, file history, and line history capabilities.

## Actual Result
- **Code understanding** table affirms: *"Inline blame, file history, line history."*
- **Git** table lists: *"Not documented."*

## Evidence / Sources
- https://www.frigga.cloud/docs/compare/codezero-vs-qoder
