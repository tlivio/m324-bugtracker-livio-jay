# Aufgabe 07 – Konsumieren

## Konsumenten-Projekt `trackzilla-reporting`

- Dependency `ch.clip:trackzilla-common:1.0.0`.
- `<repository>` mit `<id>github</id>` und der Package-URL. Die id muss mit `<server><id>` in `settings.xml` übereinstimmen.
- Vorher `rm -rf ~/.m2/repository/ch/clip/trackzilla-common`, dann `./mvnw -U clean package`. Im Log erscheint `Downloading from github: …`.

## Fehlerbilder

| Fehler | Meldung |
|---|---|
| falsche Repository-id | 401 Unauthorized (Zugangsdaten werden nicht gesendet) |
| Token abgelaufen oder ohne Recht | 401 bzw. 403 |
| falsche Version | `Could not find artifact …:9.9.9` |
| Parent nicht im Repository | `Non-resolvable parent POM` |

`-U` erzwingt die erneute Prüfung auf Updates.

> Nicht ausgeführt: braucht ein veröffentlichtes Package.
