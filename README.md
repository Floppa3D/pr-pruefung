# PR-Prüfung

Gemeinsame Prüfungen, die in allen Repos bei jedem Pull Request laufen.
Eine Änderung hier gilt sofort überall.

| Prüfung | Bei Fund |
|---|---|
| Geheimnisse (API-Keys, Tokens, private Schlüssel) in allen Commits des PRs | rot |
| Verbotene Dateien (`.env`, `.dev.vars`, Schlüssel, Datenbanken, Kundenlisten, über 10 MB) | rot |
| Build und `npm test` | rot |
| Feste Kundendaten (IBAN, Mailadresse, Telefonnummer) in neuen Zeilen | Warnung |
| Schwere Lücken in npm-Paketen | Warnung |

## In einem Repo einschalten

Datei `.github/workflows/pr-pruefung.yml` anlegen:

```yaml
name: PR-Prüfung

on: pull_request

permissions:
  contents: read

jobs:
  pruefen:
    uses: Floppa3D/pr-pruefung/.github/workflows/pruefen.yml@main
```

Einstellungen, falls nötig, unter `with:`

| Name | Standard | Bedeutung |
|---|---|---|
| `ordner` | `.` | Ordner mit der `package.json` |
| `node` | `22` | Node-Version |
| `tests` | `true` | `npm test` ausführen |
| `kundendaten-streng` | `false` | Kundendaten machen den PR rot |

## Fehlalarme

- **Geheimnisse:** Fingerabdruck aus dem Protokoll in die Datei `.gitleaksignore` des Repos schreiben.
- **Kundendaten:** in `.github/kundendaten-erlaubt.txt` des Repos eintragen, je Zeile ein erlaubter Wert
  oder `datei:pfad/zur/datei` für eine ganze Datei.

## Wenn ein echter Schlüssel gefunden wird

Sofort beim Anbieter tauschen. Er steht schon im Verlauf auf GitHub, Löschen reicht nicht.

Dieses Repo ist öffentlich. Keine Schlüssel und keine Kundennamen hier ablegen.
