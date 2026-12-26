# CodeZero (Code0) — Practical QA Assessment Report

**Tester:** Lovely  
**Role:** Software Test Engineer Intern — Frigga Cloud  
**Product:** CodeZero by Frigga Labs (`frigga.code0` / `2.3.9`)  
**Repository Under Test:** [`axios/axios`](https://github.com/axios/axios) (`v1.x` branch)  
**Testing Period:** December 2026  
**Primary PDF Report:** [`Report_friggaLabs.pdf`](./Report_friggaLabs.pdf)

---

## 1. Executive Summary

This assessment evaluates **CodeZero (`frigga.code0` v2.3.9)** on **Windows 10** using **GitHub Copilot CLI `1.0.129`** against the public **`axios/axios` (`v1.x`)** repository.

Across **30 prepared test cases (`TC001`–`TC030`)**:
- **19 Passed** — installation/launch, Copilot CLI setup, file discovery, follow-up headers, non-existent file check (`lib/core/NonExistentModule.js`), ambiguous/empty/long prompts, DNS outage recovery (5 retries, ~23s), working-tree & uncommitted-change marker detection (`TC025`/`TC026`), `mergeConfig()`/`transformData.js` verification, navigation stability, and remove/reconnect.
- **8 Partially Verified** — repository overview, `package.json`, `axios.create()`, `Axios.prototype.request()`, runtime dependency tracing, cross-module data flow, indexing status, and repeated prompt consistency.
- **2 Failed** — `TC004` (`DOC-002` command prefix inconsistency) and `TC012` (`BUG-002` internal agent-profile message leaked in tool output).
- **1 Pending Verification** — `TC030` (final regression source check).

---

## 2. Test Environment

| Component | Configuration |
| --- | --- |
| Operating System | Windows 10 (Build `10.0.26300.10253`) |
| IDE | Visual Studio Code *(exact version to be completed)* |
| Extension | CodeZero – Frigga Labs (`frigga.code0` / `2.3.9`) |
| AI Provider / CLI | GitHub Copilot / Copilot CLI `1.0.129` |
| Repository | Axios — https://github.com/axios/axios (`v1.x`) |
| Local Repository Location | `C:\Users\VICTUS\Desktop\axios` |
| Independent Audit Reference | `axios/axios` `v1.x` @ `c044b62` (`v1.23.0`, 2026-12-21) |

---

## 3. Detailed Observations (Aligned with `Report_friggaLabs.pdf`)

- **Repository Understanding (`TC008`):** Identified Axios as a promise-based HTTP client for browsers and Node.js, covering `lib`, `tests`, `docs`, `examples`, `scripts`, instances, interceptors, adapters, and transforms.
- **Function Investigation (`TC010`, `TC011`, `TC027`):** Located `createInstance()` (`lib/axios.js`), `Axios.prototype.request()` & `_request()` (`lib/core/Axios.js`), `mergeConfig()` (`lib/core/mergeConfig.js`), `dispatchRequest()` (`lib/core/dispatchRequest.js`), and `httpAdapter()` (`lib/adapters/http.js`).
- **Network Recovery (`TC024`):** Encountered a DNS resolution failure contacting GitHub Copilot AI service; failed gracefully after **5 retries (~23s wait)** and succeeded after connectivity was restored.
- **Working-Tree Modification Detection (`TC025`, `TC026`):** Added temporary comments (`MARKER: CODEZERO_INDEX_CHECK` and `TC026_UNCOMMITTED_CHECK`) to `lib/core/Axios.js`; CodeZero ran `git status --short` + `git diff` and accurately reported them as **uncommitted, unstaged changes** (verified in screenshots).
- **Repository Reconnection (`TC029`):** Removed Axios from CodeZero, re-added the existing folder, and confirmed repository analysis resumed cleanly.

---

## 4. Findings & Bug Reports

1. **[`BUG-001`](./bug-reports/BUG-001_response-duration-attribution.md) — Potential inaccurate attribution of `response.duration` to `dispatchRequest.js`** (`Needs Further Verification`)  
   *Audit note:* Upstream `axios/axios` `v1.x @ c044b62` **does** implement `response.duration` in `lib/core/dispatchRequest.js:35-127` (`resolveClock()`, `elapsedSince()`). Check local commit SHA in `C:\Users\VICTUS\Desktop\axios` before finalizing!
2. **[`BUG-002`](./bug-reports/BUG-002_internal-profile-message-leak.md) — Internal agent-profile system message leaked into user-facing tool output** (`Confirmed`, `Medium / Medium`)
3. **[`BUG-003`](./bug-reports/BUG-003_repeated-prompt-request-snippet-omission.md) — Repeated GET lifecycle prompt omits `try/catch` stack augmentation in quoted `Axios.prototype.request` snippet** (`Confirmed`, `Low / Low`)
4. **[`DOC-001`](./bug-reports/DOC-001_onboarding-docs-vs-v239.md) – [`DOC-004`](./bug-reports/DOC-004_comparison-page-blame-contradiction.md)** — 4 confirmed documentation / consistency defects across published Marketplace & official Frigga Cloud docs.

*(Non-bug UX improvements & feature requests — including Windows `git` PATH check `UX-001`, CLI setup guidance `UX-002`, DNS retry progress `UX-003`, and 2.6× repeat-prompt token jump `UX-004` — are separated in the `Usability & Feature Ideas` sheet.)*

---

## 5. Challenges Encountered & Limitations
- Git was initially missing from Windows terminal PATH and had to be installed before cloning Axios.
- CodeZero required GitHub Copilot CLI installation and authentication before repository analysis.
- DNS resolution failure temporarily interrupted `TC024` (recovered after connectivity returned).
- Testing covered one repository (`axios/axios`, `v1.x`); heavy concurrent load testing was out of scope; AI outputs can vary between runs.

---

## 6. Attached Screenshots
Stored in [`screenshots/`](./screenshots/) (extracted directly from `Report_friggaLabs.pdf`):
- [`TC027_axios_transformData_verification.png`](./screenshots/TC027_axios_transformData_verification.png)
- [`TC020_TC026_nonexistent_and_uncommitted_check.png`](./screenshots/TC020_TC026_nonexistent_and_uncommitted_check.png)
- [`TC025_index_check_marker.png`](./screenshots/TC025_index_check_marker.png)
- [`TC026_uncommitted_change_git_status.png`](./screenshots/TC026_uncommitted_change_git_status.png)
