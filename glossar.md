# Glossar / Ubiquitäre Sprache

**Zusammenfassung**: Verbindliche Begriffsdefinitionen für MyMusic — fachliche Begriffe des Bounded Context, Architektur-Bausteine, CQRS-Begriffe und projektspezifische Komponenten.
**Quellen**: Projektziel.md, Ziele festlegen.md, ER-Modell MyMusic.png, Architektur.md, CQRS Framework.md, Application Layer.md
**Zuletzt aktualisiert**: 2026-05-28

---

## Bounded Context

MyMusic hat einen einzigen Bounded Context: die **private Musiksammlung eines Benutzers**. Alle Begriffe in diesem Glossar gelten ausschließlich innerhalb dieses Kontexts.

---

## Fachliche Begriffe

### Record

**Typ**: Aggregate Root (Entity)

Ein physischer Tonträger aus der privaten Sammlung des Benutzers — konkret eine Schallplatte oder eine CD. Record ist das zentrale Objekt der Anwendung und dient als Aggregate Root: alle zugehörigen [Tracks](record-track) werden über Record verwaltet.

Record hat immer genau ein [Label](label). Zusätzlich kann Record einen [Artist](artist) als Hauptkünstler haben — dies ist optional (z.B. kein Hauptkünstler bei Compilations). Das Erscheinungsjahr und das Format sind Pflichtinformationen zur eindeutigen Identifikation des Tonträgers.

**Im Code**: `Record`
**Abgrenzung**: Der Begriff "Album" wird im Fachmodell nicht verwendet. Das Format `Album` ist ein möglicher Wert des Felds `format`, aber kein eigenes Konzept.

---

### Record Track (Track)

**Typ**: Entity (Teil des Record-Aggregats)

Ein einzelner Musiktitel auf einem [Record](record). Ein Track ist immer genau einem Record zugeordnet und kann nicht eigenständig existieren. Die Position eines Tracks wird durch `record_side` (z.B. A, B) und `track_number` bestimmt.

Ein Track hat einen eigenen [Artist](artist), der vom Hauptkünstler von Record abweichen kann (z.B. bei Samplern oder Feature-Künstlern). Er trägt ebenfalls ein [Genre](genre).

**Im Code**: `RecordTrack`
**Abgrenzung**: "Track" allein ist das gebräuchliche Kurzwort. Im Code-Naming wird stets `RecordTrack` verwendet, um die Zugehörigkeit zum Record-Aggregat explizit zu machen.

---

### Artist

**Typ**: Entity

Eine Person oder Gruppe, die Musik produziert oder aufführt. Ein Artist tritt in MyMusic in zwei Rollen auf:

- als **Hauptkünstler von Record** (`record.artist_id`): ordnet das Gesamtwerk einem Künstler zu.
- als **Track-Artist** (`record_track.artist_id`): ordnet einen einzelnen Track einem Künstler zu, unabhängig vom Record-Hauptkünstler.

Beide Rollen referenzieren dieselbe `Artist`-Entität und sind konzeptionell klar zu trennen.

**Im Code**: `Artist`

---

### Label

**Typ**: Entity

Das Musiklabel, das Record veröffentlicht hat. Record ist genau einem Label zugeordnet. Ein Label hat ein [Herkunftsland](country), über das Records indirekt nach Land gefiltert werden können.

**Im Code**: `Label`

---

### Genre

**Typ**: Entity

Die Musikrichtung eines [Tracks](record-track). Genre ist eine normalisierte, eigenständige Entität — kein Freitextfeld. Dadurch bleibt die Schreibweise konsistent und die Filterbarkeit ist gewährleistet.

Genre wird ausschließlich auf Track-Ebene vergeben, nicht auf Record-Ebene.

**Im Code**: `Genre`

---

### Country

**Typ**: Entity (Stammdaten)

Das Herkunftsland eines [Labels](label). Country ist eine eigenständige Entität mit einem vollständigen Ländernamen und einem Ländercode (ISO 3166). Country enthält ausschließlich Stammdaten und hat keine eigene fachliche Verhaltenslogik.

**Im Code**: `Country`
**Abgrenzung**: Country hat keinen `user_id`-Bezug — es handelt sich um geteilte Stammdaten, nicht um benutzerindividuelle Daten.

---

### Format

**Typ**: Wert (Enum auf Record)

