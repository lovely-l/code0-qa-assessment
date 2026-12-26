# Screenshots & Visual Evidence

Real VS Code screenshots extracted directly from [`../Report_friggaLabs.pdf`](../Report_friggaLabs.pdf) (Pages 6–7):

| File | What It Proves | Linked TC |
| --- | --- | --- |
| [`TC027_axios_transformData_verification.png`](./TC027_axios_transformData_verification.png) | Side-by-side VS Code inspection of `lib/core/Axios.js` and `lib/core/transformData.js` (`utils.forEach(fns`) | `TC027` |
| [`TC020_TC026_nonexistent_and_uncommitted_check.png`](./TC020_TC026_nonexistent_and_uncommitted_check.png) | VS Code Search returning `No results found` for `lib/core/NonExistentModule.js` alongside CodeZero uncommitted-change check + `git status` (`On branch v1.x`, `modified: lib/core/Axios.js`) | `TC020`, `TC026` |
| [`TC025_index_check_marker.png`](./TC025_index_check_marker.png) | `MARKER: CODEZERO_INDEX_CHECK` and `TC026_UNCOMMITTED_CHECK` comments in `lib/core/Axios.js` (lines 373–374) detected by CodeZero | `TC025`, `TC026` |
| [`TC026_uncommitted_change_git_status.png`](./TC026_uncommitted_change_git_status.png) | CodeZero Chat (`AI Provider: Copilot`, `Agent: Code-Zero`, `Auto` mode) confirming `"It is currently an uncommitted change"` matching terminal `git status` | `TC002`, `TC006`, `TC019`, `TC026` |
