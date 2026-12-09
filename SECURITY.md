# Security Policy / Политика безопасности

## Architecture Safeguards

**Tyumex Standard Dual** is designed so trading credentials and local execution remain strictly on your machine:

- **Localhost-only binding:** The local UI server binds exclusively to `127.0.0.1` and is never exposed to your LAN or the public internet.
- **Browser attack mitigation:** Strict `Host` / DNS-rebinding checks, `Content-Security-Policy` (CSP) headers, and CSRF validation prevent external web pages from interacting with the local terminal.
- **Encrypted secret storage:** Exchange API secrets and broker credentials are encrypted using **Windows DPAPI**, bound to your local Windows user account. API keys used for Bybit do not require withdrawal permissions.
- **Output escaping:** All broker-supplied strings, symbol names, and error messages are escaped before rendering.
- **Signed updates:** Standard Dual update manifests are cryptographically signed and verified by the desktop shell before installation.

## Reporting a Vulnerability

If you discover a security vulnerability, **please do not open a public GitHub Issue**.

Report it privately via one of these channels:
- **Telegram:** [@Tyumex_bot](https://t.me/Tyumex_bot) (mark the message as `SECURITY`)
- **Website support widget:** [tyumextrading.pro](https://tyumextrading.pro/)

Please include:
1. A clear description of the issue and potential impact.
2. Steps to reproduce (without posting real account numbers, API keys, or license codes).
3. Your app version (e.g. `1.0.262`) and Windows version.

We will acknowledge your report as quickly as possible and coordinate a fix before any public disclosure.
