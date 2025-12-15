# Troubleshooting & FAQ

## The app won’t launch on macOS (Gatekeeper says the app is damaged)
This is expected for unsigned apps. Either install with `--no-quarantine` or remove quarantine:
```bash
xattr -dr com.apple.quarantine ~/Applications/swaggerific.app
```

## I can’t reach internal endpoints
- Configure Settings → Proxy and/or Settings → Certificates (custom CA).
- For local development, ensure `localhost`/`127.0.0.1` are in proxy bypass.

## SSL errors when calling HTTPS services
- Verify SSL certificate verification is ON by default. If your org uses custom CAs, configure Certificates (PEM). For dev/test, you can temporarily disable verification.

## Requests are very large and UI becomes slow
- Set a sensible Max response size in Settings → General.

## Keyboard shortcuts don’t work as expected on macOS
- Platform “Shortcut” maps to Cmd on macOS, Ctrl elsewhere. You can customize shortcuts in Settings → Shortcuts.

## How do I see the raw payload?
- Switch to the Raw tab in the response area.

## How do I show the debug console?
- View → Show/Hide Debug Console (or Ctrl+D / Cmd+D).

## Where is request/response history stored?
- `~/.swaggerific/history` (if enabled). Old entries purge on startup based on your retention setting.
