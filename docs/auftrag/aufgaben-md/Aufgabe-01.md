# Aufgabe 01 – Ist-Analyse

## Module

| Modul | artifactId | packaging | Parent (Vorlage) | Spring Boot | Port | spring.application.name |
|---|---|---|---|---|---|---|
| Parent | bugtracker (`ch.clip`) | pom | spring-boot-starter-parent 3.1.5 | 3.1.5 | – | – |
| eureka-server | eureka-server | jar | spring-boot-starter-parent | 3.3.3 | 8761 | – |
| UserManagement3 | UserManagement3 | jar | spring-boot-starter-parent | 3.3.3 | 0 (zufällig) | user-management-service |
| TicketManagement3 | TicketManagement3 | jar | spring-boot-starter-parent | 3.3.3 | 0 (zufällig) | ticket-management-service |
| ApplicationCatalog3 | bugtracker (`ch.bbw`) | jar | spring-boot-starter-parent | 3.3.3 | 0 (zufällig) | application-catalog-service |

## Unstimmigkeiten

1. `eureka-server` fehlt in `<modules>` des Parents und wird im Reactor nie gebaut.
2. ApplicationCatalog3 hat `ch.bbw:bugtracker` und damit dieselbe artifactId wie der Parent (`ch.clip:bugtracker`).
3. Kein Modul erbt vom Projekt-Parent. Der Parent hat 3.1.5, die Module 3.3.3.
4. Der Parent deklariert JPA, Data-REST, H2 usw. für alle Kinder, was für eureka-server falsch wäre.
5. `spring-boot-starter-actuator` ist im Parent doppelt deklariert.
6. Hart codierte Versionen: h2 `2.3.232` in 3 Modulen, Eureka-Client `4.1.3` und spring-cloud-commons `4.1.4` in UserManagement3, `3.3.3` bei data-jpa/data-rest in ApplicationCatalog3.
7. `spring-cloud.version` steht in jedem Modul einzeln.

## Gemeinsame Basis der 3 Services

data-jpa, data-rest, actuator, eureka-client, h2 (siehe `./mvnw dependency:tree`).

> Hinweis: `docs/tree-<modul>.txt` und Screenshots gehören zur Abgabe der Lernenden und liegen hier nicht bei.
