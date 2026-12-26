# CodeZero (Code0) — Practical QA Assessment

[![Product](https://img.shields.io/badge/Product-CodeZero%20(frigga.code0)%20v2.3.9-1B2A4A)](https://marketplace.visualstudio.com/items?itemName=frigga.code0)
[![Testbed](https://img.shields.io/badge/Testbed-axios%2Faxios%20(v1.x)-2E4A7D)](https://github.com/axios/axios/tree/v1.x)
[![Provider](https://img.shields.io/badge/AI%20Provider-GitHub%20Copilot%20CLI%201.0.129-166534)](https://github.com/lovely-l/code0-qa-assessment)

Quality Assurance assessment of **CodeZero AI IDE (`frigga.code0` v2.3.9)** for the **Frigga Cloud Software Test Engineer Intern** challenge by **Lovely** (December 2026), using [`axios/axios`](https://github.com/axios/axios) (`v1.x`) as the testing environment.

---

## Quick Links

| Deliverable | Format | Purpose |
| --- | --- | --- |
| [Report_friggaLabs.pdf](./Report_friggaLabs.pdf) | PDF (7 pages) | Primary QA Assessment Report with embedded VS Code screenshots |
| [Code0_QA_Test_Suite_and_Bug_Tracker.xlsx](./Code0_QA_Test_Suite_and_Bug_Tracker.xlsx) | Excel (`.xlsx`) | 7-tab QA workbook synced to PDF (`TC001`–`TC030`, live KPI formulas, coverage matrix, bug reports, UX ideas, retesting log & 5 usage reflections) |
| [Code0_QA_Assessment_Report.md](./Code0_QA_Assessment_Report.md) | Markdown | GitHub-rendered summary report synced with `Report_friggaLabs.pdf` + source audit notes |
| [bug-reports/](./bug-reports/) | Markdown | Individual reports for `BUG-001`–`BUG-003` & `DOC-001`–`DOC-004` |
| [screenshots/](./screenshots/) | PNG | 4 real VS Code screenshots extracted from `Report_friggaLabs.pdf` |
| [evidence/code0_chat_transcripts_reference.md](./evidence/code0_chat_transcripts_reference.md) | Markdown | Independent source-code audit of 5 Code0 chat transcripts against `axios/axios` `v1.x @ c044b62` |
| [csv/](./csv/) | CSV | Browser-renderable mirrors of all Excel sheets |

---

## Test Environment

| Component | Configuration |
| --- | --- |
| **Tester** | Lovely |
| **Testing Period** | December 2026 |
| **Operating System** | Windows 10 (Build `10.0.26300.10253`) |
| **IDE** | Visual Studio Code *(exact version to be completed)* |
| **Extension** | CodeZero – Frigga Labs (`frigga.code0` / `2.3.9`) |
| **AI Provider / CLI** | GitHub Copilot / Copilot CLI `1.0.129` |
| **Repository Under Test** | Axios — https://github.com/axios/axios |
| **Branch** | `v1.x` |
| **Local Repository Path** | `C:\Users\VICTUS\Desktop\axios` |

*(Per the assessment brief, `axios/axios` is strictly a testing environment for CodeZero, not a separate QA target.)*

---

## Test Execution Summary (`TC001`–`TC030`)

| Metric | Count | Notes |
| --- | :---: | --- |
| **Total Test Cases** | `30` | `TC001` – `TC030` |
| **Pass** | `19` | `TC001–003, TC005–006, TC013, TC016–017, TC019–029` |
| **Partially Verified** | `8` | `TC007–011, TC014–015, TC018` |
| **Fail** | `2` | `TC004` (`DOC-002`), `TC012` (`BUG-002`) |
| **Pending Verification** | `1` | `TC030` (final regression source check) |

---

## Findings & Bug Reports

| ID | Title | Type | Severity / Priority | Status | Report |
| --- | --- | --- | :---: | :---: | --- |
| `BUG-001` | Potential inaccurate attribution of `response.duration` to `dispatchRequest.js` *(see note below!)* | Potential Defect | Minor / Medium | Needs Further Verification | [View](./bug-reports/BUG-001_response-duration-attribution.md) |
| `BUG-002` | Internal agent-profile system message leaked into user-facing tool output (`"/" holds CodeZero's agent profiles...`) | UI/Layout Defect | Medium / Medium | Confirmed | [View](./bug-reports/BUG-002_internal-profile-message-leak.md) |
| `BUG-003` | Repeated GET lifecycle prompt omits `try/catch` stack augmentation in quoted `Axios.prototype.request` snippet | Accuracy / Consistency | Low / Low | Confirmed | [View](./bug-reports/BUG-003_repeated-prompt-request-snippet-omission.md) |
| `DOC-001` | Onboarding & Troubleshooting docs contradict v2.3.9 OpenRouter & multi-CLI support | Documentation | Medium / High | Confirmed | [View](./bug-reports/DOC-001_onboarding-docs-vs-v239.md) |
| `DOC-002` | Inconsistent Command Palette prefix (`CodeZero:` vs `Code Zero:` vs `code0:`) | Documentation | Low / Medium | Confirmed | [View](./bug-reports/DOC-002_inconsistent-command-prefix.md) |
| `DOC-003` | Inconsistent feature naming (`Functions` vs `Feature Mapping`) | Documentation | Low / Low | Confirmed | [View](./bug-reports/DOC-003_functions-vs-feature-mapping.md) |
| `DOC-004` | Self-contradictory Git blame/history claim on official comparison page | Documentation | Low / Low | Confirmed | [View](./bug-reports/DOC-004_comparison-page-blame-contradiction.md) |

> **Independent check on `BUG-001`:** On the latest upstream `axios/axios` `v1.x` commit (`c044b62`, v1.23.0), `lib/core/dispatchRequest.js` **does** implement `response.duration` (`resolveClock()` at lines `39–42`, `elapsedSince()` at line `56`, `response.duration` at line `105`, and `reason.response.duration` at line `127`). Confirm `git rev-parse --short HEAD` locally before finalizing `BUG-001`'s status!

---

## Screenshots Preview

All 4 screenshots are stored in [`screenshots/`](./screenshots/):
- `TC027_axios_transformData_verification.png` — Side-by-side VS Code inspection of `Axios.js` & `transformData.js`
- `TC020_TC026_nonexistent_and_uncommitted_check.png` — Non-existent file search (`No results found`) + `git status`
- `TC025_index_check_marker.png` — `MARKER: CODEZERO_INDEX_CHECK` & `TC026_UNCOMMITTED_CHECK` detected in `lib/core/Axios.js`
- `TC026_uncommitted_change_git_status.png` — CodeZero confirming uncommitted working-tree change matching `git status`

---

## Final Local Checks Before Submitting
1. Fill exact **VS Code version** (`Help → About` or `code --version`) in `Report_friggaLabs.pdf`, `README.md`, and Excel `Summary & Setup`.
2. Verify `git rev-parse --short HEAD` in `C:\Users\VICTUS\Desktop\axios` to confirm/close `BUG-001`.
3. Ensure temporary test comments (`MARKER: CODEZERO_INDEX_CHECK`, `TC026_UNCOMMITTED_CHECK`) are removed from your local Axios checkout (`git checkout -- lib/core/Axios.js`).
