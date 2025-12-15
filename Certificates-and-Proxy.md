# Certificates & Proxy

If your network requires a proxy or custom CA certificates, configure them here.

## Proxy
- Settings → Proxy: choose System proxy or Custom (HTTP/HTTPS) with server/port.
- Enable authentication if needed and provide credentials.
- Add comma‑separated bypass hosts (e.g., `localhost,127.0.0.1`).
- Optionally disable SSL certificate validation for dev/test.

## Certificates (Custom CA)
- Settings → Certificates: toggle “Enable custom CA bundle” and select PEM file.
- Multiple certs per PEM are supported.
- Takes effect on new HTTP client creation.

Security note: Only disable SSL verification in trusted development scenarios.
