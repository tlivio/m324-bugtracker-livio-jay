# Aufgabe 04 – Einbinden

## Umsetzung

- `trackzilla-common` steht in UserManagement3, TicketManagement3 und ApplicationCatalog3 als Dependency **ohne Version**. Die Version kommt aus `dependencyManagement` im Parent.
- `ApplicationCatalogApplication.demoData` nutzt `PersonDto` (`owner1.fullName()`, `owner1.role()`). Die REST-Antwort bleibt gleich.

## Reactor-Reihenfolge (gemessen)

Parent → trackzilla-common → eureka-server → UserManagement3 → TicketManagement3 → ApplicationCatalog3.
Maven sortiert nach Abhängigkeiten, die Reihenfolge in `<modules>` ist nur ein Hinweis.

## Fragen

- **Einzelnes Modul ohne Reactor:** `cd TicketManagement3 && ../mvnw package` funktioniert nur, wenn Parent und trackzilla-common mit `install` im lokalen Repository liegen. Darum baut CI immer vom Parent aus.
- **Scopes:** `compile` (Standard, überall), `provided` (nur Kompilieren, z. B. Lombok), `runtime` (nur zur Laufzeit, z. B. H2), `test` (nur Tests).
- **Eureka-Dashboard:** `http://localhost:8761` mit den drei Services. In diesem Dokument nicht geprüft.
