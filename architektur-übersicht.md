# Architektur-Übersicht

**Zusammenfassung**: Gesamtarchitektur von MyMusic auf Basis von Onion Architektur, Domain Driven Design, eigenem CQRS und generischem Repository, gegliedert in Core-, Application-, Infrastructure- und API-Layer plus Angular-Frontend.
**Quellen**: Architektur.md
**Zuletzt aktualisiert**: 2026-05-17

---

## Backend-Architektur

Das Backend basiert auf den folgenden Bausteinen (Quelle: Architektur.md):

- [[onion-architektur]]
- [[domain-driven-design]]
- [[cqrs]] - Eigenentwicklung, siehe [[cqrs-framework]]
- [[repository-pattern]] - generisches Repository

## Layer

### Core (Domain) Layer

Enthält Entities, Value Objects, Aggregates und Domain Events (Quelle: Architektur.md).

### Application Layer

Use-Case-Interfaces (Command und Query) und Services (Quelle: Architektur.md).

### Infrastructure Layer

Datenzugriff via [[postgresql]] und [[entity-framework]] (Quelle: Datenbank Änderung.md).

### API Layer

Web APIs im Stil von [[minimal-api]] (Quelle: Architektur.md).

### Frontend

[[angular]]-Client (Version 21) (Quelle: Architektur.md).

## Cross-Cutting Concerns

[[cqrs]]: Commands liegen unter `commands/`, Queries unter `queries/` (Quelle: Architektur.md).

## Verwandte Seiten

- [[onion-architektur]]
- [[domain-driven-design]]
- [[cqrs]]
- [[cqrs-framework]]
- [[repository-pattern]]
- [[postgresql]]
- [[entity-framework]]
- [[tech-stack-anwendung]]
