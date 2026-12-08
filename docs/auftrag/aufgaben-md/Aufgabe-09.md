# Aufgabe 09 – CD-Pipeline

## `.github/workflows/release.yml`

- Trigger: `push` auf Tags `v*`. Berechtigungen: `contents: write`, `packages: write`.
- `setup-java@v4` mit `server-id: github`, `server-username: GITHUB_ACTOR`, `server-password: GITHUB_TOKEN`.
- Version aus dem Tag: `./mvnw -B versions:set -DnewVersion="${GITHUB_REF_NAME#v}"` (aus `v1.0.1` wird `1.0.1`).
- **`./mvnw -B verify`** baut alle Module, damit die Fat-JARs vorhanden sind. Ohne diesen Schritt würde das Release keine Dateien anhängen.
- `./mvnw -B -pl trackzilla-common -am deploy` mit `GITHUB_ACTOR` und `secrets.GITHUB_TOKEN`. Ein persönliches Token ist nicht nötig.
- `softprops/action-gh-release@v2` hängt die Fat-JARs an das Release.

## Ablauf

Entwickler → `git push` (Tag) → GitHub → Actions-Runner (`versions:set`, `verify`, `deploy`) → GitHub Packages → Build des Konsumenten lädt das Artefakt.

## Erweiterung

Snapshot-Deploy bei jedem Push auf `main`, Release-Deploy nur bei Tag. Die Trennung geschieht über den Trigger (Branch gegen Tag), nicht über Bedingungen im Code.

> Nicht ausgeführt: der Workflow lief nicht auf GitHub.
