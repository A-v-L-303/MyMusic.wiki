# Domain-Driven-Design

**Zusammenfassung**: Entwurfsansatz, der die fachliche Domäne ins Zentrum der Software stellt. In MyMusic Grundlage für den Core Layer mit Entities, Value Objects, Aggregates und Domain Events.
**Quellen**: Architektur.md
**Zuletzt aktualisiert**: 2026-05-23

---

## Verwendung in MyMusic

MyMusic setzt Domain Driven Design im Backend ein (Quelle: Architektur.md). Im Core Layer existieren laut Quelle die Bausteine:

- Entities
- Value Objects
- Aggregates
- Domain Events

## Bezug zu den Entitäten

Die fachlichen Entitäten von MyMusic bilden sich 1:1 auf die Datenbanktabellen ab (Bounded Context):

- [[record]]
- [[record-track]]
- [[artist]]
- [[label]]
- [[genre]]
- [[country]]

## Verwandte Seiten

- [[architektur-übersicht]]
- [[onion-architektur]]
- [[cqrs]]
- [[repository-pattern]]
- [[er-modell]]
- [[glossar]]
