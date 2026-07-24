# Codierrichtlinien

**Zusammenfassung**: Verbindliche Namenskonventionen, Strukturregeln und Verbote für Backend (.NET/C#) und Frontend (Angular).
**Quellen**: `raw/Codierrichtlinien.md`; Regeln zu `GlobalUsing.cs` und Namespaces: Entscheidung des Projektinhabers (2026-07-15); Regel zu vertikalen Leerzeilen: Entscheidung des Projektinhabers (2026-07-24)
**Zuletzt aktualisiert**: 2026-07-24

---

## Allgemein

- **Code-Bezeichner** (Klassen, Methoden, Properties): Englisch
- **Fehlermeldungen und Log-Nachrichten**: Deutsch
- **Keine Abkürzungen** — `ArtistId` statt `ArtId`
- **Maximale Zeilenlänge**: 120 Zeichen. Lange Ausdrücke, Methodenaufrufe mit mehreren Parametern, Bedingungen oder verkettete Aufrufe (z. B. LINQ, RxJS) werden auf mehrere Zeilen umgebrochen — keine durchgehenden Zeilen über dem Limit.
- **Kommentare**: Grundsätzlich werden keine Kommentare geschrieben. Eine Ausnahme gilt nur, wenn ein Kommentar absolut notwendig ist — z. B. wenn der Zweck einer Methode nicht aus dem Code selbst ersichtlich ist. Kommentare, die nur beschreiben, was der Code tut, sind nicht erlaubt. Ausdrücklich **erlaubt** sind darüber hinaus: System-Kommentare (z. B. automatisch beim Erstellen eines Projekts erzeugte Kommentare), Assertion-Rationale-Kommentare in Tests und XML-Dokumentationskommentare für Methoden. Ausdrücklich **verboten** ist es, in Kommentaren auf das Wiki zu verweisen.
- **Vertikale Leerzeilen (C#)**: Eine Leerzeile trennt logisch getrennte Codeabschnitte innerhalb einer Methode (z. B. Variablendeklaration, Validierung, Kernlogik, Rückgabewert). Keine Leerzeile zwischen eng zusammengehörigen Anweisungen (z. B. eine Bedingung und die direkt davon abhängige Zuweisung). Nie mehr als eine Leerzeile hintereinander.

---

## Backend – Namenskonventionen

| Element                      | Konvention                   | Beispiel                           |
| ---------------------------- | ---------------------------- | ---------------------------------- |
| Klassen, Records, Interfaces | `PascalCase`                 | `RecordTrack`, `IExceptionManager` |
| Methoden                     | `PascalCase`                 | `CreateAsync`, `ValidateDeletion`  |
| Properties                   | `PascalCase`                 | `ArtistId`                         |
| Private Felder               | `_camelCase`                 | `_repository`, `_exception`        |
| Parameter / lokale Variablen | `camelCase`                  | `userId`, `newRecordTrack`         |
| Command                      | `{Aktion}{Entität}Command`   | `CreateRecordTrackCommand`         |
| Query                        | `{Aktion}{Entität}Query`     | `GetAllRecordTracksQuery`          |
| Handler                      | `{Command/Query}Handler`     | `CreateRecordTrackCommandHandler`  |
| Response DTO                 | `{Entität}Response`          | `RecordTrackResponse`              |
| Entity Response              | `{Entität}EntityResponse`    | `RecordTrackEntityResponse`        |
| Response Builder             | `{Entität}ResponseBuilder`   | `RecordTrackResponseBuilder`       |
| Endpoint-Klasse              | `{Entität}Endpoints`         | `RecordTrackEndpoints`             |

## Backend – Strukturregeln

- **Eine Klasse pro Datei** (Ausnahme: eng verwandte Records im selben File)
- **`GlobalUsing.cs`**: Jedes Projekt erhält eine eigene `GlobalUsing.cs` im Projektstamm. Alle `using`-Direktiven werden dort als `global using` gepflegt — nicht in den einzelnen Dateien.
  *Ausnahme*: Projekte mit nur einer einzigen C#-Datei. Dort stehen die `using`-Direktiven in der Datei selbst; eine `GlobalUsing.cs` wird nicht angelegt. Betrifft derzeit `MyMusic.Api`, `MyMusic.AppHost`, `MyMusic.Migrator` und `MyMusic.ServiceDefaults`.
- **Namespaces**: File-scoped (`namespace X;`) nach dem Schema `{Projektname}.{Ordnerpfad ab Projektstamm}` — der Namespace spiegelt die Ordnerstruktur.
  Beispiel: `namespace MyMusic.Infrastructure.Persistence;` für `src/MyMusic.Infrastructure/Persistence/MyMusicDbContext.cs`
  *Ausnahme*: `MyMusic.ServiceDefaults/Extensions.cs` verwendet `namespace Microsoft.Extensions.Hosting;`. Das ist eine Vorgabe des Aspire-Templates, damit `AddServiceDefaults()` ohne zusätzliches `using` erreichbar ist — siehe [[aspire-orchestrierung]].
- **Domain-Schicht**: Konstruktor `internal`, `Create(...)` einzige public Factory, `Update(...)` gibt neue Instanz zurück
- **Application-Schicht**: Handler hängen nur von `ExceptionManager` und `ResponseBuilder` ab — siehe [[application-layer]]
- **API-Schicht**: Alle Endpoint-Methoden `private static`, `.RequireAuthorization()` auf Gruppe, kein `try-catch` — siehe [[minimal-api]]

## Backend – Verbote

| Verboten                                | Stattdessen                     |
| --------------------------------------- | ------------------------------- |
| Block-Namespace `namespace X { … }`     | File-scoped `namespace X;`      |
| `using`-Direktiven in einzelnen Dateien | `global using` in `GlobalUsing.cs` |
| `public` Setter auf Domain-Properties   | `private set` / `private init`  |
| `new Entity()` außerhalb der Domain     | `Entity.Create(...)`            |
| Exception-Konstruktion im Handler       | `_exception.NotFound(...)` etc. |
| `try-catch` in Endpoints                | `IExceptionHandler`             |
| PostgreSQL-Code in Application-Schicht  | `IRepository<T>` — siehe [[repository-pattern]] |
| `MediatR`                               | Eigener `IMediator` — siehe [[cqrs-framework]] |
| Controller-Klassen                      | Minimal API Endpoints           |
| Kommentare außer bei absoluter Notwendigkeit (z. B. nicht ersichtlicher Zweck einer Methode) | Aussagekräftige Bezeichner |

---

## Frontend – Namenskonventionen

| Element                           | Konvention                              | Beispiel                                  |
| --------------------------------- | --------------------------------------- | ----------------------------------------- |
| Klassen                           | `PascalCase`                            | `RecordDetailCard`                        |
| Interfaces                        | `PascalCase`                            | `RecordTrack`, `CreateRecordTrackRequest` |
| Services                          | `PascalCase` + `Service`-Suffix         | `RecordService`                           |
| Methoden / Properties / Variablen | `camelCase`                             | `createRecord`, `recordTracks`            |
| Signals                           | `camelCase`                             | `recordRequestModel`                      |
| rxResource                        | `{entität}Resource`                     | `recordsResource`                         |
| Initial-Wert                      | `initialData{Entität}`                  | `initialDataRecord`                       |
| Validierungsschema                | `{create/update}{Entität}RequestSchema` | `createRecordRequestSchema`               |
| Selector                          | `{kebab-case}`                          | `record-detail-card`                      |

### Dateinamen

| Typ             | Schema                       | Beispiel                      |
| --------------- | ---------------------------- | ----------------------------- |
| Interface-Datei | `{entität}.ts`               | `recordTrack.ts`              |
| Service         | `{entität}.service.ts`       | `recordTrack.service.ts`      |
| Detail-Karte    | `{entität}-detail.card.ts`   | `recordTrack-detail.card.ts`  |
| Create-Modal    | `create{Entität}.modal.ts`   | `createRecordTrack.modal.ts`  |
| Update-Modal    | `{entität}-update.modal.ts`  | `recordTrack-update.modal.ts` |

## Frontend – Verbote

| Verboten                                | Stattdessen                         |
| --------------------------------------- | ----------------------------------- |
| Konstruktor-Injection                   | `inject()`                          |
| `ngOnInit` + `subscribe` für Datenladen | `rxResource`                        |
| `ReactiveFormsModule` / `FormGroup`     | Signal Forms                        |
| `NgModule`-Komponenten                  | `standalone: true`                  |
| `subscribe()` im Service               | `Observable<T>`                     |
| Direktes Mutieren von Signals           | `.update(data => ({ ...data }))`    |
| `AsyncPipe`                             | `toSignal()`                        |
| `any` als Typ (außer Error-Handling)    | Konkrete Interfaces                 |
| `.catch()` ohne leeren Handler nach Modal | `.catch(() => {})`                |

---

## Verwandte Seiten

- [[application-layer]]
- [[cqrs-framework]]
- [[repository-pattern]]
- [[minimal-api]]
- [[aspire-orchestrierung]]
- [[angular]]
- [[domain-regeln]]
- [[design-patterns]]
