# Entscheidungsprotokoll

Dieses Dokument hält bestätigte Projektentscheidungen und ausdrücklich noch offene Vorschläge auseinander. Neue Entscheidungen sollen mit Datum, Status und Begründung ergänzt werden.

## Bestätigte Entscheidungen

| Thema | Entscheidung | Status |
|---|---|---|
| Projektname | SOSBürokratie | Beschlossen |
| Startregion | Deutschland | Beschlossen |
| Langfristige Ausrichtung | Internationale Erweiterung ist perspektivisch vorgesehen | Beschlossen |
| Kostenmodell | Für alle Menschen kostenlos; keine essenziellen Funktionen hinter einer Paywall | Beschlossen |
| Technischer Ansatz | So wenig KI wie sinnvoll; fachlicher Kern primär regelbasiert | Beschlossen |
| Produktfokus | Begleitung vollständiger Verwaltungsprozesse statt bloßer Einzelantworten | Beschlossen |
| Zielgruppe | Alle Menschen, unabhängig von Alter oder Lebenssituation | Beschlossen |

## Fachliche Leitplanken

- Fachliche Regeln müssen deterministisch, testbar und nachvollziehbar sein.
- Informationen müssen auf überprüfbare Quellen zurückgeführt werden können.
- Quellen und Regeln benötigen Gültigkeits- bzw. Prüfstände.
- Regionale und zeitliche Unterschiede müssen ausdrücklich modelliert werden.
- Unklare Sachverhalte dürfen nicht als sichere Ergebnisse dargestellt werden.
- Nutzerinnen und Nutzer behalten die Kontrolle über ihre Daten und Handlungen.
- Eine automatische Übermittlung erfolgt niemals ohne ausdrückliche Freigabe.

## Vorschläge – noch nicht beschlossen

| Thema | Vorschlag | Status |
|---|---|---|
| Erster Pilotprozess | Wohngeld | Zu prüfen |
| Frontend | Next.js mit TypeScript | Architekturvorschlag |
| Backend | Python mit FastAPI | Architekturvorschlag |
| Datenbank | PostgreSQL | Architekturvorschlag |
| Dokumentenspeicher | Verschlüsselter S3-kompatibler Objektspeicher | Architekturvorschlag |
| OCR | Tesseract als mögliche lokale OCR-Komponente | Architekturvorschlag |
| Architekturform | Modularer Monolith als Startpunkt | Architekturvorschlag |

## Änderungsverlauf

- 2026-11-28: Projektname und grundlegende Produktentscheidungen aus der Konzeptionsphase dokumentiert.
