# Repository-Pattern

**Zusammenfassung**: Datenzugriffsabstraktion zwischen Domain und Persistenz. In MyMusic als generisches Repository implementiert und direkt per `IRepository<T>` in den CQRS-Handlern injiziert.
**Quellen**: Architektur.md, CQRS Framework.md, Datenbank Änderung.md, Ist-Stand-Abgleich Repository/Paginierung (2026-08-04)
**Zuletzt aktualisiert**: 2026-08-04

---

## Verwendung in MyMusic

Das Backend nutzt ein generisches Repository (Quelle: Architektur.md). In jedem CQRS-Handler wird `IRepository<T>` direkt per Dependency Injection für den Datenzugriff verwendet.

Konkrete Implementierungen liegen im Infrastructure Layer und basieren auf [[postgresql]] über [[entity-framework]] (Quelle: Datenbank Änderung.md).

## Zweck

- Entkopplung der Domain von der konkreten Datenbanktechnologie.
- Einheitlicher Zugriffspunkt für Persistenzoperationen.
- Testbarkeit durch ersetzbare Implementierungen.

## Paginierung

Geklärt am 2026-08-04 (siehe [[api-endpunkte]] für das API-seitige Paginierungsschema mit `page`/`pageSize` und `{Entität}ListResponse`).

`IRepository<T>` erhält eine kapselnde `GetPagedAsync(...)`-Methode, die Filter-Expression, OrderBy-Delegate sowie `page`/`pageSize` entgegennimmt und Where/OrderBy/Skip/Take vollständig auf `IQueryable<TEntity>` aufbaut, bevor am Ende materialisiert wird (`ToListAsync`/`CountAsync`). Entity Framework Core übersetzt das vollständig nach SQL — die Verarbeitung findet damit ausschließlich in der Datenbank statt, nicht im Anwendungsspeicher (Grund: NFR „List-Endpunkte mit Filter + Paginierung: p95 < 300 ms", siehe [[nicht-funktionale-anforderungen]], die Datenbankindizes voraussetzt).

Rohes `IQueryable<T>` wird **nicht** an den Application Layer durchgereicht — das würde dem Grundsatz „Der Application Layer kennt keine Persistenzdetails" widersprechen und riskiert eine versehentliche Materialisierung vor `OrderBy`/`Skip`/`Take` (In-Memory-Sortierung).

`GetAll` bleibt unverändert (unpaginiert, `IEnumerable<T>`, `userId`-Parameter) für dauerhaft unpaginierte Fälle wie `GET /countries` (siehe [[cqrs-framework]] für die Abgrenzung zur neuen `GetPaged`-Query-Konvention).

## Verwandte Seiten

- [[architektur-übersicht]]
- [[cqrs-framework]]
- [[postgresql]]
- [[entity-framework]]
- [[onion-architektur]]
- [[api-endpunkte]]
- [[nicht-funktionale-anforderungen]]