Beschreibt den physischen Typ von Record. Gültige Werte (PostgreSQL-ENUM `record_format`): `Album`, `MaxiSingle`, `Single`, `EP`, `Compilation`, `CD-Album`, `CD-MaxiSingle`, `CD-Single`, `CD-EP`, `CD-Compilation`. Das Format ist ein Attribut von Record, kein eigenes Objekt.

**Im Code**: `record.format` (PostgreSQL-ENUM `record_format`)

---

### Record Side

**Typ**: Wert (Attribut auf Record Track)

Die physische Seite eines Tonträgers, auf der ein [Track](record-track) zu finden ist. Typische Werte: `A`, `B` oder `1`, `2`, `3`. Bei CDs entfällt dieses Konzept fachlich, das Feld ist aber technisch vorhanden.

**Im Code**: `RecordTrack.record_side`

---

### Condition (Zustandsbewertung)

**Typ**: Wert (Enum auf Record)

Der physische Zustand eines [Records](record) — Schallplatte oder CD. Die Bewertung folgt dem [Goldmine-Standard](glossar) und ist als PostgreSQL-ENUM `record_condition` abgebildet. Gültige Stufen in absteigender Qualität: `Mint`, `NM`, `VG+`, `VG`, `G+`, `G`, `P`. Standardwert: `VG`.

**Im Code**: `record.condition` (PostgreSQL-ENUM `record_condition`)
**Siehe**: [zustandsbewertung](zustandsbewertung)

---

### Goldmine-Standard

**Typ**: Fachliches Bewertungssystem

Branchenübliches Bewertungssystem für den physischen Zustand von Tonträgern, das von Discogs für den Marktplatz verwendet wird. Definiert sieben Zustandsstufen von `Mint` (perfekt) bis `Poor` (stark beschädigt) mit getrennten Kriterien für Vinyl und CD. In MyMusic ist der Goldmine-Standard die Grundlage für das [Condition](glossar)-Feld auf [Record](record).

**Siehe**: [zustandsbewertung](zustandsbewertung)

---

### Sammlung

**Typ**: Fachliches Konzept (kein eigenes Objekt im Modell)

Die Gesamtheit aller [Records](record) eines Benutzers. Die Sammlung ist implizit über den `user_id`-Filter abgegrenzt. Es gibt keine eigene `Sammlung`-Entität.

---

### Benutzer (User)

**Typ**: Identitätskonzept (extern — [keycloak](keycloak))

Eine Person, die MyMusic nutzt. Der Benutzer wird nicht als eigene Datenbanktabelle geführt. Die Identität und Authentifizierung werden von [Keycloak](keycloak) verwaltet. Der `user_id`-Wert aus dem Keycloak-Token ist auf allen benutzerinduvidellen Entitäten (`Record`, `Artist`, `Label`, `Genre`, `RecordTrack`) als Spalte vorhanden und dient der Datentrennung zwischen Benutzern.

**Im Code**: kein eigenes Domain-Objekt; `user_id` als Guid/String.

---

## DDD-Klassifikation im Überblick

| Begriff | DDD-Typ | Aggregat-Zugehörigkeit |
|---|---|---|
| Record | Aggregate Root | Record |
| Record Track | Entity | Record |
| Artist | Entity | eigenständig |
| Label | Entity | eigenständig |
| Genre | Entity | eigenständig |
| Country | Entity (Stammdaten) | eigenständig |
| Format | Wert / Enum | Record |
| Condition | Wert / Enum | Record |
| Record Side | Wert | RecordTrack |
| Benutzer | extern (Keycloak) | - |

---

## Architektur-Begriffe

### Domain-Driven Design (DDD)

Entwurfsansatz, der die fachliche Domäne ins Zentrum der Software stellt. Der Code spiegelt die Fachsprache wider — Klassen, Methoden und Strukturen entsprechen den Begriffen des Bounded Context. In MyMusic ist DDD die Grundlage des Core Layers.

**Siehe**: [domain-driven-design](domain-driven-design)

---

### Onion-Architektur

Schichtenarchitektur mit konzentrischen Layern. Abhängigkeiten zeigen ausschließlich von außen nach innen. Der innerste Kern (Domain) kennt keine Infrastruktur, keine Frameworks und kein UI.

MyMusic gliedert das Backend in vier Layer: Core → Application → Infrastructure → API.

**Siehe**: [onion-architektur](onion-architektur)

---

