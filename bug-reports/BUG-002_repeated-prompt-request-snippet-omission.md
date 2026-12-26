# BUG-002 — Repeated GET lifecycle prompt omits `try/catch` stack augmentation in quoted `Axios.prototype.request` snippet

- **Bug ID:** `BUG-002`
- **Type:** Accuracy / Consistency Defect
- **Severity:** Low
- **Priority:** Low
- **Status:** Confirmed
- **Linked Test Case:** `TC-19`
- **Date Observed:** 2026-12-26

## Environment Details
- **Extension:** CodeZero AI IDE (`frigga.code0`) v`2.3.9` *(confirm exact local version)*
- **OS / VS Code / Provider:** `[Fill locally before final submission]`
- **Test Repository:** [`axios/axios`](https://github.com/axios/axios) (`v1.23.0`, commit `c044b62`)

## Description
When the same HTTP GET lifecycle prompt was executed twice (Chat #2 vs. Chat #3), Chat #3 presented a simplified JavaScript snippet under *"The public method is in `lib/core/Axios.js`"* that omitted the real `try/catch` caller stack-augmentation block present in `lib/core/Axios.js:75-100`.

Chats #1 and #2 both accurately documented that `Axios.prototype.request` catches errors to augment stack traces before rethrowing.

## Steps to Reproduce
1. Open `axios/axios` (`c044b62`) in VS Code with CodeZero indexed.
2. Ask Code0 to trace the complete lifecycle of an HTTP GET request (`Chat #2`).
3. Repeat the same prompt (`Chat #3`, 24s, 67k tokens, 0 tool calls shown).
4. Compare the quoted `Axios.prototype.request` snippet in Chat #3 against actual `lib/core/Axios.js:75-100`.

## Expected Result
Quoted code snippets presented as source from `lib/core/Axios.js` should accurately reflect the real implementation (or include an explicit `// ...` comment indicating omitted logic), consistent with earlier turns.

## Actual Result
Chat #3 displayed:
```js
async request(configOrUrl, config) {
  return await this._request(configOrUrl, config);
}
```
Actual `lib/core/Axios.js:75-100` contains:
```js
async request(configOrUrl, config) {
  try {
    return await this._request(configOrUrl, config);
  } catch (err) {
    if (err instanceof Error) {
      // captures dummy stack & merges caller frames
      ...
    }
```

## Impact
Minor misleading omission — developers reading the snippet alone could assume `request()` is a bare pass-through wrapper without stack-trace augmentation. *(Note: Token usage also rose ~2.6× from 26k → 67k on the repeat run; tracked separately under `UX-004` rather than counted as a bug.)*

## Evidence
- Raw chat excerpt: [`../evidence/code0_chat_transcripts_reference.md`](../evidence/code0_chat_transcripts_reference.md) (Chats #2 vs. #3)
- Source verification: [`axios/lib/core/Axios.js` @ `c044b62`](https://github.com/axios/axios/blob/c044b62edc4eca49a19928a12cd480d706054e9f/lib/core/Axios.js#L75-L100)
