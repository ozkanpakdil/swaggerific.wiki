# Response Tests

Use the “Tests” tab to validate responses after a request completes. Test results appear in the “Test Results” tab below the response viewers.

## What you can verify
- Status code (e.g., 2xx/4xx/5xx or an exact status like 200).
- Headers (presence, expected values).
- Body content (contains specific text, matches simple patterns, or satisfies basic checks).

## Typical checks
- Status code is 200.
- Response contains a field that looks like an ID (non‑empty string).
- A required header (e.g., `Content-Type`) is present and correct.

## Workflow
1. Craft your request.
2. Open the “Tests” tab and define your checks.
3. Send the request (Request → Send or Ctrl+Enter / Cmd+Enter).
4. See pass/fail in the “Test Results” tab; click rows to inspect details.

## Tips
- Keep tests small and focused.
- Prefer exact header matches for deterministic APIs.
- For non‑deterministic responses, assert on structure or key fields instead of whole payloads.

## Troubleshooting
- If all tests are skipped, ensure the “Tests” tab has at least one active check.
- If parsing fails on non‑JSON content, switch to lighter checks (status code, headers) or validate substrings.
