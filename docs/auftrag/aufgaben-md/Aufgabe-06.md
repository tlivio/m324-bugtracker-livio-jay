# Aufgabe 06 – Deploy nach GitHub Packages

## Konfiguration

- Parent: `distributionManagement` mit `<id>github</id>` und `https://maven.pkg.github.com/USER/trackzilla`. **`USER` durch den eigenen GitHub-Namen in Kleinbuchstaben ersetzen.**
- `~/.m2/settings.xml`: `<server><id>github</id>` mit Benutzername und Token (Classic, `write:packages`, `read:packages`). Datei nie committen.
- Die vier Fat-JAR-Module haben `maven.deploy.skip=true`, damit nur die Library veröffentlicht wird.
- Deploy: `./mvnw -pl trackzilla-common -am deploy`. `-am` ist nötig, damit auch der Parent-POM veröffentlicht wird, sonst kann ein Konsument trackzilla-common nicht auflösen.

## Erwartung

Unter *Packages* erscheint `ch.clip.trackzilla-common` (und ein Package für den Parent). Ein zweiter Deploy derselben Release-Version wird abgelehnt (409 Conflict), SNAPSHOTs dürfen wiederholt deployt werden.

> Nicht ausgeführt: Deploy braucht ein GitHub-Konto und ein Token. Screenshots (Package, `settings.xml` mit geschwärztem Token) gehören zur Abgabe.