### Core Layer

Innerster Layer der [Onion-Architektur](onion-architektur). Enthält ausschließlich fachliche Bausteine: Entities, Value Objects, Aggregates und Domain Events. Keine Abhängigkeiten zu Frameworks oder Datenbanktechnologien.

---

### Application Layer

Zweiter Layer. Enthält Use-Cases in Form von Commands und Queries sowie deren Handler. Kapselt die Geschäftslogik und orchestriert den Zugriff auf den Core Layer und die Infrastruktur.

**Siehe**: [application-layer](application-layer)

---

### Infrastructure Layer

Dritter Layer. Enthält die technischen Implementierungen: Datenbankzugriff via [entity-framework](entity-framework) auf [postgresql](postgresql), konkrete Repository-Implementierungen und externe Dienste.

---

### API Layer

Äußerster Layer. Exponiert die Anwendung nach außen über HTTP-Endpunkte im Stil von [minimal-api](minimal-api). Nimmt Anfragen entgegen, leitet sie als Commands oder Queries an den Application Layer weiter und gibt die Response zurück.

---

### Entity

Fachliches Objekt mit eindeutiger Identität (ID). Zwei Entities mit gleichen Attributen, aber unterschiedlicher ID, sind verschiedene Objekte. In MyMusic: `Record`, `RecordTrack`, `Artist`, `Label`, `Genre`, `Country`.

---

### Aggregate

Gruppe zusammengehöriger Entities, die als Einheit behandelt wird. Zugriff von außen erfolgt ausschließlich über den Aggregate Root. In MyMusic bildet `Record` zusammen mit `RecordTrack` ein Aggregat.

---

### Aggregate Root

Die eine Entity eines Aggregats, über die alle Operationen laufen. Stellt die Konsistenzgrenze sicher. In MyMusic: `Record`.

---

### Value Object

Objekt ohne eigene Identität — definiert allein durch seine Attributwerte. Zwei Value Objects mit gleichen Werten sind identisch. In MyMusic: `Format`, `Record Side`. Als C#-`record`-Typ implementiert (eingebaute Wertegleichheit).

---

### Factory Method (Create())

Erzeugungsmuster für Domain-Entities und Value Objects. Der Konstruktor ist `internal` — direkte Instanziierung von außen ist nicht erlaubt. Die einzige öffentliche Einstiegsmethode ist die statische `Create(...)`-Methode. Damit ist es strukturell unmöglich, ein Objekt in einem ungültigen Zustand zu erzeugen.

**Im Code**: `Artist.Create(...)`, `Record.Create(...)`, etc.
**Siehe**: [domain-regeln](domain-regeln), [design-patterns](design-patterns)

---

### Builder Pattern

Ergänzt die [Factory Method](glossar) für komplexe Objekte mit vielen optionalen Parametern. Ein innerer `Builder` nimmt die Parameter schrittweise über eine Fluent-API entgegen; `Build()` schließt die Konstruktion ab. In MyMusic eingesetzt für Value Objects und den Record-Aufbau.

```csharp
var features = Record.Create()
    .WithLabel(command.LabelId)
    .WithArtist(command.ArtistId)
    .WithFormat(command.Format)
    .Build();
```

**Siehe**: [domain-regeln](domain-regeln), [design-patterns](design-patterns)

---

### Immutability

Domain-Regel: Eine Entität wird nach ihrer Erzeugung nicht mutiert. `Update(...)` gibt stets eine **neue Instanz** zurück — `this` bleibt unverändert. Alle Properties sind `private set` oder `private init`. Das Prinzip gilt für alle Entities im Core Layer.

**Siehe**: [domain-regeln](domain-regeln)

---

### Domain Event

Ereignis, das eine fachlich relevante Zustandsänderung in der Domain beschreibt. In MyMusic als Baustein im Core Layer vorgesehen; konkrete Events sind noch nicht definiert.

---

### Dependency Injection (DI)

Entwurfsmuster, bei dem Abhängigkeiten (Services, Repositories) nicht im Objekt selbst erzeugt, sondern von außen übergeben werden. In MyMusic werden alle Handler-Abhängigkeiten (`IRepository<T>`, `ExceptionManager`, `ResponseBuilder`) per DI-Container (ASP.NET Core) bereitgestellt. Der Mediator löst Handler ebenfalls aus dem DI-Container auf.

