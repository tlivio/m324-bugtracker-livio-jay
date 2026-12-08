# Aufgabe 05 – Versionierung

## Befehle

```
./mvnw versions:set -DnewVersion=1.0.0 -DgenerateBackupPoms=false
./mvnw clean install                      # z. B. UserManagement3-1.0.0.jar
git tag -a v1.0.0 -m "Release 1.0.0" && git push origin v1.0.0
./mvnw versions:set -DnewVersion=1.1.0-SNAPSHOT -DgenerateBackupPoms=false
```

Geändert werden Parent-Version und der `<parent>`-Verweis der 5 Module (6 POM-Dateien). Der aktuelle Stand der Lösung ist `1.1.0-SNAPSHOT`.

## SemVer

- Neues Feld `email` in `PersonDto`: **MINOR**, wenn der alte 4-Parameter-Konstruktor zusätzlich bleibt. Sonst ändert sich der Konstruktor des Records und es ist ein **MAJOR**.
- Feld entfernen oder umbenennen: **MAJOR**.
- Bugfix ohne API-Änderung: **PATCH**.

## SNAPSHOT gegen Release

Ein SNAPSHOT ist ein laufender Entwicklungsstand und darf überschrieben werden. Ein Release ist unveränderlich, sonst hätten zwei Konsumenten unter derselben Version unterschiedlichen Code und Builds wären nicht reproduzierbar.
