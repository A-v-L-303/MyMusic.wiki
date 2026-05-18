# CQRS

**Zusammenfassung**: Command Query Responsibility Segregation - schreibende und lesende Operationen werden in getrennte Modelle und Pfade aufgeteilt. In MyMusic als Eigenentwicklung umgesetzt, siehe [[cqrs-framework]].
**Quellen**: Architektur.md, CQRS Framework.md
**Zuletzt aktualisiert**: 2026-05-16

---

## Verwendung in MyMusic

CQRS ist ein zentrales Backend-Pattern in MyMusic. Es handelt sich um eine Eigenentwicklung, nicht um MediatR (Quelle: CQRS Framework.md). Die konkrete Umsetzung ist in [[cqrs-framework]] dokumentiert.

## Strukturkonvention

Commands liegen unter `commands/`, Queries unter `queries/` (Quelle: Architektur.md).

## Prinzip

- Commands ändern Zustand und kapseln Schreibvorgänge.
- Queries lesen Zustand und kapseln Leseanfragen.
- Jeweils eigene Handler entkoppeln Aufrufer und Implementierung.

## Verwandte Seiten

- [[cqrs-framework]]
- [[architektur-übersicht]]
- [[onion-architektur]]
- [[domain-driven-design]]
- [[repository-pattern]]
