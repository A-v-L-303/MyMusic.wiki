# Application Layer

**Zusammenfassung**: Aufbau und Konventionen des Application Layers in MyMusic — Verzeichnisstruktur, ResponseBuilder, ExceptionManager und Checkliste für neue Features.
**Quellen**: Application Layer.md, Ist-Stand-Abgleich Repository/Paginierung (2026-08-04), Block-2-Umsetzung Genre (2026-08-04), Verifikation Kategorie-Konvention gegen Code Block 6a (2026-08-08), Ergänzung Kategorie Verwaltung Block 7c (2026-08-17)
**Zuletzt aktualisiert**: 2026-08-17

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
│   ├── GetAll/    ← GetAll{Entitäten}Query.cs + Handler
│   ├── GetById/   ← Get{Entität}ByIdQuery.cs + Handler
│   └── GetPaged/  ← GetPaged{Entitäten}Query.cs + Handler (nur bei paginierten Listen, siehe [[cqrs-framework]])
└── ResponseDtos/
    ├── {Entität}Response.cs
    └── Builder/{Entität}ResponseBuilder.cs
```

Jedes Feature ist vollständig in seinem Unterordner gekapselt. Kein Handler greift in den Ordner eines anderen Features (Quelle: Application Layer.md).

### Kategorie-Konvention

Geklärt bei der Umsetzung von Block 2 (Genre), da `{Kategorie}` bis dahin nur
den Sonderfall `System` (für `CurrentUser`, ein technisches Querschnitts-Feature
ohne DB-Tabelle) kannte. Für fachliche Entitäten mit eigener Tabelle gilt:

- **`Stammdaten`**: Genre, Country, Label, Artist — eigenständige Referenz-
  Entitäten, die von `Record`/`RecordTrack` referenziert werden.
- **`Sammlung`**: Record, RecordTrack — mit Block 6a (Record) tatsächlich
  verwendete Kategorie, gegen den Code verifiziert
  (`Application/Features/Sammlung/Record/`,
  `Application/Features/Sammlung/RecordTrack/`). Entscheidung damit final.
- **`Verwaltung`**: Admin — mit Block 7c ergänzte dritte Kategorie für den
  Admin-Bereich (`Application/Features/Verwaltung/Admin/`). Passt fachlich
  weder zu `Stammdaten` (keine Referenzdaten mit eigener Tabelle) noch zu
  `Sammlung` (keine Sammlungsinhalte) — Admin verwaltet Benutzerkonten über
  die Keycloak Admin REST API, nicht über `IRepository<T>`.

### Namenskollision Feature-Namespace und Domain-Entität

Für Genre (und jede künftige Entität mit demselben Muster) fällt der letzte
Namespace-Abschnitt des Application-Features (`...Features.Stammdaten.Genre`)
mit dem Klassennamen der Domain-Entität (`Genre`) zusammen. Ein `global using`
auf den Domain-Namespace löst den bloßen Bezeichner `Genre` dadurch nicht auf
die Klasse auf, sondern auf das eigene Namespace-Segment (`CS0118`). Lösung:
Jede Entität bekommt in `MyMusic.Application/GlobalUsing.cs` einen Alias
`{Entität}Entity` (z. B. `GenreEntity`), über den der Application Layer die
Domain-Klasse referenziert. Technische Details und geprüfte Alternativen:
`docs/adr/0006-domain-entity-materialisierung-und-namenskollision.md` im
Anwendungs-Repository.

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
