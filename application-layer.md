# Application Layer

**Zusammenfassung**: Aufbau und Konventionen des Application Layers in MyMusic — Verzeichnisstruktur, ResponseBuilder, ExceptionManager und Checkliste für neue Features.
**Quellen**: Application Layer.md
**Zuletzt aktualisiert**: 2026-05-21

---

## Verzeichnisstruktur

```
Application/Common/
├── CQRS/
└── Exceptions/
    └── ExceptionManager/

Application/Features/{Kategorie}/{Entität}/
├── Commands/
│   ├── Create/   ← Create{Entität}Command.cs + Handler
│   ├── Update/   ← Update{Entität}Command.cs + Handler
│   └── Delete/   ← Delete{Entität}Command.cs + Handler
├── Queries/
│   ├── GetAll/   ← GetAll{Entitäten}Query.cs + Handler
│   └── GetById/  ← Get{Entität}ByIdQuery.cs + Handler
└── ResponseDtos/
    ├── {Entität}Response.cs
    └── Builder/{Entität}ResponseBuilder.cs
```

Jedes Feature ist vollständig in seinem Unterordner gekapselt. Kein Handler greift in den Ordner eines anderen Features (Quelle: Application Layer.md).

## Response Builder

Der `ResponseBuilder` ist ein eigenständiger Service, der per Dependency Injection in den Handler injiziert wird (Quelle: Application Layer.md). Er übernimmt:

- Mapping vom Domain-Objekt auf das Response-DTO.
- Asynchrones Nachladen von Referenzen (z. B. Artist-Name per ID über `IRepository<T>`).

Damit bleibt der Handler selbst schlank — er delegiert das Mapping vollständig an den Builder.

## ExceptionManager

Der `ExceptionManager` zentralisiert alle Exception-Instanzen und wird in jeden Handler injiziert (Quelle: Application Layer.md):

```csharp
if (entity is null) throw _exception.ArtistNotFound(id, "Artist");
if (isNameUsed) throw _exception.NameConflict(command.Name);
```

Kein Handler erzeugt Exceptions direkt — alle laufen über den Manager. Das verhindert String-Duplikate und sorgt für einheitliche Fehlermeldungen.

## Checkliste neues Feature

Bei jedem neuen Feature sind diese Schritte in dieser Reihenfolge auszuführen (Quelle: Application Layer.md):

1. Command-Klassen anlegen (Create, Update, Delete)
2. Query-Klassen anlegen (GetAll, GetById, optional GetEntityById)
3. Response-DTOs anlegen
4. ResponseBuilder anlegen
5. Handler implementieren
6. Handler im DI registrieren
7. `GlobalUsing.cs` aktualisieren

## Verwandte Seiten

- [[architektur-übersicht]]
- [[cqrs]]
- [[cqrs-framework]]
- [[repository-pattern]]
- [[domain-regeln]]
- [[codierrichtlinien]]
- [[design-patterns]]
