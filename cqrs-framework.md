# CQRS-Framework

**Zusammenfassung**: Eigenimplementierung von CQRS in MyMusic ohne MediatR. Der Mediator löst Handler per Reflection aus dem DI-Container auf. Definiert Konventionen für Interfaces, Commands, Queries und Handler.
**Quellen**: CQRS Framework.md, Ist-Stand-Abgleich Repository/Paginierung (2026-08-04), Klärung mit dem Projektinhaber zu `GetAll` ohne `userId` bei Referenztabellen (2026-08-05)
**Zuletzt aktualisiert**: 2026-08-05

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
- **Ausnahme** (Klärung mit dem Projektinhaber, 2026-08-05, siehe [[country]]):
  Für reine, nicht benutzerspezifische Referenztabellen ohne `user_id`
  (aktuell nur [[country]], siehe [[tabellenschema]]) bleibt die
  `GetAll`-Query parameterlos — es gibt keinen Mandantenbezug, den `userId`
  einschränken könnte.
- `GetById`-Query nimmt immer die Entitäts-ID
- Rückgabetyp `GetAll`: `IEnumerable<T>` (nicht `List<T>`)

(Quelle: CQRS Framework.md)

### GetPaged-Query (Paginierung)

Geklärt am 2026-08-04, siehe [[repository-pattern]] für das zugehörige Repository-Design und [[api-endpunkte]] für das API-Schema.

- Für paginierte Listen-Endpunkte (Records, Artists, Labels, Genres, Suche) gibt es zusätzlich eine eigene `GetPaged{Entitäten}Query`, getrennt von `GetAll`.
- `GetAll` bleibt unverändert für dauerhaft unpaginierte Fälle wie `GET /countries`.
- `GetPaged{Entitäten}Query` nimmt `userId`, `page`, `pageSize` sowie die entitätsspezifischen Filterfelder (z. B. bei Records: `name`, `artistId`, `labelId`, `year`, `country`) entgegen.
- Rückgabetyp: `{Entität}ListResponse` (`Items`, `TotalCount`, `Page`, `PageSize`, `TotalPages`), nicht `IEnumerable<T>`.
- Der Handler übergibt Filter und Sortierung an `IRepository<T>.GetPagedAsync(...)`, das die Verarbeitung vollständig in der Datenbank ausführt (siehe [[repository-pattern]]).
- Das Query-Parameter-Schema für Sortierrichtung/-feld (z. B. `sortBy`/`sortDirection`) ist noch nicht spezifiziert — offener Punkt, der bei den jeweiligen Entity-Slices zu klären ist.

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
- [[api-endpunkte]]
- [[application-layer]]
