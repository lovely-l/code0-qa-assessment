# BUG-003 — Repeated GET lifecycle prompt omits `try/catch` stack augmentation in quoted `Axios.prototype.request` snippet

- **Bug ID:** `BUG-003`
- **Type:** Accuracy / Consistency Defect
- **Severity / Priority:** Low / Low
- **Status:** Confirmed
- **Linked Test Case:** `TC018`
- **Date Observed:** December 2026

## Environment Details
- **Operating System:** Windows 10 (Build `10.0.26300.10253`)
- **Extension:** CodeZero (`frigga.code0`) v`2.3.9`
- **AI Provider / CLI:** GitHub Copilot / Copilot CLI `1.0.129`
- **Repository:** [`axios/axios`](https://github.com/axios/axios) (`v1.x` branch)

## Description
When the HTTP GET lifecycle prompt was repeated (Chat #2 vs. Chat #3), Chat #3 presented a simplified JavaScript block under *"The public method is in `lib/core/Axios.js`"* showing only `return await this._request(configOrUrl, config);`, omitting the real `try/catch` caller stack-augmentation block present in `lib/core/Axios.js:75-100` (which Chats #1 and #2 documented accurately).

## Steps to Reproduce
1. Ask CodeZero to trace the complete HTTP GET request lifecycle in `axios/axios`.
2. Repeat the same prompt (`Chat #3`, `24s · 67k tokens · 0 tools shown`).
3. Compare the quoted `Axios.prototype.request` snippet against `lib/core/Axios.js:75-100`.

## Expected Result
Quoted code blocks presented as source should accurately reflect the real implementation (or mark omitted code with `// ...`).

## Actual Result
Chat #3 showed `async request(configOrUrl, config) { return await this._request(configOrUrl, config); }` with no `try/catch` or omission comment. *(Token jump `26k → 67k` is logged separately under `UX-004`.)*

## Evidence
- Raw chat audit: [`../evidence/code0_chat_transcripts_reference.md`](../evidence/code0_chat_transcripts_reference.md) (Chats #2 vs. #3)
- Upstream source reference: [`lib/core/Axios.js` @ `c044b62`](https://github.com/axios/axios/blob/c044b62edc4eca49a19928a12cd480d706054e9f/lib/core/Axios.js#L75-L100)
