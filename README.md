<div align="center">

<img src="assets/logo.png" alt="Portpult logo" width="112" height="112">

# Portpult

**SSH client for Linux with SFTP and server diagnostics.**<br>
Terminal, file transfer, editor and diagnostics in one window. You see what changed on the server, and production systems stay protected from slips.

[![Version](https://img.shields.io/badge/version-0.3.0-2f81f7)](https://landwehr.dev/portpult/download)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86__64-informational)](docs/install.md)
[![Languages](https://img.shields.io/badge/UI-DE%20%C2%B7%20EN%20%C2%B7%20FR%20%C2%B7%20ES-informational)](#features)
[![Telemetry](https://img.shields.io/badge/telemetry-none-brightgreen)](#privacy)

[**Download**](https://landwehr.dev/portpult/download) · [Website](https://portpult.landwehr.dev/en) · [SSH guides](https://portpult.landwehr.dev/en/guides) · [Pricing](#pricing) · [Install](docs/install.md) · [Changelog](CHANGELOG.md) · [Deutsch](README.de.md)

<br>

<img src="assets/screens/evidence-and-timeline.png" alt="Metrics dialog (German interface) with CPU, load, memory, file system and uptime. Next to it the change timeline with an entry “Tunnel geöffnet” (tunnel opened) and the buttons for table (CSV) and report (HTML)." width="860">

<sub>Development build with sample data from a test environment.</sub>

</div>

---

## Why Portpult

- **Linux first.** Built for people who look after servers regularly. Windows and Android are planned for later, without a date.
- **See what changed.** A change timeline per session and live metrics show what happened on the server.
- **Protected production.** Per profile you switch on read-only mode and confirmation of risky actions.
- **No telemetry.** Portpult sends no usage data, server names or keys.
- **Free stays free.** Everything Portpult can do today stays free, with no account and no license. Pro unlocks extra features, never access to your profiles or files.

## Features

### Free

| | |
|---|---|
| **Sessions and workbenches** | Several servers open at once, sessions side by side on one workspace. |
| **Files over SFTP** | Upload and download, open folders with a double click. On conflicts you choose between skip, rename and replace. Delete several items at once, with a confirmation first. |
| **Editor** | Edit files on the server directly, without a detour through a local copy. |
| **Server diagnostics** | Live metrics, a change timeline per session and a connection diagnosis for when something does not work. |
| **Keys and security** | Passphrases in the system keyring, FIDO2 security keys, a key library and a warning when a host key changes. |
| **Look and language** | All color palettes are free. The interface comes in German, English, French and Spanish. |

### Pro

| | |
|---|---|
| **Vault** | Credentials encrypted on this computer, with search, auto-lock and a cleared clipboard. |
| **Install helper** | Vetted installations with a preview of the exact command and a confirmation before it runs. |
| **Production guard** | Read-only mode per profile and confirmation of risky actions, so nothing happens by accident on production servers. |
| **Evidence** | Exportable change log and checksum reports, without file contents or credentials. |
| **Runbooks** | Procedures with variables and confirmation on production servers. |
| **Folder compare** | Compare local and remote folders side by side before you upload or replace anything. |
| **Jump hosts and tunnels** | Connections through intermediate servers and port forwarding, with an overview of open tunnels. |
| **Operations** | Since your last visit: compare services, ports, cron jobs, configuration and SSH access. Read-only, stored locally. |
| **Watcher** | Part of Operations: a check script on your server sends alerts via ntfy, even when your computer is off. You see files and commands before it is set up. Delivery is not guaranteed. |

### What the Pro features do not do

- **Read-only** locks the file functions of Portpult. It does not protect the terminal: you can still run any command there.
- **Folder compare:** “equal” by size and modification time is only a hint. Only the checksum of a single file is reliable.
- **Jump hosts and tunnels** need an SSH agent or a default key. Forwarding is local only, on `127.0.0.1`.
- **Operations** only reads. A difference does not show who or what caused it. Service states need systemd.
- **Evidence** contains only events that Portpult recorded itself (up to 200 per session). It says nothing about what was typed into the terminal.

## SSH guides

Free how-tos for people who look after servers, with commands you can copy and their limits. The commands are checked against the OpenSSH and rsync manuals:

- [SSH tunnels: `ssh -L`, `-R` and `-D`](https://portpult.landwehr.dev/en/guides/ssh-tunnel-setup)
- [Jump hosts: `ssh -J` and `ProxyJump`](https://portpult.landwehr.dev/en/guides/ssh-jump-host-proxyjump)
- [Generate an SSH key with ed25519](https://portpult.landwehr.dev/en/guides/generate-ssh-key)
- [The `~/.ssh/config` file](https://portpult.landwehr.dev/en/guides/ssh-config-file)
- [Compare folders with rsync and checksums](https://portpult.landwehr.dev/en/guides/compare-folders-sftp-rsync)
- [“REMOTE HOST IDENTIFICATION HAS CHANGED”](https://portpult.landwehr.dev/en/guides/ssh-host-key-changed-warning)
- [SSH connection fails: troubleshooting](https://portpult.landwehr.dev/en/guides/ssh-connection-troubleshooting)
- [Store server credentials securely](https://portpult.landwehr.dev/en/guides/store-server-credentials-securely)

## Screenshots

<table>
<tr>
<td colspan="2" align="center"><img src="assets/screens/operations.png" alt="Operations view (German interface) with two new and one changed item: service backup.service failed, new user deploy-neu, new cron job nachtsicherung." width="640"><br><sub><b>Operations.</b> What changed since your last visit.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/screens/vault.png" alt="Vault (German interface) with the entry “Hosting-Zugang”. User and address are visible, the password is hidden."><br><sub><b>Vault.</b> Encrypted with AES-256-GCM, key derived with Argon2id, locks after five minutes without use.</sub></td>
<td width="50%"><img src="assets/screens/folder-compare.png" alt="Folder comparison (German interface) with two identical files, one file only local and one file only on the server."><br><sub><b>Folder comparison.</b> Same, local only, server only.</sub></td>
</tr>
<tr>
<td><img src="assets/screens/runbooks.png" alt="Runbook list (German interface) with the entry “Dienststatus prüfen”, the label “nur lesend” (read only) and the buttons Run, Edit and Delete."><br><sub><b>Runbooks.</b> Portpult shows the exact command before it starts.</sub></td>
<td><img src="assets/screens/tunnels.png" alt="Tunnel dialog (German interface) with one open tunnel from a local port to 127.0.0.1:8080."><br><sub><b>Jump hosts and tunnels.</b> Like <code>ssh -L</code>, listening only on 127.0.0.1.</sub></td>
</tr>
<tr>
<td><img src="assets/screens/production-guard.png" alt="Profile dialog (German interface) with the “Nur lesen” (read only) switch on and “Riskante Aktionen bestätigen” (confirm risky actions) off." width="260"><br><sub><b>Production guard.</b> Read-only and risky-action confirmation per profile.</sub></td>
<td><img src="assets/screens/free-and-pro.png" alt="Premium tab of the settings (German interface) with tier Pro. All eight Pro features are unlocked." width="380"><br><sub><b>Free and Pro.</b> Eight tools that run on your computer.</sub></td>
</tr>
</table>

<sub>Development build with sample data from a test environment. The interface in these screenshots is German; it is also available in English, French and Spanish.</sub>

## Install

Portpult 0.3.0 is available for **Linux x86_64** as `.deb` (Debian, Ubuntu) and `.rpm` (Fedora, openSUSE).

1. Open the **[download page](https://landwehr.dev/portpult/download)** (in German).
2. Download the package together with `SHA256SUMS` and `SHA256SUMS.minisig`.
3. Verify the signature and the checksum, then install.

Requirements: glibc 2.39 or newer, WebKitGTK 4.1, OpenSSL 3. Older systems such as Ubuntu 22.04, Linux Mint 21 or Debian 12 are not supported. There is no package for Arch Linux yet.

Step-by-step commands: **[docs/install.md](docs/install.md)**.

> The download page is the only source of packages. This repository does not host binaries.

## Pricing

Pro comes in three ways with the same scope:

| Monthly | Yearly *(standard offer)* | One-time |
|---|---|---|
| **5 €** per month | **45 €** per year | **99 €** once |

All prices are final prices. No VAT is charged under Section 19 of the German VAT Act (small business scheme). Subscriptions can be cancelled at any time. **[Buy Pro](https://landwehr.dev/portpult/kaufen)** (the shop is in German.)

## Privacy

- **No telemetry:** no usage data, server names or keys leave your computer.
- **Watcher:** if you set it up, the script on your server sends alerts to the ntfy service you choose (preset: ntfy.sh, not run by me). Anyone who knows the topic can read them there.
- **Update check:** only when you start it, or when you switch on the automatic check (off by default, then at most once a day). It transmits the technically necessary connection data, mainly your IP address and the identifier “Portpult” with the version number. No device ID, no account, no usage data.
- **Sign-in and license:** only if you sign the program in to an account, it sends a randomly generated device ID, a device secret and the device name, and checks the license about once a day.

Details: [privacy policy](https://portpult.landwehr.dev/en/privacy) (website and program).

## Support and security

- **Questions and bugs:** [open an issue](../../issues/new/choose). Please do **not** post server names, IP addresses, keys, passwords or logs that contain them.
- **Account, purchase, invoice:** [landwehr.dev/kontakt](https://landwehr.dev/kontakt) (not through issues).
- **Security vulnerabilities:** privately, see [SECURITY.md](SECURITY.md).

## License

Portpult is proprietary software. The free features may be used free of charge without an account; Pro is licensed under the [terms of use](https://landwehr.dev/portpult/bedingungen). This repository contains documentation and images only, no source code. © Chris Pascal Landwehr. All rights reserved.

---

<div align="center">
<sub>A program by <a href="https://landwehr.dev">landwehr.dev</a>, Chris Pascal Landwehr, Minden, Germany · <a href="https://landwehr.dev/impressum">Legal notice</a> · <a href="https://portpult.landwehr.dev/en/privacy">Privacy</a></sub>
</div>
