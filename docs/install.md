# Install Portpult (Linux x86_64)

Packages are published **only** on the [download page](https://landwehr.dev/portpult/download) (in German). This page explains the steps. If a command here ever differs from the download page, the download page wins. Last checked against version **0.1.0**.

## Requirements

- Linux on a 64-bit PC (x86_64)
- glibc 2.39 or newer, WebKitGTK 4.1, OpenSSL 3
- Not supported: Ubuntu 22.04, Linux Mint 21, Debian 12 (too old). No package for Arch Linux yet.
- Tested with: Debian 13, Ubuntu 24.04 and 26.04 (`.deb`); Fedora 45 and openSUSE Tumbleweed (`.rpm`).

## 1. Download

From the download page into **one folder**:

- the package: `Portpult_0.1.0_amd64.deb` or `Portpult-0.1.0-1.x86_64.rpm`
- `SHA256SUMS`
- `SHA256SUMS.minisig`

## 2. Verify

Install the verification tool:

```bash
sudo apt install minisign     # Debian, Ubuntu
sudo dnf install minisign     # Fedora
sudo zypper install minisign  # openSUSE
```

Check the signature of the checksum list:

```bash
minisign -Vm SHA256SUMS -P RWQ6B3QdOCsNb+itoA3DqCWWtzSEsDSWLzDD3i29Od0y3p9bUWRSQZuA
```

Expected: `Signature and comment signature verified`, followed by `Portpult 0.1.0`.

Check your package against the list:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

The line for your file must end in `OK`. **If any check fails, do not run the file.** Tell me via [landwehr.dev/kontakt](https://landwehr.dev/kontakt).

> Compare the public key above with the one on the [download page](https://landwehr.dev/portpult/download). If they differ, trust the download page and open an issue.

## 3. Install

```bash
# Debian, Ubuntu
sudo apt install ./Portpult_0.1.0_amd64.deb

# Fedora
sudo dnf install ./Portpult-0.1.0-1.x86_64.rpm

# openSUSE
sudo zypper install --allow-unsigned-rpm ./Portpult-0.1.0-1.x86_64.rpm
```

The `.rpm` carries no package signature of its own. That is why step 2 matters.

