# CodeZero (Code0) — Practical QA Assessment Report

**Role:** Software Test Engineer Intern — Frigga Cloud  
**Product Under Test:** CodeZero AI IDE (`frigga.code0`)  
**Extension Version (Marketplace):** `2.3.9` (Last updated December 24, 2026)  
**Test Environment Repository:** [`axios/axios`](https://github.com/axios/axios) (`v1.23.0`, commit `c044b62`)  
**Date:** December 26, 2026

---

## 1. Executive Summary

This assessment evaluates **CodeZero (`frigga.code0`)** using **`axios/axios`** (`v1.23.0`, commit `c044b62edc4eca49a19928a12cd480d706054e9f`) as the codebase testbed.

- **Overall Technical Accuracy (Code Understanding):** **Strong.** Across 5 real Code0 chat sessions covering `Axios.prototype.request`, the full HTTP GET lifecycle, `package.json` runtime dependencies, and cross-module delegation, Code0 accurately identified real files, exact semver dependency ranges, line ranges, and Axios v1.23.0-specific behaviors (e.g., `query` alias without `queryForm`, `legacyInterceptorReqResOrdering`, `toSafeFlatObject`, `wrapAsync`, `getTunnelingAgent`).
- **Defects Identified:** **6 confirmed defects** — **2 observed directly during Code0 chat sessions** (`BUG-001`, `BUG-002`) and **4 documentation / consistency defects** verified against Frigga's published Marketplace & documentation pages (`DOC-001`–`DOC-004`).
- **Execution Progress:** **3 Passed**, **4 Failed**, **0 Blocked**, **28 Not Executed** *(pending local UI screenshots and interactive CLI/Git/mode/error-handling checks)*.

---

## 2. Environment & Setup Details

| Parameter | Value |
| --- | --- |
| Extension | CodeZero AI IDE (`frigga.code0`) |
| Marketplace URL | https://marketplace.visualstudio.com/items?itemName=frigga.code0 |
| Extension Version | `2.3.9` (updated Dec 24, 2026) — *[confirm installed version locally]* |
| Publisher | Frigga Labs |
| Minimum VS Code Version | `1.90` or newer |
| Operating System | `[Fill locally: e.g., Windows 11 / macOS 15.x / Ubuntu 24.04]` |
| VS Code Version | `[Fill locally: e.g., 1.99.x]` |
| Chat / Agent Provider | `[Fill locally: OpenRouter / Claude Code / Codex / Copilot CLI / Cursor]` |
| GitHub Test Repository | https://github.com/axios/axios |
| Repository Version / Commit | `axios v1.23.0` — commit `c044b62` (2026-12-21) |
| Raw Transcript Evidence | [`evidence/code0_chat_transcripts_reference.md`](./evidence/code0_chat_transcripts_reference.md) |

*(The Axios repository is strictly a testing environment for Code0, not a separate QA target.)*

---

## 3. Scenario Coverage Summary

Synced with **`Code0_QA_Test_Suite_and_Bug_Tracker.xlsx`** (`Scenario Coverage Matrix` tab):

| Required Assessment Scenario | Mapped Test Cases | Count | Passed | Failed | Not Executed |
| --- | --- | :---: | :---: | :---: | :---: |
| Installation and onboarding | `TC-01..06, TC-27` | 7 | 0 | 2 | 5 |
| Repository understanding | `TC-07..10, TC-14` | 5 | 1 | 0 | 4 |
| File and function investigation | `TC-11..13` | 3 | 2 | 0 | 1 |
| Cross-file and module investigation | `TC-15, TC-16, TC-18` | 3 | 0 | 1 | 2 |
| Dependency & relationship investigation | `TC-15..17` | 3 | 0 | 1 | 2 |
| Repeated and follow-up questions | `TC-19, TC-20` | 2 | 0 | 1 | 1 |
| Response consistency & accuracy vs. source | `TC-11, TC-13, TC-19, TC-21, TC-22` | 5 | 2 | 1 | 2 |
| Error handling and recovery | `TC-30..35` | 6 | 0 | 0 | 6 |
| Usability & different user workflows | `TC-23..29` | 7 | 0 | 1 | 6 |

*(Unique total = **35 test cases**; some map to multiple rubric dimensions.)*

---

## 4. Confirmed Bug Reports Summary

Full individual reports are stored in [`bug-reports/`](./bug-reports/):

### Runtime / UI / Consistency Defects (Observed in `axios/axios` Chat Testing)
- **[`BUG-001` — Internal agent-profile system message leaked into user-facing tool output](./bug-reports/BUG-001_internal-profile-message-leak.md)** (`Medium / Medium`, linked to `TC-16`)
  - During the GET lifecycle trace (`Ran view · 8 calls`, `1 no result`), Code0 displayed verbatim: `"/" holds CodeZero's agent profiles, which no tool reads directly. Work from the instructions you were given; there is nothing to look up there.`
- **[`BUG-002` — Repeated GET lifecycle prompt omits `try/catch` stack augmentation in quoted `Axios.prototype.request` snippet](./bug-reports/BUG-002_repeated-prompt-request-snippet-omission.md)** (`Low / Low`, linked to `TC-19`)
  - Chat #3 presented a simplified `request()` block omitting `try/catch` stack augmentation from `lib/core/Axios.js:75-100`, whereas Chats #1 and #2 documented it accurately.

### Documentation / Consistency Defects (Verified Against Published Pages)
- **[`DOC-001` — Onboarding & Troubleshooting docs contradict v2.3.9 OpenRouter & multi-CLI support](./bug-reports/DOC-001_onboarding-docs-vs-v239.md)** (`Medium / High`, linked to `TC-27`)
- **[`DOC-002` — Inconsistent Command Palette prefix (`CodeZero:` vs `Code Zero:` vs `code0:`)](./bug-reports/DOC-002_inconsistent-command-prefix.md)** (`Low / Medium`, linked to `TC-06`)
- **[`DOC-003` — Inconsistent feature naming (`Functions` vs `Feature Mapping`)](./bug-reports/DOC-003_functions-vs-feature-mapping.md)** (`Low / Low`)
- **[`DOC-004` — Self-contradictory Git blame/history claim on official comparison page](./bug-reports/DOC-004_comparison-page-blame-contradiction.md)** (`Low / Low`)

---

## 5. Defects vs. Usability Improvements vs. Feature Requests

| Category | Examples | Logged In |
| --- | --- | --- |
| **Confirmed Defects** | `BUG-001` (internal prompt leak), `BUG-002` (snippet omission), `DOC-001`–`DOC-004` | `Bug Reports` tab + `bug-reports/` |
| **Usability Improvements** | `UX-001` (Linux keyring hint), `UX-002` (PATH diagnostic), `UX-003` (OpenRouter quota meter), `UX-004` (**per-turn token jump `26k → 67k` visibility**) | `Usability & Feature Ideas` tab |
| **Feature Requests** | `FR-001` (citation verification badge), `FR-002` (hide internal tool-guard messages from chat UI) | `Usability & Feature Ideas` tab |
| **Intentionally NOT Reported as Bugs** | Minor LLM wording variance / typo `"Axios/adaptor rejection"` in Chat #3 | Noted in `evidence/` only |

---

## 6. Code0 Usage Reflection — 5 Verified Examples

Full audit table lives in [`evidence/code0_chat_transcripts_reference.md`](./evidence/code0_chat_transcripts_reference.md) and the `Code0 Usage Reflection` tab:

1. **`Axios.prototype.request` deep dive (`26s · 8.4k tokens · 7 tools`) — Accurate:** Verified `mergeConfigWithUrl`, `query` vs. no `queryForm`, `legacyInterceptorReqResOrdering` (`unshift` vs. `push`), sync vs. async chain, and `dispatchRequest` cancellation/transforms.
2. **Full HTTP GET lifecycle trace, Run 1 (`47s · 26k tokens · 21 tools`) — Partially Accurate:** Accurate sequence and helpers (`settle.js`, `wrapAsync`, `response.duration`, `buildFullPath`, `buildURL`), marred by `BUG-001` leaking an internal agent-profile message.
3. **Repeated GET lifecycle trace, Run 2 (`24s · 67k tokens · 0 tools shown`) — Partially Accurate:** Core lifecycle matched Run 1; omitted `try/catch` stack augmentation in quoted snippet (`BUG-002`) and jumped ~2.6× in token usage (`UX-004`).
4. **Runtime dependency audit (`39s · 71k tokens · 18 tools`) — Accurate:** Exact `package.json` versions (`follow-redirects ^1.16.2`, `form-data ^4.0.6`, `https-proxy-agent ^5.0.1`) and exact `lib/adapters/http.js` usage ranges (`:1063-1071`, `:1278-1351`) verified directly against `c044b62`.
5. **Cross-module relationship check (`partial / truncated excerpt`) — Opening Verified:** Correctly noted `Axios.js` does not call `transformData()` or adapters directly; re-run to archive the complete untruncated response (`TC-17`).

---

## 7. Next Steps Before Final Submission
1. Add your **OS**, **VS Code version**, **installed Code0 version**, and **provider** locally.
2. Capture screenshots in `screenshots/` (blurring any emails/OTPs/API keys).
3. Run the remaining `28` UI/workflow/error-handling checks (`TC-01`–`TC-05`, `TC-07`, `TC-12`, `TC-15`, `TC-20`–`TC-26`, `TC-28`–`TC-35`) and re-run `TC-17` to replace the truncated Chat #5 excerpt.
4. Upload the updated Excel/PDF alongside this GitHub repository link.
