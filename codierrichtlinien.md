# Codierrichtlinien

**Zusammenfassung**: Verbindliche Namenskonventionen, Strukturregeln und Verbote für Backend (.NET/C#) und Frontend (Angular).
**Quellen**: `raw/Codierrichtlinien.md`
**Zuletzt aktualisiert**: 2026-05-18

---

## Allgemein

- **Code-Bezeichner** (Klassen, Methoden, Properties): Englisch
- **Fehlermeldungen und Log-Nachrichten**: Deutsch
- **Keine Abkürzungen** — `ArtistId` statt `ArtId`
- **Kommentare** nur wenn das *Warum* nicht offensichtlich ist — kein Was erklären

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
- **`GlobalUsing.cs`** — neue Namespaces dort eintragen, nicht in einzelnen Dateien
- **Domain-Schicht**: Konstruktor `internal`, `Create(...)` einzige public Factory, `Update(...)` gibt neue Instanz zurück
- **Application-Schicht**: Handler hängen nur von `ExceptionManager` und `ResponseBuilder` ab — siehe [[application-layer]]
- **API-Schicht**: Alle Endpoint-Methoden `private static`, `.RequireAuthorization()` auf Gruppe, kein `try-catch` — siehe [[minimal-api]]

## Backend – Verbote

| Verboten                                | Stattdessen                     |
| --------------------------------------- | ------------------------------- |
| `public` Setter auf Domain-Properties   | `private set` / `private init`  |
| `new Entity()` außerhalb der Domain     | `Entity.Create(...)`            |
| Exception-Konstruktion im Handler       | `_exception.NotFound(...)` etc. |
| `try-catch` in Endpoints                | `IExceptionHandler`             |
| PostgreSQL-Code in Application-Schicht  | `IRepository<T>` — siehe [[repository-pattern]] |
| `MediatR`                               | Eigener `IMediator` — siehe [[cqrs-framework]] |
| Controller-Klassen                      | Minimal API Endpoints           |
| Kommentare die das Was erklären         | Aussagekräftige Bezeichner      |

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
- [[angular]]
- [[domain-regeln]]
- [[design-patterns]]
