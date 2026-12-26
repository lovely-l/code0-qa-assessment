# BUG-002 — Internal agent-profile system message leaked into user-facing tool output

- **Bug ID:** `BUG-002`
- **Type:** UI/Layout Defect (Internal Tool Message Leakage)
- **Severity / Priority:** Medium / Medium
- **Status:** Confirmed
- **Linked Test Case:** `TC012`
- **Date Observed:** December 2026

## Environment Details
- **Operating System:** Windows 10 (Build `10.0.26300.10253`)
- **Extension:** CodeZero (`frigga.code0`) v`2.3.9`
- **AI Provider / CLI:** GitHub Copilot / Copilot CLI `1.0.129`
- **Repository:** [`axios/axios`](https://github.com/axios/axios) (`v1.x` branch)

## Description
During a normal read-only HTTP GET lifecycle trace on `axios/axios`, CodeZero's `view` tool returned `1 no result` and surfaced an **internal agent-system instruction** verbatim inside the user-facing chat tool output:

```text
Ran view · 8 calls
1 no result
"/" holds CodeZero's agent profiles, which no tool reads directly. Work from the instructions you were given; there is nothing to look up there.
```

## Steps to Reproduce
1. Open `axios/axios` (`v1.x`) in VS Code with CodeZero connected.
2. Ask CodeZero to trace the complete HTTP GET request lifecycle using actual repository source files.
3. Inspect the `Ran view · 8 calls` tool activity block.

## Expected Result
Disallowed/invalid root path `"/"` should be handled quietly inside the agent loop or show a clean user-facing error without leaking internal agent-profile routing instructions.

## Actual Result
Chat tool output printed verbatim: `"/" holds CodeZero's agent profiles, which no tool reads directly. Work from the instructions you were given; there is nothing to look up there.`

## Evidence
- Raw chat audit: [`../evidence/code0_chat_transcripts_reference.md`](../evidence/code0_chat_transcripts_reference.md) (Chat #2 — `47s · 26k tokens · 21 tools`)
