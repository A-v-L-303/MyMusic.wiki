# Unit Tests

**Zusammenfassung**: Empfehlungen für sinnvolle Unit Tests im MyMusic-Backend, abgeleitet aus der CQRS-Architektur, dem eigenen Mediator und dem Repository-Pattern.
**Quellen**: CQRS Framework.md, Domain Regeln.md, Grobe Testplanung.md, ER-Modell MyMusic.png, Ziele festlegen.md
**Zuletzt aktualisiert**: 2026-05-21

---

## Testbare Schichten

### CQRS-Handler

Die Handler sind der Kern der Geschäftslogik und haben die höchste Testpriorität. Jeder Handler folgt einer festen Reihenfolge: Validierung → Domain-Objekt laden/erzeugen → Persistieren → Response-DTO aufbauen (Quelle: [[cqrs-framework]]).

Relevante Szenarien:

- Schlägt der Handler mit dem korrekten Fehler fehl, wenn eine referenzierte Entität nicht existiert? (z.B. ungültige `artist_id` bei `CreateRecord`)
- Gibt `GetAllRecordsQuery` ausschließlich Records des übergebenen `userId` zurück?
- Wird bei einem `DeleteRecord`-Command die ID-Validierung korrekt durchgeführt?
- Wird bei einem Command mit fehlendem Pflichtfeld die Validierung ausgelöst?

Das `IRepository<T>` wird in jedem Handler per DI injiziert und kann im Test durch ein Mock ersetzt werden, ohne dass eine Datenbankverbindung benötigt wird (Quelle: [[repository-pattern]]).

### Eigener Mediator

Der Mediator löst Handler per Reflection aus dem DI-Container auf (Quelle: [[cqrs-framework]]). Dieser Mechanismus muss eigenständig getestet werden:

- Wird für ein gegebenes `ICommand<TResponse>` der korrekte `ICommandHandler` aufgelöst?
- Wird für eine gegebene `IQuery<TResponse>` der korrekte `IQueryHandler` aufgelöst?
- Wird eine aussagekräftige Exception geworfen, wenn kein Handler registriert ist?

### ResponseBuilder

Reines Mapping von Domain-Objekt zu DTO — einfach zu testen und fehleranfällig bei Erweiterungen.

- Werden alle Felder eines `Record` korrekt ins DTO übernommen?
- Werden verschachtelte Objekte korrekt gemappt? (z.B. `RecordTrack`-Liste eines `Record`)
- Wird mit `null`-Referenzen korrekt umgegangen?

### Command-Validierung

Commands werden über FluentValidation als Pipeline-Decorator validiert — keine DataAnnotations auf den Command-Klassen (Quelle: [[sicherheitskonzept]]).

- Hat jedes Command eine eigene `AbstractValidator<T>`-Klasse?
- Liefern Validierungsfehler die erwarteten deutschen Fehlermeldungen?
- Werden Pflicht- und Formatbeschränkungen korrekt durch den Validator ausgelöst?

### Filter-Logik (GetAll-Queries)

`GetAll`-Queries unterstützen Filter nach Name, Artist, Label, Erscheinungsjahr und Land (Quelle: [[record]], [[ziele]]).

- Gibt eine Query ohne Filter alle Einträge des Benutzers zurück?
- Schränkt ein einzelner Filter das Ergebnis korrekt ein?
- Funktionieren kombinierte Filter (z.B. Label + Erscheinungsjahr) korrekt?

---

## Abgrenzung: Was kein Unit Test ist

Die folgenden Bereiche gehören in Integrations- oder E2E-Tests und sind kein Ziel für Unit Tests:

- Repository-Implementierungen gegen PostgreSQL (Integrationstest mit In-Memory-EF oder echter Testdatenbank)
- Keycloak-Integration und Token-Validierung
- Minimal API Routing und HTTP-Statuscodes
- Angular-Komponenten und Filterfunktionen im Frontend

---

## Verwandte Seiten

- [[cqrs-framework]]
- [[repository-pattern]]
- [[grobe-testplanung]]
- [[xunit]]
- [[record]]
- [[artist]]
- [[label]]
- [[ziele]]
