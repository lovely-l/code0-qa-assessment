# BUG-001 — Internal agent-profile system message leaked into user-facing tool output

- **Bug ID:** `BUG-001`
- **Type:** UI/Layout Defect (Internal Tool Message Leakage)
- **Severity:** Medium
- **Priority:** Medium
- **Status:** Confirmed
- **Linked Test Case:** `TC-16`
- **Date Observed:** 2026-12-26

## Environment Details
- **Extension:** CodeZero AI IDE (`frigga.code0`) v`2.3.9` *(confirm exact local version)*
- **OS / VS Code / Provider:** `[Fill locally before final submission]`
- **Test Repository:** [`axios/axios`](https://github.com/axios/axios) (`v1.23.0`, commit `c044b62`)

## Description
During a normal read-only code trace of `axios/axios`, Code0's `view` tool returned `1 no result` and surfaced an **internal agent-system instruction** verbatim inside the user-facing chat tool output:

```text
Ran view · 8 calls
1 no result
"/" holds CodeZero's agent profiles, which no tool reads directly. Work from the instructions you were given; there is nothing to look up there.
```

That text appears to be an internal guardrail/prompt instruction meant for the AI agent, not an end user.

## Steps to Reproduce
1. Open `axios/axios` (`c044b62`) in VS Code with CodeZero indexed.
2. Run the prompt:
   > *"Trace the complete lifecycle of an HTTP GET request in Axios, starting from the public axios.get() method until the response is returned to the caller. Identify the sequence of actual files and functions involved, explain how control passes between them, and describe the role of each module. Include request interceptors, dispatchRequest, adapter selection, the HTTP adapter, response transformation and response interceptors. Do not guess file names; refer to actual repository source."*
3. Inspect the `Ran view · 8 calls` tool activity block.

## Expected Result
- The tool should normalize or cleanly reject a disallowed root path `"/"` inside the agent loop, or show a concise user-facing error (e.g., `Path outside repository`).
- Internal agent-profile routing instructions should stay in agent/debug logs rather than appearing verbatim in the chat UI.

## Actual Result
- Chat tool activity displayed verbatim:
  `"/" holds CodeZero's agent profiles, which no tool reads directly. Work from the instructions you were given; there is nothing to look up there.`

## Impact
Confuses users exploring a repository and exposes internal agent/system prompt wording in the UI (though it did not break the final answer, which remained accurate).

## Evidence
- Raw chat excerpt: [`../evidence/code0_chat_transcripts_reference.md`](../evidence/code0_chat_transcripts_reference.md) (Chat #2 — 47s, 26k tokens, 21 tools)
- *(Add screenshot `../screenshots/BUG-001_repro.png` if captured locally)*
