# TunnelSwitcher Highlights

[English](HIGHLIGHTS.md) · [Русский](HIGHLIGHTS.ru.md) · [Back to README](README.md) · [Download](https://github.com/yurysavitsky/TunnelSwitcher/releases/latest)

**TunnelSwitcher** is a fast native VPN switcher for macOS powered by **OpenConnect** (compatible with Cisco AnyConnect and SAML v2 SSO).

## Key Features

- **Native macOS Utility with Live Status** — Built for Apple Silicon and Intel Macs without Cisco AnyConnect or heavy cross-platform runtimes: a fast Menu Bar popover, Dock right-click actions, a configuration window, and color-coded status indicators in the Menu Bar and the Dock / `Cmd+Tab` icon.
- **One-Toggle Connection with SAML v2 SSO and TOTP** — Works automatically with SAML v2 SSO and classic password + OTP gateways, includes a built-in TOTP generator (Base32 and `otpauth://`), and leaves no browser sessions or cookies behind.
- **Auto-Reconnect and Connect on Launch** — Restores the connection after a drop with a live status banner and a **Stop** button, and can connect a chosen configuration automatically when the app starts.
- **Keychain Storage and a Protected System Helper** — Passwords and TOTP secrets stay in the macOS Keychain (viewing them in the editor requires Touch ID or your macOS password), optional server certificate pinning (`pin-sha256`) supports private corporate CAs, and a one-time helper lets you connect and disconnect without an administrator password.
- **Works Alongside System Proxies** — Does not block VPN connections when a system proxy is enabled.
- **100% Local, Zero Telemetry, Optional Manual Step** — No analytics or third-party servers, routes and DNS restored cleanly on quit, and an optional **Manual Step** pause before the 2FA code is sent.
