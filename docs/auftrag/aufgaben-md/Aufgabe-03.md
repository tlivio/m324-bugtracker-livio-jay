# Aufgabe 03 – trackzilla-common

## Modul

`trackzilla-common/pom.xml`: packaging `jar`, nur `junit-jupiter` (test), **kein** `spring-boot-maven-plugin`.

Paket `ch.clip.trackzilla.common`: `PersonDto` (Record mit `fullName()`), `TicketDto`, `ErrorResponse`.
Tests: `PersonDtoTest` (2 Tests, grün).

## Kontrolle

- `./mvnw -pl trackzilla-common clean install`, danach liegen in `~/.m2/repository/ch/clip/trackzilla-common/<version>/` `.jar`, `.pom` und `maven-metadata-local.xml`.
- `jar tf` zeigt `ch/clip/trackzilla/common/PersonDto.class` direkt im Wurzelpaket, ohne `BOOT-INF/`.

## Library-JAR gegen Fat-JAR

Ein Library-JAR enthält nur den eigenen Code, die Abhängigkeiten stehen in der `.pom`, der Konsument löst sie auf.
Ein Fat-JAR enthält alle Abhängigkeiten (`BOOT-INF/lib`) und einen Loader und wird direkt mit `java -jar` gestartet.
Bibliotheken werden in Repositories veröffentlicht, Fat-JARs deployt und ausgeführt. Ein Fat-JAR kann nicht als Dependency eingebunden werden, weil seine Klassen unter `BOOT-INF/classes` liegen.
