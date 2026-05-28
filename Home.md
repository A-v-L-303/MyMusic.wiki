# Wiki-Index

**Zusammenfassung**: Inhaltsverzeichnis für das gesamte MyMusic-Wiki. Listet alle Wiki-Seiten mit einzeiliger Beschreibung, gegliedert nach Themenbereich.
**Zuletzt aktualisiert**: 2026-05-28

---

## Projekt

- [[ausgangssituation]] - Persönlicher Kontext und Motivation für MyMusic.
- [[projektziel]] - Primär- und Sekundärziel des Projekts.
- [[ist-analyse]] - Aktueller Zustand der Sammlungsverwaltung.
- [[ziele]] - Konkrete Funktionsanforderungen je Reiter.
- [[feature-roadmap]] - MVP-Definition und Phaseneinteilung aller Features.
- [[nicht-funktionale-anforderungen]] - Geplante Qualitätsziele: Antwortzeiten, Skalierbarkeit, Verfügbarkeit, Browser-Kompatibilität, Responsiveness und Datenmenge.
- [[deployment-konzept]] - Deployment-Strategie für Development und Production.
- [[backup-konzept]] - Strategie zur Datensicherung und Wiederherstellung in der Production-Umgebung.

## Tech-Stack

- [[tech-stack-anwendung]] - Komponenten der Anwendung im Überblick.
- [[tech-stack-planung]] - Werkzeuge für Planung und Implementierung.
- [[postgresql]] - Relationale Datenbank als Persistenzschicht.
- [[entity-framework]] - ORM für den Datenzugriff auf PostgreSQL.
- [[minimal-api]] - ASP.NET-Core-Stil für HTTP-Endpunkte.
- [[tailwind-css]] - CSS-Framework für das Frontend-Styling.
- [[keycloak]] - Identitäts- und Zugriffsmanagement.
- [[angular]] - Frontend-Framework für den Client.
- [[docker]] - Containerisierungs-Basis für Development und Production.
- [[dotnet-aspire]] - Orchestrierung verteilter .NET-Anwendungen.
- [[serilog-seq]] - Strukturiertes Logging und Aggregation.
- [[xunit]] - Test-Framework für .NET.
- [[fluent-validation]] - Validierungsbibliothek: Pipeline-Decorator vor CQRS-Handlern, keine DataAnnotations auf Commands.
- [[swagger]] - OpenAPI-Spezifikation und UI für die Endpunkte.
- [[discogs-api]] - Externe Metadaten-API; serverseitig proxied über `/discogs/search`.

## Architektur

- [[architektur-übersicht]] - Gesamtarchitektur und Layer-Aufbau.
- [[onion-architektur]] - Architekturmuster für das Backend.
- [[domain-driven-design]] - Domain-zentrischer Entwurfsansatz.
- [[cqrs]] - Command Query Responsibility Segregation.
- [[cqrs-framework]] - Eigenimplementierung des CQRS ohne MediatR.
- [[repository-pattern]] - Generisches Repository für Datenzugriff.
- [[application-layer]] - Verzeichnisstruktur, ResponseBuilder, ExceptionManager und Feature-Checkliste.
- [[design-patterns]] - Überblick aller eingesetzten Design Patterns.
- [[aspire-orchestrierung]] - Konkrete Planung: Dienste, Boot-Reihenfolge, Service Discovery und Berechtigungskonzept.
- [[fehler-und-ausnahmekonzept]] - Fehlerklassen und deren Darstellung im Frontend (Modal, Inline, Redirect).
- [[api-endpunkte]] - Planungsübersicht aller REST-Endpunkte mit HTTP-Methode, Pfad und Zweck.
- [[navigation-konzept]] - Tab-Leiste, Option-Dropdown, Suchfeld, User-Bereich, Admin-Tab und Responsive-Verhalten.
- [[angular-projektstruktur]] - Feature-basierte Ordnerstruktur, Routing-Hierarchie und Komponentenhierarchie der Angular-Anwendung.
- [[ui-ux-konzept]] - Verbindliche UI/UX-Entscheidungen: Breadcrumbs, Delete-Bestätigung, Discogs-Flow, Empty/Loading States, Login-Flow.

## Domain

- [[record]] - Schallplatten und CDs.
- [[zustandsbewertung]] - Goldmine-Standard: Zustandsstufen für Vinyl und CD (Mint bis Poor).
- [[record-track]] - Einzelne Tracks eines Records.
- [[artist]] - Künstler.
- [[label]] - Musiklabels.
- [[genre]] - Musikgenres, referenziert auf Track-Ebene.
- [[country]] - Herkunftsländer der Labels.

## Datenbank

- [[er-modell]] - Vollständiges ER-Modell mit allen Tabellen, Feldern und Kardinalitäten.
- [[tabellenschema]] - PostgreSQL DDL-Schema mit Datentypen, Constraints und Fremdschlüsseln.

## Test

- [[grobe-testplanung]] - Sechs übergeordnete Prüfkriterien.
- [[unit-tests]] - Empfehlungen für Unit Tests je Architekturschicht (Handler, Mediator, ResponseBuilder, Filter).

## Sicherheit

- [[sicherheitskonzept]] - Status-Übersicht aller sicherheitsrelevanten Themen: Authentifizierung, Autorisierung, CORS, TLS, Secret Management u.a.

## Entwicklung

- [[codierrichtlinien]] - Namenskonventionen, Strukturregeln und Verbote für Backend und Frontend.
- [[domain-regeln]] - Verbindliche Coding-Regeln für Entitäten und Value Objects.

## Glossar

- [[glossar]] - Verbindliche Begriffsdefinitionen: Bounded Context, Architektur-Bausteine, CQRS und projektspezifische Komponenten.
