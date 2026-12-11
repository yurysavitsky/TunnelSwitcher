# TunnelSwitcher

[English](README.md) · [Русский](README.ru.md) · [Website](https://yurysavitsky.github.io/tunnelswitcher/) · [Highlights](HIGHLIGHTS.md) · [Download (Latest Release)](https://github.com/yurysavitsky/TunnelSwitcher/releases/latest)

**Fast VPN Tunnel Switcher for macOS** — a lightweight native macOS Menu Bar & window app powered by **OpenConnect** (compatible with Cisco AnyConnect & SAML v2 SSO), built for instant one-toggle VPN connections without installing Cisco AnyConnect / Cisco Secure Client.

<p align="center">
  <img src="docs/screenshots/main-window.png" alt="TunnelSwitcher main window" width="49%">
  <img src="docs/screenshots/profile-editor.png" alt="Configuration editor" width="49%">
</p>

---

## Why TunnelSwitcher?

Most macOS tools for AnyConnect-compatible VPNs cover only part of the workflow: some skip SAML web sign-in, others send you to a browser on every reconnect, and others rely on heavy cross-platform runtimes.

**TunnelSwitcher** brings the whole workflow together in a clean native macOS utility:

- **Native macOS Experience** — Lightweight app for Apple Silicon and Intel Macs with a fast Menu Bar popover, Dock right-click quick actions, a full configuration window, and color-coded status indicators in both the Menu Bar and the Dock / `Cmd+Tab` icon.
- **No Cisco AnyConnect Required** — Powered by the open-source **OpenConnect** client, which ships inside the app: no Homebrew, Xcode, or command-line tools needed. Prefer Homebrew? Switch the OpenConnect source to **Homebrew** and it updates with `brew upgrade`.
- **Automatic SAML v2 SSO + Auto-TOTP** — Connects seamlessly to both SAML v2 SSO gateways and classic password + OTP servers in a single toggle, without leaving browser sessions or cookies behind.
- **Built-In TOTP Authenticator** — Supports Base32 secrets and `otpauth://totp` links with a live code preview and countdown timer, plus configurable digits, period, and algorithm (`SHA1`, `SHA256`, `SHA512`).
- **Auto-Reconnect & Connect on Launch** — Per-profile automatic recovery after unexpected connection drops (with a configurable retry limit, a live status banner, and a **Stop** button), plus an optional **Connect on Launch** profile selector.
- **Optional Manual Step before 2FA** — A global toggle (off by default) that pauses before submitting your TOTP code, sends a macOS notification, and waits until you click **Send TOTP**.
- **Privacy & Security:**
  - Passwords and TOTP secrets are stored in the **macOS Keychain** and require **Touch ID or your macOS password** to view in the profile editor.
  - Credentials are never shown in connection logs.
  - A one-time system helper lets your macOS user account start and stop VPN connections without entering an administrator password each time; it runs a protected copy of OpenConnect that only an administrator can modify.
  - Optional server certificate pinning (`pin-sha256`) for gateways that use a private corporate CA.
- **Works Alongside System Proxies** — Does not block VPN connections when a system proxy is enabled.
- **Reliable Background Operation** — Stays available in the Menu Bar when the window is closed, keeps active tunnels responsive across sleep/wake, detects leftover background tunnels, and cleanly restores routes and DNS on `Cmd+Q`.
- **100% Local, Zero Telemetry** — No analytics, accounts, tracking, or external servers beyond the VPN gateways you configure.

---

## Requirements

- **macOS 14.0 (Sonoma)** or later (Apple Silicon or Intel)

---

## Installation & Quick Start

1. Download the latest `.dmg` from [**Releases**](https://github.com/yurysavitsky/TunnelSwitcher/releases/latest), open it, and drag **TunnelSwitcher** to **Applications**.
2. Launch **TunnelSwitcher**.
3. Click **Configure Helper** once. macOS asks for your administrator password; after that, you can connect and disconnect without it.
4. Click **+** to add a VPN configuration (server address, username, password, and optional Base32 / `otpauth://` TOTP secret).
5. Flip the toggle in the main window, Menu Bar, or Dock menu to connect.

---

## Troubleshooting

- **"Server certificate is untrusted"** — your gateway probably uses a private corporate CA. Copy the `pin-sha256:<hash>` value from the error, check it with your IT administrator, and paste it into **Advanced Settings → Server Cert Pin** in the profile editor.
- **"Update Helper" in the setup banner** — a TunnelSwitcher update (or Homebrew, if you use the Homebrew source) brought a newer OpenConnect, or you switched the OpenConnect source; click **Update Helper** and enter your administrator password.
- **Using OpenConnect from Homebrew** — open **Settings (`⌘,`) → OpenConnect → Source** and choose **Homebrew** (you can also pin the source selector to the main window under **Show in Main Window**). If it is not installed yet, click **Install OpenConnect** in the main window; on Intel Macs Homebrew builds it from source, which needs the Command Line Tools (`xcode-select --install`) and takes a while.
- **Sign-in does not finish** — click **Logs** in the main window: the last lines show the step where the connection stopped.
- **"Active background tunnel detected"** — a tunnel from a previous session is still running; click **Disconnect** in that banner to restore routes and DNS.
- **Debugging with Charles or Proxyman** — the SSO sign-in page goes through the system proxy, while requests to the VPN gateway and the tunnel itself do not. Exclude your SSO domains from SSL proxying so your password is not recorded.

---

## Uninstall

To remove the app, move **TunnelSwitcher** from `/Applications` to the Trash.

The helper consists of a protected copy of OpenConnect and a `sudo` rule that lets only your user start and stop it. To remove it completely:

```bash
sudo rm -rf \
  /Library/PrivilegedHelperTools/tunnelswitcher \
  /etc/sudoers.d/tunnelswitcher \
  /var/run/tunnelswitcher-openconnect.pid \
  /var/run/tunnelswitcher-openconnect.lock
```

To also remove saved profiles and credentials, delete `~/Library/Application Support/TunnelSwitcher` and remove the `com.tunnelswitcher.vpn` entries from **Keychain Access**.

---

## Privacy, Open-Source & Legal Notice

- TunnelSwitcher includes unmodified builds of **OpenConnect** (LGPL-2.1, `https://www.infradead.org/openconnect/`), **GnuTLS** with bundled GNU **libunistring** (LGPL-2.1+ / LGPL-3.0+ or GPL-2.0+), **Nettle** and **GMP** (LGPL-3.0+ or GPL-2.0+), **libtasn1** (LGPL-2.1+), and **vpnc-script** (GPL-2.0+). Their license texts are in **About → Open-Source Licenses**, and the complete source code with the build script is attached to every release. With the **Homebrew** source selected, TunnelSwitcher uses the OpenConnect you install from Homebrew instead.
- **"Cisco"** and **"AnyConnect"** are registered trademarks of Cisco Systems, Inc. TunnelSwitcher is an independent utility and is not affiliated with, endorsed by, or sponsored by Cisco Systems, Inc.
- Provided **"AS IS"** without warranty of any kind. Full terms are available inside the app via **TunnelSwitcher → Privacy & Terms…**.

---

## Author & Contact

**Yury Savitsky** — [yurysavitsky.apps@gmail.com](mailto:yurysavitsky.apps@gmail.com)
