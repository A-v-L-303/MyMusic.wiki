# Architektur-Übersicht

**Zusammenfassung**: Gesamtarchitektur von MyMusic auf Basis von Onion Architektur, Domain Driven Design, eigenem CQRS und generischem Repository, gegliedert in Core-, Application-, Infrastructure- und API-Layer plus Angular-Frontend.
**Quellen**: Architektur.md
**Zuletzt aktualisiert**: 2026-07-15

---

## Backend-Architektur

Das Backend basiert auf den folgenden Bausteinen:

- [[onion-architektur]]
- [[domain-driven-design]]
- [[cqrs]] - Eigenentwicklung, siehe [[cqrs-framework]]
- [[repository-pattern]] - generisches Repository

## Layer

### Core (Domain) Layer

Enthält Entities, Value Objects, Aggregates und Domain Events.

### Application Layer

Use-Case-Interfaces (Command und Query) und Services.

### Infrastructure Layer

Datenzugriff via [[postgresql]] und [[entity-framework]].

### API Layer

Web APIs im Stil von [[minimal-api]].

### Frontend

[[angular]]-Client (Version 22).

## Cross-Cutting Concerns

[[cqrs]]: Commands liegen unter `commands/`, Queries unter `queries/`.

## Verwandte Seiten

- [[onion-architektur]]
- [[domain-driven-design]]
- [[cqrs]]
- [[cqrs-framework]]
- [[repository-pattern]]
- [[postgresql]]
- [[entity-framework]]
- [[tech-stack-anwendung]]
