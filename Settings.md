# Settings

Open via Edit → Settings (Ctrl+S / Cmd+S).
Below summarizes each section. Values are saved per‑user and applied on close/save; network settings recreate the HTTP client immediately.

## General
- Font Family (`selected.font`): choose UI font; preview updates live.
- Font Size (`font.size`): set global font size.
- Trim keys/values in request body (`http.trimRequestBody`): trims before send.
- SSL certificate verification (`http.ssl.verify`): when OFF, trust‑all and disable hostname verification (dev/test only).
- Request timeout (ms) (`http.requestTimeoutMs`): connect timeout; >= 0.
- Max response size (bytes) (`http.maxResponseSizeBytes`): >= 1024; larger responses are truncated and annotated.
- Send no‑cache header (`http.header.noCache`): auto‑inject Cache‑Control/Pragma/Expires if missing.
- Send swagger token header (`http.header.swaggerToken`): injects `X-Swagger-Token: true` if missing.
- Automatically follow redirects (`http.followRedirects`): NORMAL vs NEVER.
- Always open sidebar item in new tab (`ui.sidebar.openInNewTab`): otherwise reuse existing tab for same endpoint.
- Always ask when closing unsaved tabs (`ui.askWhenClosingUnsaved`).
- Send anonymous usage data (`analytics.sendAnonymousUsage`): lightweight, no PII; controlled by optional endpoint property.
- Back to default: restores defaults and font; recreates HTTP clients.

## Themes
- Light or Dark; optional “Apply immediately”.
- Dark fixes improve contrast for tree, lists, editors, and line number gutter.
- Keys: `ui.theme`, `ui.theme.applyImmediately`.

## Shortcuts
- Edit shortcuts: click a field, press key combo, Save to apply globally. Reset restores defaults.
- Defaults provided:
  - Send Request: Ctrl+Enter / Cmd+Enter (`shortcut.btnSendRequest`)
  - Toggle Debug Console: Ctrl+D / Cmd+D (`shortcut.flipDebugConsole`)
  - JSON: Toggle fold at caret: Ctrl+- / Cmd+- (`shortcut.json.toggleFoldAtCaret`)
  - JSON: Fold all top‑level: Ctrl+9 / Cmd+9 (`shortcut.json.foldTop`)
  - JSON: Unfold all: Ctrl+0 / Cmd+0 (`shortcut.json.unfoldAll`)

## Data
- Save request/response history (`ui.data.saveHistory`).
- History retention (days) (`ui.data.historyRetentionDays`).
- Location: `~/.swaggerific/history`. Older entries purge on startup.

## Certificates
- Enable custom CA bundle (`certs.caBundleEnabled`) and select PEM path (`certs.caBundlePath`).
- Multiple certs per PEM supported.
- Takes effect when HTTP client is recreated.

## Proxy
- Use system proxy or Custom (HTTP/HTTPS) with server/port).
- Proxy auth with username/password (password stored securely), and bypass list.
- Disable SSL certificate validation (dev/test only).
- Keys stored via `ProxySettings` (e.g., `useSystemProxy`, `proxyType`, `proxyServer`, `proxyPort`, `proxyAuth`, `proxyAuthUsername`, encrypted password, `proxyBypass`, `disableSslValidation`).

## Update
- Check for updates on startup (`ui.update.checkOnStartup`).
- Update channel: Stable or Beta (`ui.update.channel`).
- Startup performs a quick check against GitHub Releases API.

## About
- Shows app name/version, Homepage and Issues links.
