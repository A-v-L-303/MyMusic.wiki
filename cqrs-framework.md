# CQRS-Framework

**Zusammenfassung**: Eigenimplementierung von CQRS in MyMusic ohne MediatR. Der Mediator löst Handler per Reflection aus dem DI-Container auf. Definiert Konventionen für Interfaces, Commands, Queries und Handler.
**Quellen**: CQRS Framework.md
**Zuletzt aktualisiert**: 2026-05-21

---

## Grundsatz

Eigene Implementierung - **kein MediatR**. Der Mediator löst Handler per Reflection aus dem DI-Container auf (Quelle: CQRS Framework.md).

## Interfaces

- Command implementiert `ICommand<TResponse>`
- Query implementiert `IQuery<TResponse>`
- Handler implementiert `ICommandHandler<TCommand, TResponse>` bzw. `IQueryHandler<TQuery, TResponse>`

(Quelle: CQRS Framework.md)

## Commands

- Properties mit Setter — keine DataAnnotations, Validierung erfolgt über FluentValidation als Pipeline-Decorator (siehe [[sicherheitskonzept]])
- Verschachtelte Feature-Request-Objekte als `record`
- Delete-Commands: nur Konstruktor mit ID, kein Setter

(Quelle: CQRS Framework.md)

## Queries

- Nur readonly Properties mit Konstruktor-Zuweisung - keine Setter
- `GetAll`-Query nimmt immer `userId`
- `GetById`-Query nimmt immer die Entitäts-ID
- Rückgabetyp `GetAll`: `IEnumerable<T>` (nicht `List<T>`)

(Quelle: CQRS Framework.md)

## Handler

Abhängigkeiten jedes Handlers:

1. `IRepository<T>` - Datenzugriff
2. `ExceptionManager` - Exceptions erzeugen
3. `{Entität}ResponseBuilder` - Mapping zu DTO

Reihenfolge im Handler:

1. Prüfungen (Name vorhanden, Referenz existiert, Id korrekt)
2. Domain-Objekt erzeugen / laden
3. Persistieren
4. Response-DTO aufbauen

Ein Handler kann mehrere Query-Interfaces implementieren (Quelle: CQRS Framework.md).

## Verwandte Seiten

- [[cqrs]]
- [[repository-pattern]]
- [[architektur-übersicht]]
- [[domain-driven-design]]
