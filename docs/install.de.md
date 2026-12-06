# Portpult installieren (Linux x86_64)

Pakete gibt es **nur** auf der [Download-Seite](https://landwehr.dev/portpult/download). Diese Seite erklärt die Schritte. Weicht ein Befehl hier einmal von der Download-Seite ab, gilt die Download-Seite. Zuletzt geprüft gegen Version **0.1.0**.

## Voraussetzungen

- Linux auf einem 64-Bit-PC (x86_64)
- glibc 2.39 oder neuer, WebKitGTK 4.1, OpenSSL 3
- Nicht unterstützt: Ubuntu 22.04, Linux Mint 21, Debian 12 (zu alt). Für Arch Linux gibt es noch kein Paket.
- Geprüft mit: Debian 13, Ubuntu 24.04 und 26.04 (`.deb`); Fedora 45 und openSUSE Tumbleweed (`.rpm`).

## 1. Herunterladen

Von der Download-Seite in **denselben Ordner**:

- das Paket: `Portpult_0.1.0_amd64.deb` oder `Portpult-0.1.0-1.x86_64.rpm`
- `SHA256SUMS`
- `SHA256SUMS.minisig`

## 2. Prüfen

Prüfprogramm installieren:

```bash
sudo apt install minisign     # Debian, Ubuntu
sudo dnf install minisign     # Fedora
sudo zypper install minisign  # openSUSE
```

Signatur der Prüfsummenliste prüfen:

```bash
minisign -Vm SHA256SUMS -P RWQ6B3QdOCsNb+itoA3DqCWWtzSEsDSWLzDD3i29Od0y3p9bUWRSQZuA
```

Erwartet: `Signature and comment signature verified`, darunter `Portpult 0.1.0`.

Das Paket gegen die Liste prüfen:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

Hinter dem Namen deiner Datei muss `OK` stehen. **Schlägt eine Prüfung fehl, starte die Datei nicht** und schreib mir über [landwehr.dev/kontakt](https://landwehr.dev/kontakt).

> Vergleiche den öffentlichen Schlüssel oben mit dem auf der [Download-Seite](https://landwehr.dev/portpult/download). Weichen sie ab, gilt die Download-Seite. Bitte eröffne dann ein Issue.

## 3. Installieren

```bash
# Debian, Ubuntu
sudo apt install ./Portpult_0.1.0_amd64.deb

# Fedora
sudo dnf install ./Portpult-0.1.0-1.x86_64.rpm

# openSUSE
sudo zypper install --allow-unsigned-rpm ./Portpult-0.1.0-1.x86_64.rpm
```

Das `.rpm` trägt keine eigene Paketsignatur. Deshalb ist Schritt 2 wichtig.

