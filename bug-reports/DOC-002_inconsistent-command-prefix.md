# DOC-002 — Inconsistent Command Palette prefix (`CodeZero:` vs `Code Zero:` vs `code0:`)

- **Bug ID:** `DOC-002`
- **Type:** Documentation / Consistency Defect
- **Severity:** Low
- **Priority:** Medium
- **Status:** Confirmed *(also verify live in VS Code Command Palette during `TC-06`)*
- **Verified Date:** 2026-12-26
- **Environment:** Marketplace v2.3.9 Commands table & official Troubleshooting docs

## Description
Three different command prefixes are used across CodeZero's own Marketplace command table and Troubleshooting guide, making Command Palette filtering less predictable.

## Steps to Reproduce
1. Open the [CodeZero Marketplace listing](https://marketplace.visualstudio.com/items?itemName=frigga.code0) and inspect the **Commands** table.
2. Compare `CodeZero: Chat` (no space) with:
   - `Code Zero: Add a Repository to Your Team's Graph`
   - `Code Zero: Share This Window's Repositories with Your Team`
   - `Code Zero: Remove a Repository`
   - `Code Zero: Show Indexing Status`
3. Open [Troubleshooting](https://www.frigga.cloud/docs/code0/troubleshooting) and check the update command.

## Expected Result
Every command and documentation reference uses one consistent prefix (e.g., `CodeZero:`).

## Actual Result
- **15 Marketplace commands** use `CodeZero:` (one word)
- **4 repository/indexing commands** use `Code Zero:` (two words with space)
- **Troubleshooting docs** instruct users to run `code0: Check for Updates` (lowercase)

## User Impact
Users filtering VS Code's Command Palette by `CodeZero` may fail to discover core repository add/remove/status commands.

## Evidence / Sources
- https://marketplace.visualstudio.com/items?itemName=frigga.code0
- https://www.frigga.cloud/docs/code0/troubleshooting
- *(Add `screenshots/TC-06_commands.png` after verifying live in VS Code)*
