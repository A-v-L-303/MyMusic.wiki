# Wiki-Index

**Zusammenfassung**: Inhaltsverzeichnis für das gesamte MyMusic-Wiki. Listet alle Wiki-Seiten mit einzeiliger Beschreibung, gegliedert nach Themenbereich.
**Quellen**: -
**Zuletzt aktualisiert**: 2026-08-31


---

## Projekt

- [[ausgangssituation]] - Persönlicher Kontext und Motivation für MyMusic.
- [[projektziel]] - Primär- und Sekundärziel des Projekts.
- [[ist-analyse]] - Aktueller Zustand der Sammlungsverwaltung.
- [[ziele]] - Vollständige Funktionsanforderungen: CRUD je Reiter, Dashboard, Volltext-Suche, optionale Features und zurückgestellte Anforderungen.
- [[feature-roadmap]] - MVP-Definition und Phaseneinteilung aller Features.
- [[nicht-funktionale-anforderungen]] - Geplante Qualitätsziele: Antwortzeiten, Skalierbarkeit, Verfügbarkeit, Browser-Kompatibilität, Responsiveness und Datenmenge.
- [[deployment-konzept]] - Deployment-Strategie für Development und Production.
- [[backup-konzept]] - Strategie zur Datensicherung und Wiederherstellung in der Production-Umgebung.
- [[planungsschritte]] - Checkliste aller Planungsschritte für MyMusic, gegliedert in sechs Phasen.

## Architektur

- [[architektur-übersicht]] - Gesamtarchitektur und Layer-Aufbau.
- [[angular-projektstruktur]] - Feature-basierte Ordnerstruktur, Routing-Hierarchie und Komponentenhierarchie der Angular-Anwendung.
- [[navigation-konzept]] - Einzeilige Kopfzeile (Brand, Navigation, Option-Dropdown, Suchfeld, Admin-Button, User-Bereich), Breitenbegrenzung auf 1080px und Responsive-Verhalten.
- [[ui-ux-konzept]] - Verbindliche UI/UX-Entscheidungen: Breadcrumbs, Delete-Bestätigung, Discogs-Flow, Empty/Loading States, Login-Flow.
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
- [[suche]] - Globale Volltextsuche über das Kopfzeilen-Suchfeld: liefert ausschließlich Records, Kriterien Record-Titel/Artist/Label/Genre/Land per ILIKE.

## Entwicklung

- [[codierrichtlinien]] - Namenskonventionen, Strukturregeln (GlobalUsing, Namespaces) und Verbote für Backend und Frontend.
- [[domain-regeln]] - Verbindliche Coding-Regeln für Entitäten und Value Objects.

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
- [[discogs-api]] - Externe Metadaten-API; serverseitig proxied über `/discogs/search` und `/discogs/releases/{id}`, RecordForm-Vorausfüllung außer Format.

## Sicherheit

- [[sicherheitskonzept]] - Status-Übersicht aller sicherheitsrelevanten Themen: Authentifizierung, Autorisierung, CORS, TLS, Secret Management u.a.

## Test

- [[grobe-testplanung]] - Sechs übergeordnete Prüfkriterien.
- [[unit-tests]] - Empfehlungen für Unit Tests je Architekturschicht (Handler, Mediator, ResponseBuilder, Filter).

## Datenbank

- [[er-modell]] - Vollständiges ER-Modell mit allen Tabellen, Feldern und Kardinalitäten.
- [[tabellenschema]] - PostgreSQL DDL-Schema mit Datentypen, Constraints und Fremdschlüsseln.

## Domain

- [[record]] - Schallplatten und CDs.
- [[zustandsbewertung]] - Goldmine-Standard: Zustandsstufen für Vinyl und CD (Mint bis Poor).
- [[record-track]] - Einzelne Tracks eines Records.
- [[artist]] - Künstler.
- [[label]] - Musiklabels.
- [[genre]] - Musikgenres, referenziert auf Track-Ebene.
- [[country]] - Herkunftsländer der Labels.
- [[country-referenzdaten]] - Vollständige Länder-Referenzliste (Code, Name) für die Country-Entität.

## Design System

- [[design-system-überblick]] - Zweck, Dateistruktur, visuelle Grundlagen und Verwendungshinweise des Design Systems.
- [[design-tokens]] - Alle Foundation-Tokens: Farb-Skalen, semantische Farben (Light/Dark), Typografie, Abstände, Radien, Elevation und Motion.
- [[komponenten-klassen]] - Alle CSS-Klassen: Buttons, Formfelder, Karten, Badges, Grade-Badges (Goldmine), Tabs, AppBar, Modal und Zustands-Klassen.
- [[tailwind-integration]] - Tailwind v3-Theme-Konfiguration, Farb-Aliases, Dark-Mode-Setup und Token-Mapping auf Utility-Klassen.
- [[ui-kit]] - Hi-Fi-Demo des Frontends: alle Oberflächen mit Mock-Daten im Browser öffenbar.

## User Stories

- [[user-stories-genre]] - Szenarien mit Akzeptanzkriterien für den Genre-Slice (Liste, Filter, Anlegen, Bearbeiten, Löschen, Mandantentrennung).
- [[user-stories-country]] - Szenario mit Akzeptanzkriterien für den Country-Slice (Länderliste abrufen, read-only Referenzdaten).
- [[user-stories-label]] - Szenarien mit Akzeptanzkriterien für den Label-Slice (Liste, Filter nach Name/Land, Anlegen, Bearbeiten, Löschen, Mandantentrennung).
- [[user-stories-artist]] - Szenarien mit Akzeptanzkriterien für den Artist-Slice (Liste, Filter nach Name, Anlegen, Bearbeiten, Löschen, Mandantentrennung; Label-Filter zurückgestellt auf Slice 6).
- [[user-stories-record]] - Szenarien mit Akzeptanzkriterien für den Record/Tracks-Slice (Liste, Filter, Sortierung, Anlegen, Bearbeiten, Löschen, Detailansicht, Cover-Upload, Track-CRUD).
- [[user-stories-authentifizierung]] - Szenarien mit Akzeptanzkriterien für den Angular-Login-Flow (Anmeldung über Keycloak, AuthGuard, HTTP-Interceptor, Token-Erneuerung, Sitzungsende, Logout, Keycloak-Custom-Theme im MyMusic-Design, Registrierung).
- [[user-stories-admin]] - Szenarien mit Akzeptanzkriterien für den Admin-Bereich (Userliste anzeigen, Zugriffsschutz auf Admin-Endpunkte, Benutzer inklusive App-Daten löschen, Benutzersuche nach Name/E-Mail/ID).
- [[user-stories-discogs]] - Szenarien mit Akzeptanzkriterien für die Discogs-Integration (Metadaten-Suche, Übernahme ins RecordForm, Rückfrage bei neuen Referenzen, Verhalten bei Discogs-Fehlern).
- [[user-stories-dashboard]] - Szenarien mit Akzeptanzkriterien für die Dashboard-Statistikseite (Kennzahlen-Kacheln, Verteilung nach Format, Top 10 Artists, Top 10 Labels, Verteilung nach Erscheinungsjahr, Verhalten bei leerer Sammlung).
- [[user-stories-benutzerprofil]] - Szenarien mit Akzeptanzkriterien für das Benutzerprofil-Modal (Benutzername anzeigen, E-Mail ändern inkl. Konfliktfall, Passwort ändern, keine Reauth-Pflicht).

## Glossar

- [[glossar]] - Verbindliche Begriffsdefinitionen: Bounded Context, Architektur-Bausteine, CQRS und projektspezifische Komponenten.
