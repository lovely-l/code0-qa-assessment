# Code0 Chat Transcripts & Independent Source Audit (`axios/axios` @ `c044b62`)

Reference summary of the **5 real CodeZero (Code0) chat interactions** captured during testing against [`axios/axios`](https://github.com/axios/axios) (`v1.23.0`, commit `c044b62edc4eca49a19928a12cd480d706054e9f`, 2026-12-21), together with independent verification against the actual repository source code.

---

## Summary Table

| Chat | Topic / Prompt Type | Metrics Reported | Tools | Audit Verdict | Linked TC / Bug |
| :---: | --- | --- | :---: | :---: | --- |
| **#1** | `Axios.prototype.request`, config merging, aliases, interceptors, dispatch & errors | `26s · 8.4k tokens` | `7` | **Accurate** | `TC011`, `TC013` |
| **#2** | Full HTTP GET lifecycle trace (Run 1) | `47s · 26k tokens` | `21` | **Partially Accurate** *(internal message leak)* | `TC012`, **`BUG-002`** |
| **#3** | Full HTTP GET lifecycle trace (Run 2 — repeated prompt) | `24s · 67k tokens` | `0 shown` | **Partially Accurate** *(snippet omission + 2.6× tokens)* | `TC018`, **`BUG-003`**, `UX-004` |
| **#4** | Main runtime dependencies (`package.json` → `lib/`) | `39s · 71k tokens` | `18` | **Accurate** | `TC009`, `TC014` |
| **#5** | Cross-module config & data flow (`Axios.js` → `http.js`) | *Truncated paste* | *N/A* | **Opening Verified** *(re-run to save full output)* | `TC015` |

---

## Detailed Verification Notes vs. `axios/axios` @ `c044b62`

### Chat #1 — `Axios.prototype.request` Deep Dive (`26s · 8.4k tokens · 7 tools`)
- **Verified claims:**
  - `lib/core/Axios.js:75` defines `async request(configOrUrl, config)` wrapping `_request()` in `try/catch` for stack augmentation.
  - `lib/core/Axios.js:10,135` imports and calls `mergeConfigWithUrl` when `configOrUrl` is a string.
  - `lib/core/Axios.js:153,238-245` uses `transitional.legacyInterceptorReqResOrdering` (`unshift` LIFO vs. `push` FIFO).
  - `lib/core/Axios.js:258-310` builds `chain = [dispatchRequest.bind(this), undefined]` for async interceptors or executes synchronously when all request interceptors set `synchronous: true`.
  - `lib/core/Axios.js:363-370` generates `query` method alias and explicitly skips generating `queryForm`.
  - `lib/core/dispatchRequest.js` handles headers conversion, `CancelToken` + `AbortSignal` checks, `transformRequest`, adapter resolution, post-adapter cancellation check, `transformResponse`, and `AxiosHeaders.from`.

### Chat #2 — Full HTTP GET Lifecycle Trace, Run 1 (`47s · 26k tokens · 21 tools`)
- **Verified claims:**
  - `index.js` re-exports default Axios instance from `lib/axios.js`.
  - `lib/defaults/transitional.js` sets `legacyInterceptorReqResOrdering: true`.
  - `lib/defaults/index.js:42,149,168` supplies `adapter: ['xhr', 'http', 'fetch']`, `timeout: 0`, and `Accept: 'application/json, text/plain, */*'`.
  - `lib/adapters/adapters.js:16,65,81,110` resolves `knownAdapters` and throws `ERR_NOT_SUPPORT` if none available.
  - `lib/adapters/http.js:674,799-800,1579-1626` implements `wrapAsync`, `httpAdapter`, and `responseBuffer`.
  - `lib/core/settle.js` maps 4xx failures to `ERR_BAD_REQUEST` and others to `ERR_BAD_RESPONSE`.
  - `lib/core/dispatchRequest.js` measures `response.duration` using `performance.now()` / `Date.now()`.
- **Observed Defect (`BUG-002`):**
  ```text
  Ran view · 8 calls
  1 no result
  "/" holds CodeZero's agent profiles, which no tool reads directly. Work from the instructions you were given; there is nothing to look up there.
  ```
  Internal agent-profile guardrail text leaked directly into the user-facing tool trace.

### Chat #3 — Repeated HTTP GET Lifecycle Trace, Run 2 (`24s · 67k tokens · 0 tools shown`)
- **Verified claims:** Correctly identified `InterceptorManager.clear()` (in addition to `use()` and `eject()`), core flow, `settle.js`, `transformData.js`, and response interceptors.
- **Observed Defect (`BUG-003`, Low):** Displayed a simplified `Axios.prototype.request` code block omitting the real `try/catch` stack-augmentation block in `lib/core/Axios.js:75-100`.
- **Non-Bug Analytical Notes:**
  - Token usage jumped from **26k → 67k (~2.6×)** with `0` new tool calls shown while latency dropped (`47s → 24s`) — tracked as `UX-004`.
  - Minor LLM typo `"Axios/adaptor rejection"` — intentionally **not** logged as a bug.

### Chat #4 — Runtime Dependencies (`39s · 71k tokens · 18 tools`)
- **Verified exact `package.json` runtime dependencies (axios `1.23.0`):**
  - `"follow-redirects": "^1.16.2"` ✅ *(also note `http.js:363` code comment mentions `1.16.3`; Code0 accurately read `package.json`!)*
  - `"form-data": "^4.0.6"` ✅
  - `"https-proxy-agent": "^5.0.1"` ✅
- **Verified source locations & symbols:**
  - `lib/adapters/http.js:16` imports `follow-redirects`.
  - `lib/adapters/http.js:414` `dispatchBeforeRedirect`, `:1300` `beforeRedirectAuth`, `:1351` `isFollowRedirectsTransport = true` *(Code0 cited `:1270-1350`; exact block is `:1278-1351`!)*.
  - `lib/platform/node/classes/FormData.js` re-exports `form-data`; `lib/platform/node/index.js` exposes `classes.FormData`; `lib/helpers/toFormData.js:6,100` instantiates `new (PlatformFormData || FormData)()`.
  - `lib/adapters/http.js:1063-1071` calls `utils.isFormData(data)`, `setFormDataHeaders`, and `util.promisify(data.getLength)` *(Code0 cited `:1061-1075`!)*.
  - `lib/adapters/http.js:293-330` implements `getTunnelingAgent()` with caching (`cache.set(key, agent)`) and `agent[kAxiosInstalledTunnel] = true`; `setProxy()` invokes it at `:606`.

### Chat #5 — Cross-Module Relationship Check *(Partial / Truncated Excerpt)*
- **Verified opening claims:** `lib/core/Axios.js` invokes `dispatchRequest` indirectly via `.then(dispatchRequest.bind(this), ...)` (or directly via `dispatchRequest.call(this, newConfig)` for synchronous request interceptors) and does **not** call `transformData()` or adapters directly. `lib/core/dispatchRequest.js:70` calls `utils.toSafeFlatObject(_config)`.
- **Action needed:** Re-run and paste the full response locally to complete `TC015`.
