# Aspire-Orchestrierung

**Zusammenfassung**: Konkrete Planung der .NET Aspire-Orchestrierung für MyMusic — Dienste, Boot-Reihenfolge, Service Discovery und Berechtigungskonzept.
**Quellen**: aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-05-23

---

## Dienste und ihre Aspire-Kategorie

### First-Party Integrationen

| Dienst | Aspire-Typ |
|---|---|
| ASP.NET Core API ([[minimal-api]]) | `AddProject<>()` |
| [[postgresql]] | `AddPostgres()` + `AddDatabase()` |
| [[serilog-seq]] | `AddSeq()` |

### Container-Ressourcen

| Dienst | Aspire-Typ |
|---|---|
| [[keycloak]] | `AddContainer()` mit offiziellem Image |
| [[angular]]-Frontend | `AddNpmApp()` (Dev) / Container (Prod) |

---

## Solution-Projekte

| Projekt | Zweck |
|---|---|
| `MyMusic.AppHost` | Orchestrierer — kennt alle Projekte und Ressourcen |
| `MyMusic.ServiceDefaults` | Gemeinsame Konfiguration: OpenTelemetry, Health Checks, Service Discovery |
| `MyMusic.Migrator` | Separates Konsolen-Projekt für EF-Migrationen als Aspire-Job |

Alle Dienst-Projekte (API, Migrator) referenzieren `MyMusic.ServiceDefaults` und rufen `AddServiceDefaults()` auf.

---

## Boot-Reihenfolge

```
AppHost startet:
  1. PostgreSQL          (Datenbank bereit)
  2. Seq                 (Logging bereit)
  3. Keycloak            (Identity bereit)
  4. Migrator-Job        → WaitFor(PostgreSQL)
                           läuft, migriert Schema, beendet sich
  5. API                 → WaitFor(Migrator-Job)
                           WaitFor(Keycloak)
  6. Angular-Frontend    → WaitFor(API)
```

Der Migrator ist ein einmaliger Job — kein Dauerdienst. Die API startet erst, wenn der Migrator erfolgreich beendet wurde. Das Modell wird über `.WaitFor()` in Aspire abgebildet.

---

## Service-Discovery-Kette

| Konsument | Ressource | Wie |
|---|---|---|
| API | PostgreSQL Connection String | Aspire inject (automatisch) |
| API | Seq Endpoint | Aspire inject (automatisch) |
| API | Keycloak Authority URL | Env-Variable via `WithEnvironment()` |
| Migrator | PostgreSQL Connection String | Aspire inject (automatisch) |
| Angular | API Base URL | `runtime-config.json` (Laufzeit, nicht Build-Zeit) |

Angular ist der Sonderfall: Aspire kann den API-Endpunkt nicht direkt in den Angular-Build injizieren. Angular lädt eine `runtime-config.json` beim App-Start — der Wert darin kommt aus der Aspire-Umgebung.

---

## Datenpersistenz (Dev)

Aspire-Container sind per Default ephemer — PostgreSQL-Daten gehen bei jedem Neustart verloren. Für die Entwicklung muss ein explizites Volume an den PostgreSQL-Container gebunden werden.

---

## Keycloak-Offene Punkte

Zu klären vor der Implementierung:

- Health Check für Keycloak definieren, damit die API nicht vor Keycloak-Readiness startet
- Admin-Credentials als Secret oder Env-Variable verwalten — nicht hardcoded im AppHost

Entschieden (siehe [[sicherheitskonzept]]):

- Realm und Client werden per JSON-Import eingerichtet — reproduzierbar und versionierbar

---

## Berechtigungskonzept Datenbank

| Dienst | DB-Rechte |
|---|---|
| Migrator | DDL + DML (Schema anlegen/ändern, Daten lesen/schreiben) |
| API | DML (nur lesen/schreiben, kein Schema) |

Die API bekommt keine DDL-Rechte. Das verhindert, dass Anwendungscode versehentlich das Schema verändert.

---

## Verwandte Seiten

- [[dotnet-aspire]]
- [[postgresql]]
- [[entity-framework]]
- [[keycloak]]
- [[angular]]
- [[serilog-seq]]
- [[m