# Requests & Responses

Each endpoint opens in a tab with the following areas:

- Method & URL bar: choose HTTP method and enter/edit the request URL.
- Parameters tab: fill query/path/form parameters generated from the schema.
- Headers tab: toggle rows and edit name/value pairs.
- Body tab: rich JSON editor with syntax highlighting, bracket/quote auto‑completion, and folding.
- Authorization tab: configure auth headers (e.g., Bearer tokens) applied to the request.
- Pre‑request Script: resolve environment variables and run pre‑send logic.
- Tests: run response assertions after a request completes; results appear in “Test Results”.

## Send the request
- Button: Send
- Menu: Request → Send  (Default shortcut: Ctrl+Enter / Cmd+Enter)

Note: You can also customize the Send shortcut in Settings → Shortcuts.

## Response viewers
- Pretty: formatted JSON (or text) in a syntax‑highlighted view.
- Raw: the unprocessed response payload.
- Test Results: table of assertion outcomes for your response tests.

If Max Response Size is exceeded, responses are truncated and header `x-swaggerific-truncated: true` is added. A notice is appended to the body.
