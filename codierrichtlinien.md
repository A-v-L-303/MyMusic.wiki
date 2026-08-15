# Codierrichtlinien

**Zusammenfassung**: Verbindliche Namenskonventionen, Strukturregeln und Verbote für Backend (.NET/C#) und Frontend (Angular).
**Quellen**: `raw/Codierrichtlinien.md`; Regeln zu `GlobalUsing.cs` und Namespaces: Entscheidung des Projektinhabers (2026-07-15); Regel zu vertikalen Leerzeilen: Entscheidung des Projektinhabers (2026-07-24); `raw/Kommentare im Code.md`; Umfang der Pflicht-Kommentare (nur `IRepository<T>` generisch, alle in Swagger sichtbaren Endpoints, AAA-Marker zusätzlich zu Assertion-Rationale-Kommentaren): Entscheidung des Projektinhabers (2026-08-04); Ausnahme Dateinamensschema bei gemeinsamer Formularkomponente: Entscheidung des Projektinhabers (2026-08-13)
**Zuletzt aktualisiert**: 2026-08-13

---

## Allgemein

- **Code-Bezeichner** (Klassen, Methoden, Properties): Englisch
- **Fehlermeldungen und Log-Nachrichten**: Deutsch
- **Keine Abkürzungen** — `ArtistId` statt `ArtId`
- **Maximale Zeilenlänge**: 120 Zeichen. Lange Ausdrücke, Methodenaufrufe mit mehreren Parametern, Bedingungen oder verkettete Aufrufe (z. B. LINQ, RxJS) werden auf mehrere Zeilen umgebrochen — keine durchgehenden Zeilen über dem Limit.
- **Kommentare**:

  **Grundregel:** Es werden grundsätzlich keine Kommentare geschrieben. Kommentare, die nur beschreiben, was der Code tut, sind verboten. Verweise auf das Wiki in Kommentaren sind verboten.

  **Ausnahmen (erlaubt, keine Pflicht):**
  1. Ein Kommentar darf geschrieben werden, wenn der Zweck einer Methode durch ihre Bezeichnung und ihren Code allein nicht erkennbar ist.
  2. System-Kommentare (automatisch beim Erstellen eines Projekts erzeugt) sind erlaubt.
  3. Assertion-Rationale-Kommentare in Tests (Begründung, warum ein bestimmtes Ergebnis erwartet wird) sind erlaubt.

  **Pflicht (verpflichtend, ausnahmslos):**
  1. Jede Endpoint-Methode im API-Layer, die in Swagger sichtbar ist, erhält einen XML-Dokumentationskommentar mit `<summary>`:
     ```csharp
     /// <summary>
     /// Gibt eine Liste aller Lufttrockner eines Benutzers zurück.
     /// </summary>
     ```
     *(Domain-Begriff aus der Quelle unverändert übernommen — kein Bezug zum MyMusic-Domänenmodell, dient nur als Formatbeispiel.)*
  2. `IRepository<T>` im Domain-Layer erhält für jede Methode einen XML-Dokumentationskommentar mit `<summary>`, `<param>` je Parameter und `<returns>`:
     ```csharp
     /// <summary>
     /// Ruft alle Objekte einer Entität asynchron für einen bestimmten Benutzer ab.
     /// </summary>
     /// <param name="userId">Die ID des Benutzers, dessen Entitäten abgerufen werden sollen.</param>
     /// <param name="cancellationToken">Ein Token zur Überwachung von Abbruchanforderungen.</param>
     /// <returns>Eine Liste, welche alle Objekte der abgerufenen Entität eines Benutzers enthält.</returns>
     ```
  3. Jeder Test erhält vor dem jeweiligen Abschnitt die drei Struktur-Kommentare `// arrange`, `// act`, `// assert` — ausnahmslos, unabhängig von Länge oder Komplexität des Tests. Diese Marker gelten zusätzlich zu, nicht anstelle von, Assertion-Rationale-Kommentaren.
- **Vertikale Leerzeilen (C#)**: 
  **Grundregel:** Zwischen zwei aufeinanderfolgenden Anweisungen bzw. Deklarationen steht **genau eine Leerzeile**. Das gilt überall gleich:
- innerhalb von Methodenrümpfen,
- innerhalb jedes `{ }`-Blocks (`if`, `for`, `foreach`, `while`, `try`, `catch`, `using`, …), auch verschachtelt,
- in Top-Level-Statements (`Program.cs`, `AppHost.cs`),
- auf Klassenebene zwischen Feldern, Konstanten, Properties und Methoden.

**Ausnahmen (keine Leerzeile):**

1. Zwischen einer Steueranweisung (`if`, `for`, `foreach`, `while`, `using`, `lock`) und ihrer **direkt abhängigen** Anweisung bzw. ihrer öffnenden `{`.
2. Direkt **nach** einer öffnenden `{` und direkt **vor** einer schließenden `}`.
3. `else` / `catch` / `finally` folgen ohne Leerzeile direkt auf das vorangehende `}`.
4. GlobalUsing.cs Dateien sind von der Regel ausgeschlossen
5. Kommentare sind von der Regel ausgeschlossen

**Zusätze:**  
4. Eine über mehrere Zeilen umgebrochene Anweisung (mehrzeiliger Aufruf, LINQ-/Fluent-Kette, mehrzeilige Bedingung) gilt als **eine** Anweisung — keine Leerzeile darin.  
5. **Nie** mehr als eine Leerzeile hintereinander.

**Referenzbeispiel:**

```csharp
public Result Process(Order order)
{
    var customer = _repository.GetCustomer(order.CustomerId);

    var total = order.Items.Sum(i => i.Price);

    if (total <= 0)
        throw new ValidationException("Betrag ungültig.");

    var invoice = Invoice.Create(customer, total);

    _repository.Save(invoice);

    return Result.Ok(invoice);
}
```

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
| Kommentare außer den in „Allgemein" definierten Ausnahmen und Pflichtvorgaben | Aussagekräftige Bezeichner |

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

**Ausnahme — gemeinsame Formularkomponente**: Legt das Komponentendiagramm in
[[angular-projektstruktur]] für eine Entität ausdrücklich nur eine
gemeinsame Formularkomponente für Anlegen und Bearbeiten fest (statt zwei
getrennter Modals), gilt statt der beiden Zeilen „Create-Modal"/„Update-Modal"
oben das Schema `{entität}-form.ts` (Beispiel: `genre-form.ts` für
`GenreFormComponent`). Geklärt mit dem Projektinhaber am 2026-08-13 im Rahmen
des Genre-Frontend-Slice (siehe `docs/prompts/2026-08-13-block-2-angular-genre.md`
im Repository).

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
