# Aufgabe 08 – CI-Pipeline

## `.github/workflows/build.yml`

- Trigger: `push` und `pull_request` auf `main`.
- Schritte: `actions/checkout@v4`, `actions/setup-java@v4` (Temurin 17, `cache: maven`), `./mvnw -B verify`.
- `upload-artifact@v4` für `**/target/surefire-reports` (mit `if: always()`) und für die JARs der Services.
- Badge in der README: `![build](https://github.com/USER/trackzilla/actions/workflows/build.yml/badge.svg)`

## Fragen

- **`-B`** (Batch-Mode) unterdrückt Fortschrittsbalken und Farben im Log.
- **`verify`** führt mehr aus als `package`: auch Integrationstests und Prüfungen, und ist damit die richtige Phase für CI.
- Branch-Protection (*Require status checks*, Check `build`) blockiert den Merge bei roter Pipeline.
- Der Test in ApplicationCatalog3 braucht Docker. `ubuntu-latest` hat Docker vorinstalliert.

> Nicht ausgeführt: der Workflow lief nicht auf GitHub. Laufzeiten mit und ohne Cache selbst notieren.
