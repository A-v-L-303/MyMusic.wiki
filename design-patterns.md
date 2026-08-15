# Design Patterns

**Zusammenfassung**: Überblick aller in MyMusic eingesetzten Design Patterns mit Zweck und Ablageort.
**Quellen**: Design-Patterns.md, Ist-Stand-Abgleich Repository/Paginierung (2026-08-04)
**Zuletzt aktualisiert**: 2026-08-04

---

## Aggregate Root + Factory Method

**Zweck**: Invarianten erzwingen — ein Objekt kann nur in gültigem Zustand existieren.
**Ort**: `Domain/DomainModels/{Kategorie}/{Entität}.cs`

Alle Properties sind `private set` / `private init`. Der Konstruktor ist `internal`. Erzeugung erfolgt ausschließlich über die statische `Create(...)`-Methode. `Update(...)` gibt stets eine neue Instanz zurück. Details: [[domain-regeln]].

---

## Value Object

**Zweck**: Objekte ohne eigene Identität — Gleichheit wird über Werte definiert, nicht über eine ID.
**Ort**: `Domain/DomainModels/{Kategorie}/{Entität}/ValueObjects/`

Als `record`-Typ implementiert (eingebaute Wertegleichheit). Konstruktor `private`, Einstieg über `Create()` → Builder. Details: [[domain-regeln]].

---

## Builder Pattern

**Zweck**: Schrittweise Konstruktion komplexer Objekte mit lesbarer Fluent-API.
**Ort**: Innere `sealed class Builder` im Value Object oder im `Builder/`-Unterordner.

```csharp
var features = Record.Create()
    .WithLabel(command.LabelId)
    .WithArtist(command.ArtistId)
    .WithFormat(command.Format)
    .WithName(command.Name)
    .Build();
```

---

## Repository Pattern

**Zweck**: Kapselt den Datenzugriff (PostgreSQL) hinter einem Interface. Der Application Layer kennt keine Persistenzdetails.

| Artefakt         | Schicht        | Pfad                           |
|------------------|----------------|--------------------------------|
| `IRepository<T>` | Domain         | `Domain/Contracts/Repository/` |
| `Repository<T>`  | Infrastructure | `Infrastructure/Persistence/Repositories/` |

Details: [[repository-pattern]].

---

## CQRS

**Zweck**: Trennung von Schreib- (Command) und Leseoperationen (Query). Jede Operation hat eine eigene Klasse und einen eigenen Handler.
**Ort**: `Application/Features/{Kategorie}/{Entität}/Commands/` und `.../Queries/`

Details: [[cqrs]] und [[cqrs-framework]].

---

## Response Builder

**Zweck**: Trennt das Mapping (Domain → DTO) aus dem Handler heraus. Lädt Referenzen asynchron nach.
**Ort**: `Application/Features/{Kategorie}/{Entität}/ResponseDtos/Builder/`

Eigenständiger Service per DI injiziert. Referenzen werden per `IRepository<T>` nachgeladen. Details: [[application-layer]].

---

## Exception Manager

**Zweck**: Zentralisiert die Erzeugung aller Domain-Exceptions. Einheitliche Fehlermeldungen ohne String-Duplikate.
**Ort**: `Application/Common/Exceptions/Manager/ExceptionManager.cs`

```csharp
if (entity is null) throw _exception.ArtistNotFound(id, "Artist");
if (isNameUsed) throw _exception.NameConflict(command.Name);
```

Details: [[application-layer]].

---

## Verwandte Seiten

- [[domain-regeln]]
- [[application-layer]]
- [[repository-pattern]]
- [[cqrs]]
- [[cqrs-framework]]
- [[architektur-übersicht]]
