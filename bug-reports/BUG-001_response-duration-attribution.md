# BUG-001 — Potential inaccurate attribution of `response.duration` logic to `dispatchRequest.js`

- **Bug ID:** `BUG-001` *(from `Report_friggaLabs.pdf`, Section 7)*
- **Module:** CodeZero Chat – Repository Analysis
- **Type:** Potential Defect (Source Attribution)
- **Severity / Priority:** Minor / Medium *(provisional)*
- **Status:** **Needs Further Verification**
- **Linked Test Case:** `TC012`

## Environment Details
- **Operating System:** Windows 10 (Build `10.0.26300.10253`)
- **IDE:** Visual Studio Code *(exact version to be added)*
- **Extension:** CodeZero (`frigga.code0`) v`2.3.9`
- **AI Provider / CLI:** GitHub Copilot / Copilot CLI `1.0.129`
- **Repository:** [`axios/axios`](https://github.com/axios/axios) (`v1.x` branch)

## Description
In `Report_friggaLabs.pdf`, CodeZero stated that `lib/core/dispatchRequest.js` records the dispatch start time and adds `response.duration`. During that local session, searches within `dispatchRequest.js` for `Date.now` and `duration` returned no matches, while repository-wide search showed `response.duration` references elsewhere.

## Independent Audit Note (`axios/axios` `v1.x` @ `c044b62`, v1.23.0)
> **Important verification finding before finalizing:**  
> On the latest `axios/axios` `v1.x` commit (`c044b62edc4eca49a19928a12cd480d706054e9f`, Dec 21, 2026), `lib/core/dispatchRequest.js` **DOES** implement `response.duration`:
> - Line `35`: comment referencing `Date.now()`
> - Lines `39–42`: `function resolveClock()` (prefers `performance.now()`, falls back to `Date.now`)
> - Line `56`: `function elapsedSince(now, start)`
> - Line `98`: `const now = resolveClock();`
> - Line `105`: `response.duration = elapsedSince(now, start);`
> - Line `127`: `reason.response.duration = elapsedSince(now, start);`
>
> **Action required locally:** Run `git rev-parse --short HEAD` inside `C:\Users\VICTUS\Desktop\axios`. If your local checkout is older than `c044b62`, record that commit SHA; if it is on `c044b62`, re-check the search scope/filters in VS Code and consider closing `BUG-001` as **Not a Defect (Verified Accurate)**!

## Steps to Reproduce
1. Run the HTTP GET request lifecycle prompt (`TC012`).
2. Inspect CodeZero's claim that `lib/core/dispatchRequest.js` adds `response.duration`.
3. Verify `git rev-parse --short HEAD` and search `lib/core/dispatchRequest.js` for `duration`, `elapsedSince`, and `Date.now`.

## Evidence
- Source report: [`../Report_friggaLabs.pdf`](../Report_friggaLabs.pdf) (Section 7)
- Upstream source reference: [`lib/core/dispatchRequest.js` @ `c044b62`](https://github.com/axios/axios/blob/c044b62edc4eca49a19928a12cd480d706054e9f/lib/core/dispatchRequest.js#L35-L127)