**Siehe**: [cqrs-framework](cqrs-framework), [application-layer](application-layer), [repository-pattern](repository-pattern)

---

### IExceptionHandler

ASP.NET Core Interface für globales Fehlerhandling. Fängt unbehandelte Exceptions aus der gesamten Request-Pipeline ab und gibt eine einheitliche HTTP-Antwort zurück. In MyMusic sind alle Endpoints ohne `try-catch` — die Fehlerbehandlung läuft ausschließlich über `IExceptionHandler`.

**Im Code**: wird im API Layer registriert
**Siehe**: [fehler-und-ausnahmekonzept](fehler-und-ausnahmekonzept), [minimal-api](minimal-api)

---

### OpenTelemetry

Offener Standard für Observability — sammelt Traces, Metrics und Logs aus verteilten Diensten. In MyMusic im `MyMusic.ServiceDefaults`-Projekt konfiguriert: alle Dienste rufen `AddServiceDefaults()` auf und erhalten damit automatisch OpenTelemetry-Instrumentierung.

**Siehe**: [aspire-orchestrierung](aspire-orchestrierung), [dotnet-aspire](dotnet-aspire)

---

### Service Discovery

Mechanismus, mit dem Dienste die Adressen anderer Dienste zur Laufzeit automatisch auflösen — ohne hartcodierte URLs. In MyMusic übernimmt .NET Aspire die Service Discovery: Connection Strings und Endpunkt-URLs werden zur Laufzeit als Umgebungsvariablen injiziert. Ausnahme: der Angular-Client lädt die API-Basis-URL aus einer `runtime-config.json`.

**Siehe**: [aspire-orchestrierung](aspire-orchestrierung), [dotnet-aspire](dotnet-aspire)

---

## CQRS-Begriffe

### CQRS (Command Query Responsibility Segregation)

Architekturprinzip, das schreibende (Command) und lesende (Query) Operationen in getrennte Pfade aufteilt. In MyMusic als Eigenentwicklung umgesetzt — kein MediatR.

**Siehe**: [cqrs](cqrs), [cqrs-framework](cqrs-framework)

---

### Command

Kapselt eine schreibende Operation (Erstellen, Aktualisieren, Löschen). Implementiert `ICommand<TResponse>`. Properties haben Setter — keine DataAnnotations, Validierung erfolgt über FluentValidation als Pipeline-Decorator. Delete-Commands haben nur einen Konstruktor mit ID.

**Im Code**: z.B. `CreateRecordCommand`, `UpdateArtistCommand`, `DeleteLabelCommand`

---

### Query

Kapselt eine lesende Operation ohne Seiteneffekte. Implementiert `IQuery<TResponse>`. Properties sind readonly und werden über den Konstruktor zugewiesen. `GetAll`-Queries nehmen immer `userId`.

**Im Code**: z.B. `GetAllRecordsQuery`, `GetRecordByIdQuery`

---

### Handler

Verarbeitet genau einen Command oder eine Query. Wird per Dependency Injection mit `IRepository<T>`, `ExceptionManager` und `ResponseBuilder` versorgt. Implementiert `ICommandHandler<TCommand, TResponse>` bzw. `IQueryHandler<TQuery, TResponse>`.

**Im Code**: z.B. `CreateRecordCommandHandler`, `GetAllRecordsQueryHandler`

---

### Mediator

Zentraler Dispatcher des CQRS-Frameworks. Löst den passenden Handler per Reflection aus dem DI-Container auf und leitet den Command oder die Query weiter. Eigenentwicklung — kein MediatR.

**Siehe**: [cqrs-framework](cqrs-framework)

---

### Pipeline-Decorator

Middleware-Schicht, die vor jedem Handler in der CQRS-Pipeline ausgeführt wird. In MyMusic übernimmt ein FluentValidation-Decorator die Eingabevalidierung: Er läuft vor dem eigentlichen Handler, prüft den Command gegen einen `AbstractValidator<T>` und wirft bei Fehler eine Exception (HTTP 400). Commands selbst bleiben reine DTOs ohne DataAnnotations.

**Siehe**: [cqrs-framework](cqrs-framework), [fluent-validation](fluent-validation), [sicherheitskonzept](sicherheitskonzept)

---

## Sicherheitsbegriffe

### Authorization Code + PKCE

