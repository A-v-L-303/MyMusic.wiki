# Repository-Pattern

**Zusammenfassung**: Datenzugriffsabstraktion zwischen Domain und Persistenz. In MyMusic als generisches Repository implementiert und direkt per `IRepository<T>` in den CQRS-Handlern injiziert.
**Quellen**: Architektur.md, CQRS Framework.md, Datenbank Änderung.md
**Zuletzt aktualisiert**: 2026-05-18

---

## Verwendung in MyMusic

Das Backend nutzt ein generisches Repository (Quelle: Architektur.md). In jedem CQRS-Handler wird `IRepository<T>` direkt per Dependency Injection für den Datenzugriff verwendet.

Konkrete Implementierungen liegen im Infrastructure Layer und basieren auf [[postgresql]] über [[entity-framework]] (Quelle: Datenbank Änderung.md).

## Zweck

- Entkopplung der Domain von der konkreten Datenbanktechnologie.
- Einheitlicher Zugriffspunkt für Persistenzoperationen.
- Testbarkeit durch ersetzbare Implementierungen.

## Verwandte Seiten

- [[architektur-übersicht]]
- [[cqrs-framework]]
- [[postgresql]]
- [[entity-framework]]
- [[onion-architektur]]
