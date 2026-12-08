# SemVer (Semantic Versioning)

SemVer ist eine Konvention für Versionsnummern, bei der die Nummer aussagt, **wie gross eine Änderung ist**. Spezifiziert ist sie auf [semver.org](https://semver.org).

## Das Schema: `MAJOR.MINOR.PATCH`

| Teil | Erhöhen, wenn … | Beispiel |
|---|---|---|
| **MAJOR** | die Änderung **nicht abwärtskompatibel** ist (Breaking Change) | `1.4.2` → `2.0.0` |
| **MINOR** | eine **neue, kompatible Funktion** dazukommt | `1.4.2` → `1.5.0` |
| **PATCH** | ein **kompatibler Bugfix** gemacht wird | `1.4.2` → `1.4.3` |

Wird eine Stelle erhöht, werden die Stellen rechts davon auf `0` gesetzt.

## Zusätze

- **Pre-Release:** `2.0.0-alpha`, `2.0.0-rc.1` (kommt *vor* `2.0.0`)
- **Build-Metadaten:** `1.0.0+20261208` (wird beim Versionsvergleich ignoriert)
- **`0.x.y`:** Anfangsentwicklung, alles kann sich jederzeit ändern

## Wozu?

Man erkennt an der Nummer, ob ein Update einer Abhängigkeit gefahrlos ist: Von `1.4.2` auf `1.4.3` oder `1.5.0` sollte nichts kaputtgehen, bei `2.0.0` muss man mit Anpassungen rechnen. Eine Garantie ist das aber nicht, denn es hängt davon ab, ob sich die Entwickler daran halten.

## Bezug zu Maven

```xml
<version>1.2.0-SNAPSHOT</version>
```

- `-SNAPSHOT` kennzeichnet in Maven einen **Entwicklungsstand**, der sich noch ändern kann.
- Ein Release hat keinen Zusatz (`1.2.0`) und sollte **nie mehr verändert** werden.

Ein typischer Ablauf ist: `1.2.0-SNAPSHOT` → Release `1.2.0` → weiterentwickeln als `1.3.0-SNAPSHOT`.
