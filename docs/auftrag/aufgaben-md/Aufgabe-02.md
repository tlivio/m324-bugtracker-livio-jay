# Aufgabe 02 – Parent-POM

## Umsetzung (siehe `pom.xml`)

- Parent erbt von `spring-boot-starter-parent:3.3.3`, `ch.clip:bugtracker`, packaging `pom`.
- `<modules>`: trackzilla-common, eureka-server, UserManagement3, TicketManagement3, ApplicationCatalog3.
- Properties: `java.version=17`, `spring-cloud.version=2023.0.3`, `h2.version=2.3.232`.
- `dependencyManagement`: Spring-Cloud-BOM und `ch.clip:trackzilla-common:${project.version}`.
- Kein `<dependencies>`-Block im Parent. **Begründung:** Eureka-Server braucht weder JPA noch H2. Was nicht alle Module brauchen, gehört nicht in den Parent.
- Kinder: `<parent>` auf `ch.clip:bugtracker` mit `relativePath ../pom.xml`, keine `<version>`-Tags mehr, keine doppelte Actuator-Dependency.
- ApplicationCatalog3 heisst jetzt `ch.clip:ApplicationCatalog3`.

## Kontrolle

`./mvnw -B clean verify` mit Java 21: Reactor Summary mit allen 6 Einträgen (Parent, trackzilla-common, eureka-server, UserManagement3, TicketManagement3, ApplicationCatalog3) **SUCCESS**.

`-pl TicketManagement3 -am` baut zusätzlich die Module, von denen TicketManagement3 abhängt (Parent, trackzilla-common). Ohne `-am` schlägt der Build fehl, wenn trackzilla-common nicht installiert ist.

> Java 17–21 verwenden. Mit Java 27 scheitert Lombok in TicketManagement3. Der Test in ApplicationCatalog3 braucht Docker (Testcontainers).
