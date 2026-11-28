# Technische Architektur – Vorschlag

> Dieses Dokument beschreibt einen möglichen Startaufbau. Die Technologien sind Empfehlungen, keine endgültig beschlossenen Implementierungsentscheidungen.

## Architekturprinzip

Für den Start wird ein modularer Monolith empfohlen. Er reduziert Betriebs- und Entwicklungsaufwand, erlaubt klare fachliche Grenzen und kann bei tatsächlichem Bedarf später in getrennte Dienste aufgeteilt werden.

## Vorgeschlagene Komponenten

- **Frontend:** Webanwendung mit TypeScript, beispielsweise Next.js.
- **Backend:** API und fachliche Dienste, beispielsweise Python/FastAPI.
- **Datenbank:** PostgreSQL für Benutzer, Fälle, Aufgaben, Regeln und Metadaten.
- **Dokumentenspeicher:** Verschlüsselter, S3-kompatibler Objektspeicher; Dokumentinhalte nicht unnötig in der relationalen Datenbank duplizieren.
- **Hintergrundaufgaben:** Queue für OCR, Dokumentverarbeitung und Erinnerungen.
- **OCR/PDF:** Lokal betreibbare Komponenten wie Tesseract und PyMuPDF als mögliche Bausteine.
- **Authentifizierung:** Sicheres Identitäts- und Sitzungsmanagement mit Mehrfaktoroption.

## Fachliche Module

1. Identität und Zugriff
2. Fallverwaltung
3. Prozess- und Regel-Engine
4. Wissensbasis und Quellenverwaltung
5. Dokumentenverarbeitung
6. Aufgaben und Fristen
7. Schreiben und Formularvorbereitung
8. Benachrichtigungen
9. Audit und Datenschutzfunktionen

## Datenmodell – erste Orientierung

Zentrale Entitäten können sein:
- User
- Case
- ProcessDefinition
- ProcessVersion
- CaseProcessInstance
- Task
- Requirement
- Document
- Source
- Rule
- Deadline
- EventLog

Jeder Fall muss auf eine konkrete Prozessversion verweisen. Änderungen an Prozessdefinitionen dürfen laufende Fälle nicht stillschweigend verändern.

## API- und Sicherheitsgrundsätze

- Serverseitige Autorisierung für jeden Zugriff auf Falldaten.
- Mandantentrennung und Schutz vor IDOR.
- Verschlüsselte Übertragung und angemessene Verschlüsselung gespeicherter Dokumente.
- Geheimnisse ausschließlich über sichere Secret-Verwaltung.
- Rate Limits, sichere Upload-Prüfungen und Größenbegrenzungen.
- Protokolle ohne unnötige personenbezogene Inhalte.
- Regelmäßige Backups und getestete Wiederherstellung.
- Export- und Löschprozesse für personenbezogene Daten.

## Betriebsmodell

Die Infrastruktur soll reproduzierbar, beobachtbar und wartbar sein. Umgebungen für Entwicklung, Test und Produktion sind zu trennen. Datenmigrationen, Backups, Monitoring und Sicherheitsupdates gehören zum Betriebskonzept.

## Vor Implementierungsbeginn zu klären

- Hosting- und Datenstandort
- Bedrohungsmodell und Rollenmodell
- Authentifizierungsanbieter
- Aufbewahrungs- und Löschfristen
- Barrierefreiheitsanforderungen
- Last- und Verfügbarkeitsziele
- Lizenz- und Open-Source-Strategie