OAuth 2.0 Auth Flow für den Angular-Client. Der Browser erhält keinen Client Secret — stattdessen wird ein kryptografischer `code_verifier` / `code_challenge` ausgetauscht. Kein Implicit Flow. Keycloak ist der Authorization Server.

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [keycloak](keycloak)

---

### JWT / sub-Claim

JSON Web Token — von Keycloak signiertes Token, das der Angular-Client nach dem Login erhält und bei jeder API-Anfrage im `Authorization`-Header mitsendet. Die `userId` wird in MyMusic **immer** aus dem `sub`-Claim des JWT bezogen — nie aus dem Request-Body oder Routing-Parametern.

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [keycloak](keycloak)

---

### Mandantentrennung

Mechanismus, der sicherstellt, dass jeder Benutzer ausschließlich seine eigenen Daten sieht. Technisch umgesetzt durch `userId` als Pflichtparameter in allen Queries und durch die [Ownership-Prüfung](glossar) in Commands. Die `userId` stammt immer aus dem [JWT / sub-Claim](glossar).

**Siehe**: [sicherheitskonzept](sicherheitskonzept)

---

### Rollenkonzept

MyMusic kennt zwei Rollen, vergeben als Keycloak Realm Roles:

| Rolle | Rechte |
|---|---|
| User | Eigene Sammlung verwalten (CRUD auf eigene Daten) |
| Admin | Alle User-Rechte + Benutzer inkl. aller Benutzerdaten löschen; Zugriff auf Swagger in Production |

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [keycloak](keycloak)

---

### Ownership-Prüfung

Handler-Pattern zur Durchsetzung der [Mandantentrennung](glossar) bei schreibenden Operationen. Ablauf:

1. Ressource per ID aus dem Repository laden
2. `resource.UserId` mit der `userId` aus dem JWT vergleichen
3. Bei Mismatch: `NotFoundException` (HTTP 404) — nicht 403, um die Existenz der Ressource nicht zu bestätigen

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [cqrs-framework](cqrs-framework)

---

### CORS (Cross-Origin Resource Sharing)

HTTP-Mechanismus, der dem Browser erlaubt, Anfragen an eine andere Domain als die des Frontends zu stellen. In MyMusic steuert eine Policy, welche Origins erlaubt sind:

- **Development**: alle `localhost`-Origins erlaubt
- **Production**: explizite Whitelist der tatsächlichen Domains

Erlaubte Methoden: `GET`, `POST`, `PUT`, `DELETE`. Erlaubte Header: `Authorization`, `Content-Type`.

**Siehe**: [sicherheitskonzept](sicherheitskonzept)

---

### Content Security Policy (CSP)

HTTP-Response-Header (oder Meta-Tag), der dem Browser vorschreibt, von welchen Quellen Skripte, Styles und andere Ressourcen geladen werden dürfen. Schützt den Angular-Client gegen XSS.

- **Lokal**: per `<meta http-equiv>` in `index.html`
- **Production**: per HTTP-Response-Header vom Webserver (bevorzugt)

**Siehe**: [sicherheitskonzept](sicherheitskonzept)

---

### Rate Limiting

Mechanismus, der die Anzahl eingehender Anfragen pro Zeiteinheit begrenzt. In MyMusic: globales Limit von **100 Requests pro Minute pro authentifiziertem Benutzer** (`userId` aus JWT). Bei Überschreitung: HTTP 429. Implementiert über die eingebaute ASP.NET Core Middleware (`Microsoft.AspNetCore.RateLimiting`).

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [fehler-und-ausnahmekonzept](fehler-und-ausnahmekonzept)

---

### Access Token

Kurzlebiges JWT, das Keycloak nach erfolgreicher Authentifizierung ausstellt. Der Angular-Client sendet es bei jeder API-Anfrage im `Authorization`-Header. In MyMusic beträgt die Gültigkeitsdauer **5 Minuten**.

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [keycloak](keycloak)

---

### Refresh Token

Token, das der Angular-Client verwendet, um ein abgelaufenes [Access Token](glossar) ohne erneuten Login zu erneuern. In MyMusic Gültigkeitsdauer: **30 Minuten (Sliding Expiry)** — der Timer wird bei jeder Nutzung zurückgesetzt.

**Siehe**: [sicherheitskonzept](sicherheitskonzept), [keycloak](keycloak)

---

## Projektspezifische Begriffe

### IRepository\<T\>

