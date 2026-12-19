<div align="center">

<img src="assets/logo.png" alt="Portpult-Logo" width="112" height="112">

# Portpult

**SSH-Client für Linux mit SFTP und Serverdiagnose.**<br>
Terminal, Dateiübertragung, Editor und Serverdiagnose in einem Fenster. Du siehst, was sich auf dem Server geändert hat, und Produktivsysteme bleiben vor Versehen geschützt.

[![Version](https://img.shields.io/badge/Version-0.3.0-2f81f7)](https://landwehr.dev/portpult/download)
[![Plattform](https://img.shields.io/badge/Plattform-Linux%20x86__64-informational)](docs/install.de.md)
[![Sprachen](https://img.shields.io/badge/Oberfl%C3%A4che-DE%20%C2%B7%20EN%20%C2%B7%20FR%20%C2%B7%20ES-informational)](#funktionen)
[![Telemetrie](https://img.shields.io/badge/Telemetrie-keine-brightgreen)](#datenschutz)

[**Herunterladen**](https://landwehr.dev/portpult/download) · [Website](https://portpult.landwehr.dev) · [SSH-Ratgeber](https://portpult.landwehr.dev/ratgeber) · [Preise](#preise) · [Installation](docs/install.de.md) · [Änderungen](CHANGELOG.md) · [English](README.md)

<br>

<img src="assets/screens/evidence-and-timeline.png" alt="Metrikdialog mit CPU, Systemlast, Arbeitsspeicher, Dateisystem und Uptime. Daneben die Änderungszeitachse mit dem Eintrag „Tunnel geöffnet“ und den Knöpfen für Tabelle (CSV) und Bericht (HTML)." width="860">

<sub>Aufnahme der Entwicklungsversion mit Beispieldaten aus einer Testumgebung.</sub>

</div>

---

## Warum Portpult

- **Zuerst Linux.** Für alle, die Server regelmäßig betreuen. Windows und Android sind für später geplant, einen Termin gibt es nicht.
- **Sehen, was sich geändert hat.** Eine Änderungszeitachse pro Sitzung und Live-Metriken zeigen, was auf dem Server passiert ist.
- **Geschützte Produktivsysteme.** Pro Profil schaltest du „Nur lesen“ und die Bestätigung riskanter Aktionen ein.
- **Keine Telemetrie.** Portpult sendet keine Nutzungsdaten, Servernamen oder Schlüssel.
- **Free bleibt frei.** Alles, was Portpult heute kann, bleibt kostenlos, ohne Konto und ohne Lizenz. Pro schaltet Zusatzfunktionen frei, nie den Zugriff auf deine Profile oder Dateien.

## Funktionen

### Free

| | |
|---|---|
| **Sitzungen und Workbenches** | Mehrere Server gleichzeitig offen, Sitzungen nebeneinander auf einer Arbeitsfläche. |
| **Dateien per SFTP** | Hoch- und herunterladen, Ordner per Doppelklick öffnen. Bei Konflikten wählst du zwischen Überspringen, Umbenennen und Ersetzen. Mehrere Einträge lassen sich auf einmal löschen, nach Rückfrage. |
| **Editor** | Dateien auf dem Server direkt bearbeiten, ohne Umweg über eine lokale Kopie. |
| **Serverdiagnose** | Live-Metriken, eine Änderungszeitachse pro Sitzung und eine Verbindungsdiagnose, wenn etwas nicht klappt. |
| **Schlüssel und Sicherheit** | Passphrasen im Schlüsselbund des Systems, FIDO2-Sticks, eine Schlüsselbibliothek und eine Warnung bei geändertem Hostschlüssel. |
| **Aussehen und Sprache** | Alle Farbpaletten sind frei. Die Oberfläche gibt es auf Deutsch, Englisch, Französisch und Spanisch. |

### Pro

| | |
|---|---|
| **Tresor** | Zugangsdaten verschlüsselt auf diesem Rechner, mit Suche, Auto-Sperre und geleerter Zwischenablage. |
| **Installationshelfer** | Geprüfte Installationen mit Vorschau des genauen Befehls und Bestätigung vor der Ausführung. |
| **Produktionsschutz** | Nur-Lesen-Modus pro Profil und Bestätigung riskanter Aktionen, damit auf Produktivservern nichts versehentlich passiert. |
| **Nachweis** | Exportierbarer Änderungsnachweis und Prüfsummenberichte, ohne Inhalte und Zugangsdaten. |
| **Runbooks** | Abläufe mit Variablen und Bestätigung auf Produktivservern. |
| **Ordnervergleich** | Lokale und entfernte Ordner nebeneinander vergleichen, bevor du hochlädst oder ersetzt. |
| **Jump-Hosts und Tunnel** | Verbindungen über Zwischenserver und Port-Forwarding, mit Übersicht der offenen Tunnel. |
| **Betrieb** | Seit deinem letzten Besuch: Dienste, Ports, Cronjobs, Konfigurationen und SSH-Zugänge vergleichen. Nur lesend, lokal gespeichert. |
| **Wächter** | Teil von Betrieb: Ein Prüfskript auf deinem Server meldet sich über ntfy, auch wenn dein Rechner aus ist. Dateien und Befehle siehst du vor dem Einrichten. Die Zustellung ist nicht garantiert. |

### Was die Pro-Funktionen nicht leisten

- **Nur lesen** sperrt die Dateifunktionen von Portpult. Das Terminal schützt es nicht: Dort kannst du weiterhin jeden Befehl absetzen.
- **Ordnervergleich:** „Gleich“ nach Größe und Änderungszeit ist nur ein Hinweis. Verlässlich ist erst die Prüfsumme einer einzelnen Datei.
- **Jump-Hosts und Tunnel** brauchen einen SSH-Agenten oder einen Standardschlüssel. Weitergeleitet wird nur lokal, auf `127.0.0.1`.
- **Betrieb** liest nur. Ein Unterschied belegt nicht, wer oder was ihn verursacht hat. Dienstzustände brauchen systemd.
- **Nachweis** enthält nur Ereignisse, die Portpult selbst aufgenommen hat (bis zu 200 pro Sitzung). Über Eingaben im Terminal sagt er nichts aus.

## SSH-Ratgeber

Kostenlose Anleitungen für alle, die Server betreuen, mit kopierbaren Befehlen und ihren Grenzen. Die Befehle sind gegen die Handbücher von OpenSSH und rsync geprüft:

- [SSH-Tunnel: `ssh -L`, `-R` und `-D`](https://portpult.landwehr.dev/ratgeber/ssh-tunnel-einrichten)
- [Jump-Hosts: `ssh -J` und `ProxyJump`](https://portpult.landwehr.dev/ratgeber/ssh-jump-host-proxyjump)
- [SSH-Schlüssel erzeugen mit ed25519](https://portpult.landwehr.dev/ratgeber/ssh-schluessel-erzeugen)
- [Die Datei `~/.ssh/config`](https://portpult.landwehr.dev/ratgeber/ssh-config-datei)
- [Ordner vergleichen mit rsync und Prüfsummen](https://portpult.landwehr.dev/ratgeber/ordner-vergleichen-sftp-rsync)
- [„REMOTE HOST IDENTIFICATION HAS CHANGED“](https://portpult.landwehr.dev/ratgeber/ssh-hostschluessel-warnung)
- [SSH-Verbindung klappt nicht: Fehlersuche](https://portpult.landwehr.dev/ratgeber/ssh-verbindung-fehlersuche)
- [Zugangsdaten für Server sicher aufbewahren](https://portpult.landwehr.dev/ratgeber/zugangsdaten-sicher-aufbewahren)

## Bilder

<table>
<tr>
<td colspan="2" align="center"><img src="assets/screens/operations.png" alt="Betriebsansicht mit zwei neuen und einer geänderten Angabe: Dienst backup.service fehlgeschlagen, neuer Benutzer deploy-neu, neuer Cronjob nachtsicherung." width="640"><br><sub><b>Betrieb.</b> Was sich seit deinem letzten Besuch geändert hat.</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/screens/vault.png" alt="Tresor mit dem Eintrag „Hosting-Zugang“. Benutzer und Adresse sind sichtbar, das Passwort ist verborgen."><br><sub><b>Tresor.</b> Verschlüsselt mit AES-256-GCM, Schlüssel per Argon2id aus deiner Passphrase, sperrt sich nach fünf Minuten ohne Bedienung.</sub></td>
<td width="50%"><img src="assets/screens/folder-compare.png" alt="Ordnervergleich mit zwei gleichen Dateien, einer Datei nur lokal und einer Datei nur auf dem Server."><br><sub><b>Ordnervergleich.</b> Gleich, nur lokal, nur auf dem Server.</sub></td>
</tr>
<tr>
<td><img src="assets/screens/runbooks.png" alt="Runbook-Liste mit dem Eintrag „Dienststatus prüfen“, der Kennzeichnung „nur lesend“ und den Knöpfen Ausführen, Bearbeiten und Löschen."><br><sub><b>Runbooks.</b> Portpult zeigt vor dem Start den genauen Befehl.</sub></td>
<td><img src="assets/screens/tunnels.png" alt="Tunnel-Dialog mit einem offenen Tunnel von einem lokalen Port zu 127.0.0.1:8080."><br><sub><b>Jump-Hosts und Tunnel.</b> Wie <code>ssh -L</code>, lauscht nur auf 127.0.0.1.</sub></td>
</tr>
<tr>
<td><img src="assets/screens/production-guard.png" alt="Profildialog mit eingeschaltetem Schalter „Nur lesen“ und ausgeschaltetem Schalter „Riskante Aktionen bestätigen“." width="260"><br><sub><b>Produktionsschutz.</b> „Nur lesen“ und Bestätigung riskanter Aktionen pro Profil.</sub></td>
<td><img src="assets/screens/free-and-pro.png" alt="Premium-Reiter der Einstellungen mit der Stufe Pro. Alle acht Pro-Funktionen sind freigeschaltet." width="380"><br><sub><b>Free und Pro.</b> Acht Werkzeuge, die auf deinem Rechner laufen.</sub></td>
</tr>
</table>

<sub>Aufnahmen der Entwicklungsversion. Server, Ordner und Zugangsdaten sind Beispieldaten aus einer Testumgebung.</sub>

## Installation

Portpult 0.3.0 gibt es für **Linux x86_64** als `.deb` (Debian, Ubuntu) und `.rpm` (Fedora, openSUSE).

1. Die **[Download-Seite](https://landwehr.dev/portpult/download)** öffnen.
2. Das Paket zusammen mit `SHA256SUMS` und `SHA256SUMS.minisig` herunterladen.
3. Signatur und Prüfsumme prüfen, dann installieren.

Voraussetzung sind glibc 2.39 oder neuer, WebKitGTK 4.1 und OpenSSL 3. Ältere Systeme wie Ubuntu 22.04, Linux Mint 21 oder Debian 12 werden nicht unterstützt. Für Arch Linux gibt es noch kein Paket.

Befehle Schritt für Schritt: **[docs/install.de.md](docs/install.de.md)**.

> Die Download-Seite ist die einzige Bezugsquelle für Pakete. Dieses Repository enthält keine Programmdateien.

## Preise

Pro gibt es auf drei Wegen mit demselben Umfang:

| Monatsabo | Jahresabo *(Standardangebot)* | Einmalkauf |
|---|---|---|
| **5 €** im Monat | **45 €** im Jahr | **99 €** einmalig |

Alle Preise sind Endpreise. Nach § 19 UStG wird keine Umsatzsteuer ausgewiesen. Abos sind jederzeit kündbar. **[Pro kaufen](https://landwehr.dev/portpult/kaufen)**

## Datenschutz

- **Keine Telemetrie:** Nutzungsdaten, Servernamen und Schlüssel verlassen deinen Rechner nicht.
- **Wächter:** Richtest du ihn ein, sendet das Skript auf deinem Server Meldungen an den ntfy-Dienst, den du wählst (voreingestellt: ntfy.sh, nicht von mir betrieben). Wer das Topic kennt, kann sie dort mitlesen.
- **Update-Suche:** nur, wenn du sie auslöst oder die anfangs ausgeschaltete automatische Suche einschaltest (dann höchstens einmal täglich). Übertragen werden die technisch nötigen Verbindungsdaten, vor allem deine IP-Adresse und die Kennung „Portpult“ mit Versionsnummer, aber keine Geräte-ID, kein Konto und keine Nutzungsdaten.
- **Anmeldung und Lizenz:** Nur wenn du das Programm mit einem Konto anmeldest, übermittelt es eine zufällig erzeugte Geräte-ID, ein Gerätegeheimnis und die Gerätebezeichnung und prüft die Lizenz danach etwa einmal täglich.

Einzelheiten: [Datenschutzerklärung](https://portpult.landwehr.dev/datenschutz) (Website und Programm).

## Hilfe und Sicherheit

- **Fragen und Fehler:** [Issue eröffnen](../../issues/new/choose). Bitte **keine** Servernamen, IP-Adressen, Schlüssel, Passwörter oder Protokolle mit solchen Angaben posten.
- **Konto, Kauf, Rechnung:** [landwehr.dev/kontakt](https://landwehr.dev/kontakt) (nicht über Issues).
- **Sicherheitslücken:** nicht öffentlich, siehe [SECURITY.md](SECURITY.md).

## Lizenz

Portpult ist proprietäre Software. Die kostenlosen Funktionen darfst du ohne Konto kostenlos nutzen, für Pro gelten die [Nutzungsbedingungen](https://landwehr.dev/portpult/bedingungen). Dieses Repository enthält nur Dokumentation und Bilder, keinen Quellcode. © Chris Pascal Landwehr. Alle Rechte vorbehalten.

---

<div align="center">
<sub>Ein Programm von <a href="https://landwehr.dev">landwehr.dev</a>, Chris Pascal Landwehr, Minden · <a href="https://landwehr.dev/impressum">Impressum</a> · <a href="https://portpult.landwehr.dev/datenschutz">Datenschutz</a></sub>
</div>
