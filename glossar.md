# Glossar / Ubiquitäre Sprache

**Zusammenfassung**: Verbindliche Begriffsdefinitionen für MyMusic — fachliche Begriffe des Bounded Context, Architektur-Bausteine, CQRS-Begriffe und projektspezifische Komponenten.
**Quellen**: Projektziel.md, Ziele festlegen.md, ER-Modell MyMusic.png, Architektur.md, CQRS Framework.md, Application Layer.md
**Zuletzt aktualisiert**: 2026-05-23

---

## Bounded Context

MyMusic hat einen einzigen Bounded Context: die **private Musiksammlung eines Benutzers**. Alle Begriffe in diesem Glossar gelten ausschließlich innerhalb dieses Kontexts.

---

## Fachliche Begriffe

### Record

**Typ**: Aggregate Root (Entity)

Ein physischer Tonträger aus der privaten Sammlung des Benutzers — konkret eine Schallplatte oder eine CD. Record ist das zentrale Objekt der Anwendung und dient als Aggregate Root: alle zugehörigen [[record-track|Tracks]] werden über Record verwaltet.

Record hat immer genau ein [[label|Label]]. Zusätzlich kann Record einen [[artist|Artist]] als Hauptkünstler haben — dies ist optional (z.B. kein Hauptkünstler bei Compilations). Das Erscheinungsjahr und das Format sind Pflichtinformationen zur eindeutigen Identifikation des Tonträgers.

**Im Code**: `Record`
**Abgrenzung**: Der Begriff "Album" wird im Fachmodell nicht verwendet. Das Format `Album` ist ein möglicher Wert des Felds `format`, aber kein eigenes Konzept.

---

### Record Track (Track)

**Typ**: Entity (Teil des Record-Aggregats)

Ein einzelner Musiktitel auf einem [[record|Record]]. Ein Track ist immer genau einem Record zugeordnet und kann nicht eigenständig existieren. Die Position eines Tracks wird durch `record_side` (z.B. A, B) und `track_number` bestimmt.

Ein Track hat einen eigenen [[artist|Artist]], der vom Hauptkünstler von Record abweichen kann (z.B. bei Samplern oder Feature-Künstlern). Er trägt ebenfalls ein [[genre|Genre]].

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

Das Musiklabel, das Record veröffentlicht hat. Record ist genau einem Label zugeordnet. Ein Label hat ein [[country|Herkunftsland]], über das Records indirekt nach Land gefiltert werden können.

**Im Code**: `Label`

---

### Genre

**Typ**: Entity

Die Musikrichtung eines [[record-track|Tracks]]. Genre ist eine normalisierte, eigenständige Entität — kein Freitextfeld. Dadurch bleibt die Schreibweise konsistent und die Filterbarkeit ist gewährleistet.

Genre wird ausschließlich auf Track-Ebene vergeben, nicht auf Record-Ebene.

**Im Code**: `Genre`

---

### Country

**Typ**: Entity (Stammdaten)

Das Herkunftsland eines [[label|Labels]]. Country ist eine eigenständige Entität mit einem vollständigen Ländernamen und einem Ländercode (ISO 3166). Country enthält ausschließlich Stammdaten und hat keine eigene fachliche Verhaltenslogik.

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

Die physische Seite eines Tonträgers, auf der ein [[record-track|Track]] zu finden ist. Typische Werte: `A`, `B` oder `1`, `2`, `3`. Bei CDs entfällt dieses Konzept fachlich, das Feld ist aber technisch vorhanden.

**Im Code**: `RecordTrack.record_side`

---

### Condition (Zustandsbewertung)

**Typ**: Wert (Enum auf Record)

Der physische Zustand eines [[record|Records]] — Schallplatte oder CD. Die Bewertung folgt dem [[glossar|Goldmine-Standard]] und ist als PostgreSQL-ENUM `record_condition` abgebildet. Gültige Stufen in absteigender Qualität: `Mint`, `NM`, `VG+`, `VG`, `G+`, `G`, `P`. Standardwert: `VG`.

**Im Code**: `record.condition` (PostgreSQL-ENUM `record_condition`)
**Siehe**: [[zustandsbewertung]]

---

### Goldmine-Standard

**Typ**: Fachliches Bewertungssystem

Branchenübliches Bewertungssystem für den physischen Zustand von Tonträgern, das von Discogs für den Marktplatz verwendet wird. Definiert sieben Zustandsstufen von `Mint` (perfekt) bis `Poor` (stark beschädigt) mit getrennten Kriterien für Vinyl und CD. In MyMusic ist der Goldmine-Standard die Grundlage für das [[glossar|Condition]]-Feld auf [[record|Record]].

**Siehe**: [[zustandsbewertung]]

---

### Sammlung

**Typ**: Fachliches Konzept (kein eigenes Objekt im Modell)

Die Gesamtheit aller [[record|Records]] eines Benutzers. Die Sammlung ist implizit über den `user_id`-Filter abgegrenzt. Es gibt keine eigene `Sammlung`-Entität.

---

### Benutzer (User)

**Typ**: Identitätskonzept (extern — [[keycloak]])