Generisches Repository-Interface für den Datenzugriff. Wird direkt per Dependency Injection in jeden Handler injiziert. Die konkrete Implementierung liegt im Infrastructure Layer und basiert auf [entity-framework](entity-framework).

**Siehe**: [repository-pattern](repository-pattern)

---

### ResponseBuilder

Eigenständiger Service, der per Dependency Injection in den Handler injiziert wird. Übernimmt das Mapping vom Domain-Objekt auf das Response-DTO und lädt bei Bedarf referenzierte Entitäten asynchron nach.

**Im Code**: `{Entität}ResponseBuilder`, z.B. `RecordResponseBuilder`

---

### Response-DTO

Datenübertragungsobjekt, das der Handler als Antwort zurückgibt. Wird vom [ResponseBuilder](glossar) aus dem Domain-Objekt erstellt. Enthält ausschließlich die für den Client relevanten Felder.

**Im Code**: `{Entität}Response`, z.B. `RecordResponse`

---

### ExceptionManager

Zentraler Service für alle Exceptions der Anwendung. Wird in jeden Handler injiziert. Kein Handler erzeugt Exceptions direkt — alle laufen über den Manager. Verhindert String-Duplikate und sorgt für einheitliche Fehlermeldungen.

**Im Code**: `ExceptionManager`

---

### ICurrentUserService

Service-Interface, das die `user_id` des aktuell eingeloggten Benutzers aus dem JWT-Token (sub-Claim) bereitstellt. Wird im Application Layer verwendet, um Datenzugriffe auf die eigenen Datensätze des Benutzers zu beschränken.

**Siehe**: [sicherheitskonzept](sicherheitskonzept)

---

### EntityResponse

Zweites DTO-Konzept neben dem [Response-DTO](glossar). Während `{Entität}Response` das vollständige Antwortobjekt für den Client enthält, liefert `{Entität}EntityResponse` eine flache Referenz auf eine referenzierte Entität (z.B. nur `Id` und `Name` eines Artists). Wird vom [ResponseBuilder](glossar) beim asynchronen Nachladen von Referenzen verwendet.

**Im Code**: `{Entität}EntityResponse`, z.B. `ArtistEntityResponse`
**Siehe**: [application-layer](application-layer), [codierrichtlinien](codierrichtlinien)

---

## Frontend-Begriffe (Angular)

### Signals (Angular)

Reaktives State-Management-Konzept in Angular 21. Ein Signal ist ein Wert-Container, der seine Abhängigen automatisch benachrichtigt, wenn sich der Wert ändert. In MyMusic wird der gesamte Zustand in der Angular-Anwendung über Signals verwaltet. Signals ersetzen manuelle `subscribe()`-Aufrufe und `ngOnInit`.

**Im Code**: `signal(...)`, `.update(data => ...)` — direktes Mutieren ist verboten
**Siehe**: [codierrichtlinien](codierrichtlinien), [angular-projektstruktur](angular-projektstruktur)

---

### rxResource (Angular)

Angular-Utility zum deklarativen Laden von Daten über HTTP. Kapselt den Lade-Zyklus (loading, success, error) als Signal und startet automatisch neu, wenn sich abhängige Signale ändern. In MyMusic Pflichtmuster für das Laden von Listendaten — `ngOnInit` + `subscribe()` ist verboten.

**Im Code**: `{entität}Resource`, z.B. `recordsResource`
**Siehe**: [codierrichtlinien](codierrichtlinien), [angular-projektstruktur](angular-projektstruktur)

---

### Standalone Component (Angular)

Angular-Komponente ohne `NgModule`. In Angular 21 der Standard. In MyMusic sind alle Komponenten `standalone: true` — `NgModule`-Komponenten sind verboten.

**Im Code**: `@Component({ standalone: true, ... })`
**Siehe**: [codierrichtlinien](codierrichtlinien), [angular-projektstruktur](angular-projektstruktur)

---

### Lazy Loading (Angular)

Routingstrategie, bei der Feature-Module erst beim ersten Navigieren in das Feature geladen werden — nicht beim App-Start. In MyMusic lädt `app.routes.ts` jedes Feature lazy über `loadRoutes()`.

**Siehe**: [angular-projektstruktur](angular-projektstruktur)

---

### AuthGuard / AdminGuard

