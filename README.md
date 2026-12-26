# CodeZero (Code0) — Practical QA Assessment

[![Product](https://img.shields.io/badge/Product-CodeZero%20(frigga.code0)%20v2.3.9-1B2A4A)](https://marketplace.visualstudio.com/items?itemName=frigga.code0)
[![Testbed](https://img.shields.io/badge/Testbed-axios%2Faxios%20%40%20c044b62-2E4A7D)](https://github.com/axios/axios/tree/c044b62edc4eca49a19928a12cd480d706054e9f)
[![Role](https://img.shields.io/badge/Assessment-Software%20Test%20Engineer%20Intern-166534)](https://www.frigga.cloud/codezero)

Structured Quality Assurance assessment of **CodeZero AI IDE (`frigga.code0`)** for the **Frigga Cloud Software Test Engineer Intern** challenge, using [`axios/axios`](https://github.com/axios/axios) (`v1.23.0`, commit `c044b62`) as the testing environment.

---

## Quick Links

| Deliverable | Format | Purpose |
| --- | --- | --- |
| [Code0_QA_Test_Suite_and_Bug_Tracker.xlsx](./Code0_QA_Test_Suite_and_Bug_Tracker.xlsx) | Excel (`.xlsx`) | Master 7-tab QA workbook (live KPI formulas, 35 test cases, coverage matrix, bug tracker, UX ideas, retesting log & 5 real usage reflections) |
| [Code0_QA_Assessment_Report.md](./Code0_QA_Assessment_Report.md) | Markdown | Full QA report, environment setup, findings, source verification, and submission checklist |
| [evidence/code0_chat_transcripts_reference.md](./evidence/code0_chat_transcripts_reference.md) | Markdown | Verified summary & line-by-line source audit of the 5 real Code0 chat sessions on `axios/axios` |
| [bug-reports/](./bug-reports/) | Markdown | Individual bug reports (`BUG-001`, `BUG-002`, `DOC-001`–`DOC-004` + `_BUG_TEMPLATE.md`) |
| [csv/](./csv/) | CSV | Browser-renderable mirrors of every Excel data tab |
| [screenshots/](./screenshots/) | PNG / MP4 | Screenshot naming guide & placeholder folder for local UI captures |
| [logs/](./logs/) | TXT | Guide for saving sanitized `View → Output → CodeZero` logs |

---

## Test Environment

| Parameter | Details |
| --- | --- |
| **Extension** | CodeZero AI IDE (`frigga.code0`) — v`2.3.9` *(confirm installed version locally)* |
| **Publisher** | Frigga Labs |
| **Test Repository** | [`axios/axios`](https://github.com/axios/axios) (`v1.23.0`, commit `c044b62`) |
| **OS / VS Code / Provider** | `[Fill locally before final submission]` |
| **Testing Date** | `2026-12-26` |

*(Per the assessment brief, `axios/axios` is used strictly as a testing environment for Code0, not a separate QA target.)*

---

## Current Execution Summary

Synced with **`Code0_QA_Test_Suite_and_Bug_Tracker.xlsx`** and **`csv/scenario_coverage_matrix.csv`**:

| Metric | Count | Notes |
| --- | :---: | --- |
| **Total Test Cases** | `35` | `TC-01` – `TC-35` |
| **Passed** | `3` | `TC-09`, `TC-11`, `TC-13` (independently verified vs. `axios @ c044b62`) |
| **Failed** | `4` | `TC-06` (`DOC-002`), `TC-16` (`BUG-001`), `TC-19` (`BUG-002`), `TC-27` (`DOC-001`) |
| **Blocked** | `0` | — |
| **Not Executed** | `28` | Pending local UI screenshots, Git Tree, modes, and error-handling runs |
| **Confirmed Bugs** | `6` | `BUG-001`, `BUG-002` + `DOC-001`–`DOC-004` |

---

## Confirmed Defects

### Observed During Code0 Chat Testing (`axios/axios`)
| ID | Title | Type | Severity | Priority | Report |
| --- | --- | --- | :---: | :---: | --- |
| `BUG-001` | Internal agent-profile system message leaked into user-facing tool output (`"/" holds CodeZero's agent profiles...`) | UI/Layout Defect | Medium | Medium | [View](./bug-reports/BUG-001_internal-profile-message-leak.md) |
| `BUG-002` | Repeated GET lifecycle prompt omits `try/catch` stack augmentation in quoted `Axios.prototype.request` snippet | Accuracy / Consistency | Low | Low | [View](./bug-reports/BUG-002_repeated-prompt-request-snippet-omission.md) |

### Verified Documentation / Consistency Defects
| ID | Title | Severity | Priority | Report |
| --- | --- | :---: | :---: | --- |
| `DOC-001` | Onboarding & Troubleshooting docs contradict v2.3.9 OpenRouter & multi-CLI support | Medium | High | [View](./bug-reports/DOC-001_onboarding-docs-vs-v239.md) |
| `DOC-002` | Inconsistent Command Palette prefix (`CodeZero:` vs `Code Zero:` vs `code0:`) | Low | Medium | [View](./bug-reports/DOC-002_inconsistent-command-prefix.md) |
| `DOC-003` | Inconsistent feature naming (`Functions` vs `Feature Mapping`) | Low | Low | [View](./bug-reports/DOC-003_functions-vs-feature-mapping.md) |
| `DOC-004` | Self-contradictory Git blame/history claim on official comparison page | Low | Low | [View](./bug-reports/DOC-004_comparison-page-blame-contradiction.md) |

> **Analytical distinction:** Token usage jumped ~2.6× (`26k → 67k`) on the repeated GET prompt with 0 new tool calls shown (`UX-004`), and a minor spelling slip (`"adaptor"`) occurred in Chat #3. Neither is inflated into a functional bug.

---

## Repository Structure

```text
code0-qa-assessment/
├── README.md
├── .gitignore
├── Code0_QA_Test_Suite_and_Bug_Tracker.xlsx
├── Code0_QA_Assessment_Report.md
├── bug-reports/
│   ├── BUG-001_internal-profile-message-leak.md
│   ├── BUG-002_repeated-prompt-request-snippet-omission.md
│   ├── DOC-001_onboarding-docs-vs-v239.md
│   ├── DOC-002_inconsistent-command-prefix.md
│   ├── DOC-003_functions-vs-feature-mapping.md
│   ├── DOC-004_comparison-page-blame-contradiction.md
│   └── _BUG_TEMPLATE.md
├── evidence/
│   └── code0_chat_transcripts_reference.md
├── csv/
│   ├── test_cases.csv
│   ├── scenario_coverage_matrix.csv
│   ├── bug_reports.csv
│   ├── usability_and_feature_ideas.csv
│   ├── retesting_and_regression.csv
│   └── code0_usage_reflection.csv
├── screenshots/
│   └── README.md
└── logs/
    └── README.md
```

---

## Remaining Local Items Before Final Submission
1. Fill your exact **OS**, **VS Code version**, **installed Code0 version**, and **chat/agent provider** in `Summary & Setup` and `README.md`.
2. Add UI screenshots to `screenshots/` (blur any emails, OTP codes, or API keys first).
3. Run the remaining local UI/workflow/error-handling cases (`TC-01`–`TC-05`, `TC-07`, `TC-12`, `TC-15`, `TC-20`–`TC-26`, `TC-28`–`TC-35`) and update the Excel statuses + CSVs.
