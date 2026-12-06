# Security policy

## Reporting a vulnerability

**Please do not report security problems in a public issue.**

- **Preferred:** use GitHub's private reporting: *Security* tab → *Report a vulnerability*.
- **Alternative:** write to [kontakt@landwehr.dev](mailto:kontakt@landwehr.dev) with the subject “Portpult security”.

Please include the Portpult version, your distribution, what you observed and the steps to reproduce it. Do not send real server names, IP addresses, keys or passwords. A short description is enough, I will ask if I need more.

I will confirm receipt as soon as I can, tell you whether I can reproduce the problem, and credit you in the changelog if you like. Please give me reasonable time to fix it before you publish details.

## Supported versions

| Version | Supported |
|---|---|
| 0.1.x | yes |

## Verify what you install

Every package is listed in a signed `SHA256SUMS`. Steps: [docs/install.md](docs/install.md). If a signature or checksum does not match, do not run the file and tell me.

## Out of scope

Portpult's *read-only* mode locks the file functions of the app. It does not restrict the terminal, where any command can still be entered. This is documented behavior, not a vulnerability.

---

# Sicherheitshinweis (Deutsch)

**Bitte melde Sicherheitsprobleme nicht in einem öffentlichen Issue.** Nutze die private Meldung von GitHub (Reiter *Security* → *Report a vulnerability*) oder schreib an [kontakt@landwehr.dev](mailto:kontakt@landwehr.dev) mit dem Betreff „Portpult Sicherheit“. Nenne Version, Distribution, Beobachtung und Schritte zum Nachstellen, aber keine echten Servernamen, IP-Adressen, Schlüssel oder Passwörter. Der Nur-Lesen-Modus sperrt nur die Dateifunktionen der App, nicht das Terminal. Das ist dokumentiertes Verhalten und keine Sicherheitslücke.