Eine Person, die MyMusic nutzt. Der Benutzer wird nicht als eigene Datenbanktabelle geführt. Die Identität und Authentifizierung werden von [[keycloak|Keycloak]] verwaltet. Der `user_id`-Wert aus dem Keycloak-Token ist auf allen benutzerinduvidellen Entitäten (`Record`, `Artist`, `Label`, `Genre`, `RecordTrack`) als Spalte vorhanden und dient der Datentrennung zwischen Benutzern.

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

**Siehe**: [[domain-driven-design]]

---

### Onion-Architektur

Schichtenarchitektur mit konzentrischen Layern. Abhängigkeiten zeigen ausschließlich von außen nach innen. Der innerste Kern (Domain) kennt keine Infrastruktur, keine Frameworks und kein UI.

MyMusic gliedert das Backend in vier Layer: Core → Application → Infrastructure → API.

**Siehe**: [[onion-architektur]]

---

### Core Layer

Innerster Layer der [[onion-architektur|Onion-Architektur]]. Enthält ausschließlich fachliche Bausteine: Entities, Value Objects, Aggregates und Domain Events. Keine Abhängigkeiten zu Frameworks oder Datenbanktechnologien.

---

### Application Layer

Zweiter Layer. Enthält Use-Cases in Form von Commands und Queries sowie deren Handler. Kapselt die Geschäftslogik und orchestriert den Zugriff auf den Core Layer und die Infrastruktur.

**Siehe**: [[application-layer]]

---

### Infrastructure Layer

Dritter Layer. Enthält die technischen Implementierungen: Datenbankzugriff via [[entity-framework]] auf [[postgresql]], konkrete Repository-Implementierungen und externe Dienste.

---

### API Layer

Äußerster Layer. Exponiert die Anwendung nach außen über HTTP-Endpunkte im Stil von [[minimal-api]]. Nimmt Anfragen entgegen, leitet sie als Commands oder Queries an den Application Layer weiter und gibt die Response zurück.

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
**Siehe**: [[domain-regeln]], [[design-patterns]]

---

### Builder Pattern

Ergänzt die [[glossar|Factory Method]] für komplexe Objekte mit vielen optionalen Parametern. Ein innerer `Builder` nimmt die Parameter schrittweise über eine Fluent-API entgegen; `Build()` schließt die Konstruktion ab. In MyMusic eingesetzt für Value Objects und den Record-Aufbau.

```csharp
var features = Record.Create()
    .WithLabel(command.LabelId)
    .WithArtist(command.ArtistId)
    .WithFormat(command.Format)
    .Build();
```

**Siehe**: [[domain-regeln]], [[design-patterns]]

---

### Immutability

Domain-Regel: Eine Entität wird nach ihrer Erzeugung nicht mutiert. `Update(...)` gibt stets eine **neue Instanz** zurück — `this` bleibt unverändert. Alle Properties sind `private set` oder `private init`. Das Prinzip gilt für alle Entities im Core Layer.

**Siehe**: [[domain-regeln]]

---

### Domain Event

Ereignis, das eine fachlich relevante Zustandsänderung in der Domain beschreibt. In MyMusic als Baustein im Core Layer vorgesehen; konkrete Events sind noch nicht definiert.

---

## CQRS-Begriffe

### CQRS (Command Query Responsibility Segregation)

Architekturprinzip, das schreibende (Command) und lesende (Query) Operationen in getrennte Pfade aufteilt. In MyMusic als Eigenentwicklung umgesetzt — kein MediatR.

**Siehe**: [[cqrs]], [[cqrs-framework]]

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

**Siehe**: [[cqrs-framework]]

---

### Pipeline-Decorator

Middleware-Schicht, die vor jedem Handler in der CQRS-Pipeline ausgeführt wird. In MyMusic übernimmt ein FluentValidation-Decorator die Eingabevalidierung: Er läuft vor dem eigentlichen Handler, prüft den Command gegen einen `AbstractValidator<T>` und wirft bei Fehler eine Exception (HTTP 400). Commands selbst bleiben reine DTOs ohne DataAnnotations.

**Siehe**: [[cqrs-framework]], [[fluent-validation]], [[sicherheitskonzept]]

---

## Sicherheitsbegriffe

### Authorization Code + PKCE

OAuth 2.0 Auth Flow für den Angular-Client. Der Browser erhält keinen Client Secret — stattdessen wird ein kryptografischer `code_verifier` / `code_challenge` ausgetauscht. Kein Implicit Flow. Keycloak ist der Authorization Server.

**Siehe**: [[sicherheitskonzept]], [[keycloak]]

---

### JWT / sub-Claim

JSON Web Token — von Keycloak signiertes Token, das der Angular-Client nach dem Login erhält und bei jeder API-Anfrage im `Authorization`-Header mitsendet. Die `userId` wird in MyMusic **immer** aus dem `sub`-Claim des JWT bezogen — nie aus dem Request-Body oder Routing-Parametern.

**Siehe**: [[sicherheitskonzept]], [[keycloak]]

---

### Mandantentrennung

