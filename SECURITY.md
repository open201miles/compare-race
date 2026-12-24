# Security Policy / Sicherheitsrichtlinie

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

## Supported Versions / Unterstützte Versionen

| Version | Supported / Unterstützt |
| ------- | ----------------------- |
| 0.6.x   | :white_check_mark:      |
| < 0.6   | :x:                     |

---

## English Security Policy

### Core Security & Process Isolation Principles

`compare-race` executes benchmark and arbitration prompts across multiple language model backends. It is built with rigorous process isolation and local execution standards:

1. **Local Execution & Naivety Guard:**
   - Prompt races run locally or against configured user endpoints without third-party telemetry, tracking, or unexpected background network egress.
   - When configured with `lane_workdir`, spawned CLI lane subprocesses are strictly isolated into a designated working directory to prevent leaking repository hooks, instructions, or evaluation criteria into the model's runtime context.

2. **Credential & Secret Protection:**
   - Model API keys and credentials are read exclusively from user environment variables or local ignored config files (`compare-race.config.json`).
   - Secrets and session tokens are never committed to version control and are explicitly listed in `.gitignore`.

3. **Deterministic Evaluation:**
   - Mechanical format checks and evaluation rubrics operate deterministically on local output artifacts.

### Reporting a Vulnerability

If you discover a security vulnerability in `compare-race`, please report it privately:

1. **GitHub Security Advisory (Preferred):** [Report a vulnerability](https://github.com/open201miles/compare-race/security/advisories/new) on the Security tab of this repository.
2. **Fallback if that link shows no reporting form** (private reporting is not enabled for this repository): open a [detail-free security contact request](https://github.com/open201miles/compare-race/issues/new?title=Security%20contact%20request) that contains only the words "Security contact request" - no vulnerability details, logs, paths or data. A maintainer will then arrange a private channel.

There is currently no monitored security mailbox; please do not report by e-mail.

**Response targets** (best-effort maintainer targets, not a contractual guarantee):
- **Acknowledgment:** Within 48 hours.
- **Triage & Status Assessment:** Within 5 business days.
- **Remediation & Release Coordination:** As rapidly as verified testing permits.

Please do not disclose potential vulnerabilities publicly in issues or pull requests.

---

## Deutsche Sicherheitsrichtlinie (German)

### Sicherheits- und Prozessisolationsgrundsätze

`compare-race` führt Benchmark- und Schiedsrichter-Prompts über mehrere Sprachmodell-Spuren aus. Das Modul folgt strikten Grundsätzen der Prozessisolation und des Datenschutzes:

1. **Lokale Ausführung & Naivitäts-Schutz:**
   - Prompts werden lokal oder über direkt vom Nutzer konfigurierte Endpunkte abgewickelt, ohne Drittanbieter-Telemetrie oder unautorisierte Netzwerkabflüsse.
   - Durch das `lane_workdir`-System können gespawnte CLI-Kindprozesse in neutrale Arbeitsverzeichnisse isoliert werden, um ein Auslesen von Projekt-Hooks oder Testrubriken zuverlässig zu verhindern.

2. **Schutz von Anmeldedaten und Schlüsseln:**
   - API-Schlüssel werden ausschließlich aus lokalen Umgebungsvariablen oder lokalen Konfigurationsdateien (`compare-race.config.json`) geladen.
   - Vertrauliche Dateien und Umgebungsvariablen sind durch `.gitignore` vor unbeabsichtigtem Commit geschützt.

3. **Deterministische Artefaktauswertung:**
   - Mechanische Formatprüfungen und Auswertungen erfolgen direkt und deterministisch auf den gespeicherten Textartefakten.

### Sicherheitslücke melden

Wenn Sie eine Sicherheitslücke entdecken, melden Sie diese bitte vertraulich:

1. **GitHub Security Advisory (Bevorzugt):** [Sicherheitslücke melden](https://github.com/open201miles/compare-race/security/advisories/new) im Security-Tab dieses Repositories.
2. **Ausweichweg, falls der Link kein Meldeformular zeigt** (private Meldungen sind für dieses Repository nicht aktiviert): Eröffnen Sie eine [detailfreie Kontaktanfrage](https://github.com/open201miles/compare-race/issues/new?title=Security%20contact%20request), die nur die Worte "Security contact request" enthält - keine Details zur Lücke, keine Logs, Pfade oder Daten. Ein Maintainer vereinbart dann einen privaten Kanal.

Derzeit gibt es kein überwachtes Security-Postfach; bitte nicht per E-Mail melden.

**Reaktionsziele** (Bemühenszusagen der Maintainer, keine vertragliche Garantie):
- **Eingangsbestätigung:** Innerhalb von 48 Stunden.
- **Ersteinschätzung (Triage):** Innerhalb von 5 Werktagen.
- **Behebung:** Nach erfolgreicher Verifikation in der Testsuite.
