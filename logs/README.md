# CodeZero Output Channel Logs

Store trimmed diagnostic log snippets here for any reproduced defect (`BUG-001_codezero-output.txt`, etc.).

## How to Capture Logs

1. In VS Code, open **View → Output**.
2. Choose **CodeZero** from the output channel dropdown.
3. Reproduce the defect.
4. Copy only the relevant timestamped lines (not your entire session if unnecessary).
5. Save as `logs/BUG-00X_codezero-output.txt`.

## Privacy Check Before Uploading

Scan every log file before committing and redact any:
- API keys (`sk-or-...`, Bearer tokens, session cookies)
- Email addresses or organisation IDs you prefer not to publish
- Personal machine usernames/secrets