Mechanismus, der sicherstellt, dass jeder Benutzer ausschließlich seine eigenen Daten sieht. Technisch umgesetzt durch `userId` als Pflichtparameter in allen Queries und durch die [[glossar|Ownership-Prüfung]] in Commands. Die `userId` stammt immer aus dem [[glossar|JWT / sub-Claim]].

**Siehe**: [[sicherheitskonzept]]

---

### Rollenkonzept

MyMusic kennt zwei Rollen, vergeben als Keycloak Realm Roles:

| Rolle | Rechte |
|---|---|
| User | Eigene Sammlung verwalten (CRUD auf eigene Daten) |
| Admin | Alle User-Rechte + Benutzer inkl. aller Benutzerdaten löschen; Zugriff auf Swagger in Production |

**Siehe**: [[sicherheitskonzept]], [[keycloak]]

---

### Ownership-Prüfung

Handler-Pattern zur Durchsetzung der [[glossar|Mandantentrennung]] bei schreibenden Operationen. Ablauf:

1. Ressource per ID aus dem Repository laden
2. `resource.UserId` mit der `userId` aus dem JWT vergleichen
3. Bei Mismatch: `NotFoundException` (HTTP 404) — nicht 403, um die Existenz der Ressource nicht zu bestätigen

**Siehe**: [[sicherheitskonzept]], [[cqrs-framework]]

---

## Projektspezifische Begriffe

### IRepository\<T\>

Generisches Repository-Interface für den Datenzugriff. Wird direkt per Dependency Injection in jeden Handler injiziert. Die konkrete Implementierung liegt im Infrastructure Layer und basiert auf [[entity-framework]].

**Siehe**: [[repository-pattern]]

---

### ResponseBuilder

Eigenständiger Service, der per Dependency Injection in den Handler injiziert wird. Übernimmt das Mapping vom Domain-Objekt auf das Response-DTO und lädt bei Bedarf referenzierte Entitäten asynchron nach.

**Im Code**: `{Entität}ResponseBuilder`, z.B. `RecordResponseBuilder`

---

### Response-DTO

Datenübertragungsobjekt, das der Handler als Antwort zurückgibt. Wird vom [[glossar|ResponseBuilder]] aus dem Domain-Objekt erstellt. Enthält ausschließlich die für den Client relevanten Felder.

**Im Code**: `{Entität}Response`, z.B. `RecordResponse`

---

### ExceptionManager

Zentraler Service für alle Exceptions der Anwendung. Wird in jeden Handler injiziert. Kein Handler erzeugt Exceptions direkt — alle laufen über den Manager. Verhindert String-Duplikate und sorgt für einheitliche Fehlermeldungen.

**Im Code**: `ExceptionManager`

---

### ICurrentUserService

Service-Interface, das die `user_id` des aktuell eingeloggten Benutzers aus dem JWT-Token (sub-Claim) bereitstellt. Wird im Application Layer verwendet, um Datenzugriffe auf die eigenen Datensätze des Benutzers zu beschränken.

**Siehe**: [[sicherheitskonzept]]

---

### EntityResponse

Zweites DTO-Konzept neben dem [[glossar|Response-DTO]]. Während `{Entität}Response` das vollständige Antwortobjekt für den Client enthält, liefert `{Entität}EntityResponse` eine flache Referenz auf eine referenzierte Entität (z.B. nur `Id` und `Name` eines Artists). Wird vom [[glossar|ResponseBuilder]] beim asynchronen Nachladen von Referenzen verwendet.

**Im Code**: `{Entität}EntityResponse`, z.B. `ArtistEntityResponse`
**Siehe**: [[application-layer]], [[codierrichtlinien]]

---

### AppHost / ServiceDefaults / Migrator

Drei Aspire-spezifische Solution-Projekte mit fest definierten Verantwortlichkeiten:

| Projekt | Verantwortlichkeit |
|---|---|
| `MyMusic.AppHost` | Orchestrierer — kennt und startet alle Dienste und Ressourcen |
| `MyMusic.ServiceDefaults` | Gemeinsame Konfiguration: OpenTelemetry, Health Checks, Service Discovery |
| `MyMusic.Migrator` | Einmaliger Job für EF-Migrationen; startet, migriert das Schema, beendet sich |

Die API startet erst, wenn der Migrator-Job erfolgreich abgeschlossen ist (`.WaitFor()`).

**Siehe**: [[aspire-orchestrierung]], [[dotnet-aspire]]

---

## Verwandte Seiten

- [[domain-driven-design]]
- [[onion-architektur]]
- [[cqrs]]
- [[cqrs-framework]]
- [[application-layer]]
- [[repository-pattern]]
- [[domain-regeln]]
- [[design-patterns]]
- [[record]]
- [[record-track]]
- [[artist]]
- [[label]]
- [[genre]]
- [[country]]
- [[zustandsbewertung]]
- [[er-modell]]
- [[architektur-übersicht]]
- [[aspire-orchestrierung]]
- [[sicherheitskonzept]]
- [[keycloak]]
- [[fluent-validation]]
- [[codierrichtlinien]]
