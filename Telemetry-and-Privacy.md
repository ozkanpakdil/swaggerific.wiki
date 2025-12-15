# Telemetry & Privacy

- Opt‑in only: disabled by default.
- If enabled, sends minimal, non‑PII usage events (app start, request completed: method + status code only).
- No request URLs, bodies, or headers are transmitted.
- Endpoint can be provided via `swaggerific.telemetry.endpoint`; without it, telemetry is a no‑op.
- Preferences: `analytics.sendAnonymousUsage`, `analytics.anonymousId`.