Angular Route Guards, die den Zugriff auf geschützte Routen prüfen. Der `AuthGuard` blockiert nicht eingeloggte Benutzer und leitet auf den Login weiter. Der `AdminGuard` schützt die `/admin`-Route und prüft die Keycloak-Rolle `admin` direkt im JWT-Token — ohne Backend-Call.

**Im Code**: `core/AuthGuard`, `core/AdminGuard`
**Siehe**: [navigation-konzept](navigation-konzept), [sicherheitskonzept](sicherheitskonzept)

---

### HTTP-Interceptor (Angular)

Angular-Middleware, die jede ausgehende HTTP-Anfrage abfängt und das [Access Token](glossar) (JWT) automatisch im `Authorization`-Header anhängt. Liegt im `core/`-Ordner der Angular-Anwendung. Kein manuelles Token-Handling in Services oder Komponenten notwendig.

**Im Code**: `core/` (HTTP-Interceptor)
**Siehe**: [angular-projektstruktur](angular-projektstruktur), [sicherheitskonzept](sicherheitskonzept)

---

## Test-Begriffe

### Mock

Test-Double, das ein reales Objekt durch eine kontrollierte Attrappe ersetzt. In MyMusic werden `IRepository<T>`-Implementierungen in Handler-Unit-Tests durch Mocks ersetzt — keine echte Datenbankverbindung notwendig. Ermöglicht isoliertes Testen einzelner Handler.

**Siehe**: [unit-tests](unit-tests), [repository-pattern](repository-pattern)

---

### Integrationstest

Test, der mehrere Schichten gemeinsam prüft — typischerweise Handler mit echter Datenbankanbindung (In-Memory-EF oder echte Testdatenbank). In MyMusic sind Repository-Implementierungen gegen PostgreSQL, Keycloak-Integration und Minimal API Routing Ziele für Integrationstests — nicht für Unit Tests.

**Siehe**: [unit-tests](unit-tests), [grobe-testplanung](grobe-testplanung)

---

### E2E-Test (End-to-End-Test)

Test, der die vollständige Anwendung (Frontend + Backend + Datenbank) als Blackbox prüft — so wie ein echter Benutzer sie bedient. In MyMusic werden Angular-Komponenten und Frontend-Filterfunktionen als E2E-Test-Ziele eingestuft, nicht als Unit-Test-Ziele.

**Siehe**: [unit-tests](unit-tests), [grobe-testplanung](grobe-testplanung)

---

### AppHost / ServiceDefaults / Migrator

Drei Aspire-spezifische Solution-Projekte mit fest definierten Verantwortlichkeiten:

| Projekt | Verantwortlichkeit |
|---|---|
| `MyMusic.AppHost` | Orchestrierer — kennt und startet alle Dienste und Ressourcen |
| `MyMusic.ServiceDefaults` | Gemeinsame Konfiguration: OpenTelemetry, Health Checks, Service Discovery |
| `MyMusic.Migrator` | Einmaliger Job für EF-Migrationen; startet, migriert das Schema, beendet sich |

Die API startet erst, wenn der Migrator-Job erfolgreich abgeschlossen ist (`.WaitFor()`).

**Siehe**: [aspire-orchestrierung](aspire-orchestrierung), [dotnet-aspire](dotnet-aspire)

---

## Verwandte Seiten

- [domain-driven-design](domain-driven-design)
- [onion-architektur](onion-architektur)
- [cqrs](cqrs)
- [cqrs-framework](cqrs-framework)
- [application-layer](application-layer)
- [repository-pattern](repository-pattern)
- [domain-regeln](domain-regeln)
- [design-patterns](design-patterns)
- [record](record)
- [record-track](record-track)
- [artist](artist)
- [label](label)
- [genre](genre)
- [country](country)
- [zustandsbewertung](zustandsbewertung)
- [er-modell](er-modell)
- [architektur-übersicht](architektur-übersicht)
- [aspire-orchestrierung](aspire-orchestrierung)
- [sicherheitskonzept](sicherheitskonzept)
- [keycloak](keycloak)
- [fluent-validation](fluent-validation)
- [codierrichtlinien](codierrichtlinien)
- [angular-projektstruktur](angular-projektstruktur)
- [navigation-konzept](navigation-konzept)
- [fehler-und-ausnahmekonzept](fehler-und-ausnahmekonzept)
- [unit-tests](unit-tests)
- [grobe-testplanung](grobe-testplanung)
- [dotnet-aspire](dotnet-aspire)
- [minimal-api](minimal-api)
