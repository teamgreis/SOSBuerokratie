# Regelbasierte Prozess-Engine

## Zweck

Die Prozess-Engine bildet Verwaltungsabläufe als versionierte, nachvollziehbare Zustands- und Aufgabenmodelle ab. Sie soll aus bestätigten Angaben ableiten, welche Schritte für einen Fall relevant sind.

## Grundprinzipien

- **Deterministisch:** Gleiche Eingaben und dieselbe Prozessversion führen zum gleichen fachlichen Ergebnis.
- **Erklärbar:** Jede erzeugte Aufgabe und jede Regelentscheidung kann begründet werden.
- **Versioniert:** Regeln, Texte und Quellen haben Versions- und Gültigkeitsinformationen.
- **Testbar:** Regeln besitzen Positiv-, Negativ-, Grenz- und Regressionstests.
- **Sicher bei Änderungen:** Laufende Fälle bleiben an ihre Prozessversion gebunden. Ein Wechsel erfolgt kontrolliert und nachvollziehbar.

## Prozessdefinition

Eine Prozessdefinition sollte mindestens enthalten:
- eindeutige ID und Versionsnummer,
- Titel und verständliche Beschreibung,
- Gültigkeitszeitraum,
- Zuständigkeits- und Regionalitätsmodell,
- Fragen und Datentypen,
- Bedingungen und Regelverknüpfungen,
- Aufgaben und Abhängigkeiten,
- benötigte Nachweise,
- Fristenlogik mit fachlicher Quelle,
- Quellenverweise und Prüfdatum,
- Eskalations- und Beratungsregeln.

## Regelentscheidung

Jede fachliche Ableitung soll dokumentieren:
1. Welche Eingaben wurden verwendet?
2. Welche Regel wurde angewendet?
3. Welche Prozessversion war aktiv?
4. Welche Quelle stützt die Regel?
5. Welche Unsicherheit oder regionale Einschränkung besteht?
6. Wann wurde die Regel zuletzt fachlich geprüft?

## Fristen

Fristen sind besonders kritisch. Das System darf sie nur berechnen, wenn Auslöser, gesetzliche Grundlage, Fristart, Kalenderregeln und mögliche Sonderfälle ausreichend verifiziert sind. Andernfalls muss es auf die Prüfung durch eine qualifizierte Stelle hinweisen und darf keinen verbindlichen Termin behaupten.

## KI-Abgrenzung

KI kann optional beim Erkennen von Dokumenttypen oder beim Formulieren verständlicher Erklärungen unterstützen. Sie darf keine ungeprüften Rechtsfolgen, Ansprüche oder Fristen festlegen. Jede extrahierte Information muss als unsicher erkennbar sein und vor Verwendung durch die betroffene Person bestätigt werden.
