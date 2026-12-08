# Aufgabe 10 – Image und Reflexion

## Image

`./mvnw -pl TicketManagement3 spring-boot:build-image` erzeugt mit Buildpacks (Paketo) ein Image. Docker muss laufen.
Start: `docker run -p 8080:8080 -e SERVER_PORT=8080 -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://host.docker.internal:8761/eureka/ <image>`

## Reflexion

1. **Artefakt-Typen:** Library-JAR (trackzilla-common), Fat-JAR (die Microservices), POM (Parent/BOM), Container-Image. Ablage im Maven-Repository bzw. in der Container-Registry.
2. **Breaking Change in trackzilla-common:** Bei einer neuen MAJOR-Version nutzt der alte Service weiter die alte Version, weil Releases unveränderlich sind, und bleibt lauffähig. Bei einer reinen SNAPSHOT-Linie bricht er beim nächsten Build. Darum MAJOR erhöhen, Services schrittweise migrieren, Kompatibilität in CI testen.
3. **Parent oder Modul:** Parent hat Versionen (BOMs, Java, interne Artefakte), Plugin-Management, Deploy-Ziel und gemeinsame Regeln. Das Modul hat seine konkreten Abhängigkeiten, Konfiguration und Code. Gehört etwas nicht in alle Module, gehört es nicht in `<dependencies>` des Parents.
4. **Risiken:** Tokens im Repository oder Log (Secrets und `settings.xml`, minimale Rechte, Ablaufdatum). Abhängigkeiten mit Schwachstellen (Dependabot, OWASP Dependency-Check). Dependency Confusion bei gleichnamigen Paketen und Actions von Dritten (Version pinnen).

> Nicht ausgeführt: Image-Build (ghcr.io-Schritt ist eine Erweiterung und nicht Teil von `release.yml`).
