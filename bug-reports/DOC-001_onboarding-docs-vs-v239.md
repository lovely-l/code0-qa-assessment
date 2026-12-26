# DOC-001 — Onboarding & Troubleshooting docs contradict v2.3.9 OpenRouter & multi-CLI support

- **Bug ID:** `DOC-001`
- **Type:** Documentation / Consistency Defect
- **Severity:** Medium
- **Priority:** High
- **Status:** Confirmed
- **Verified Date:** 2026-12-26
- **Environment:** Public VS Code Marketplace listing (`frigga.code0` v2.3.9, updated Dec 24, 2026) vs. official Frigga Cloud docs

## Description
The VS Code Marketplace listing for CodeZero v2.3.9 prominently highlights a *"Free, with nothing to install"* OpenRouter chat option and four supported coding-agent CLIs (`claude`, `codex`, `copilot`, `cursor-agent`). However, the official *Install and connect* guide still tells users CodeZero requires installing an external coding agent first (omitting OpenRouter), and the *Troubleshooting* guide only covers `Claude Code` under missing-agent troubleshooting.

## Steps to Reproduce
1. Open the [CodeZero Marketplace listing](https://marketplace.visualstudio.com/items?itemName=frigga.code0) and read **Choose how you chat** and **Requirements**.
2. Open [Install and connect](https://www.frigga.cloud/docs/code0/install-and-connect) and read **Before you begin**.
3. Open [Troubleshooting](https://www.frigga.cloud/docs/code0/troubleshooting) and locate **CodeZero cannot find Claude Code**.

## Expected Result
Official onboarding and troubleshooting documentation match v2.3.9 — covering both the free OpenRouter option and all four supported CLI providers (`claude`, `codex`, `copilot`, `cursor-agent`).

## Actual Result
- *Install and connect* states: *"CodeZero adds system context and structured workflows around a coding agent — it does not replace one. Install the agent you already use first..."* with no mention of OpenRouter.
- *Troubleshooting* only documents missing-agent steps for **Claude Code**.

## User Impact
New users or evaluators without a paid coding-agent CLI subscription may wrongly believe they cannot use Code0 chat and abandon onboarding.

## Evidence / Sources
- https://marketplace.visualstudio.com/items?itemName=frigga.code0
- https://www.frigga.cloud/docs/code0/install-and-connect
- https://www.frigga.cloud/docs/code0/troubleshooting
