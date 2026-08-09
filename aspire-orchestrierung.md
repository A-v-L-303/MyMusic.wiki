# Aspire-Orchestrierung

**Zusammenfassung**: Konkrete Planung der .NET Aspire-Orchestrierung für MyMusic — Dienste, Boot-Reihenfolge, Service Discovery und Berechtigungskonzept.
**Quellen**: aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-08-09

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
| [[angular]]-Frontend | `AddJavaScriptApp()` aus dem Paket `Aspire.Hosting.JavaScript` (Dev) / Container (Prod) — nicht `AddNpmApp()`, das mit `Aspire.Hosting.NodeJs` bei Version 9.5.2 eingefroren wurde |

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
| Angular | Keycloak Authority URL | `runtime-config.json`, analog zur API-Basis-URL |

Angular ist der Sonderfall: Aspire kann weder den API-Endpunkt noch die Keycloak-Authority-URL direkt in den Angular-Build injizieren. Angular lädt eine `runtime-config.json` beim App-Start — beide Werte darin kommen aus der Aspire-Umgebung.

---

## Datenpersistenz (Dev)

Aspire-Container sind per Default ephemer — PostgreSQL-Daten gehen bei jedem Neustart verloren. Für die Entwicklung muss ein explizites Volume an den PostgreSQL-Container gebunden werden.

Keycloak erhält ebenfalls ein explizites Docker-Volume für `/opt/keycloak/data` (`WithVolume()`, da Keycloak als generische Container-Ressource läuft) — damit bleiben in Keycloak angelegte Benutzerkonten über Neustarts hinweg erhalten. Das ist eine bewusste Dev-only-Entscheidung und weicht von der für Production dokumentierten Lösung ab: Dort wird Keycloak an eine echte PostgreSQL-Datenbank angebunden (siehe [[backup-konzept]]), nicht an seine eingebaute Datei-DB.

---

## Keycloak-Konfiguration

Alle fünf Punkte entschieden:

**Health Check**: Keycloak-Container wird mit einem HTTP-Health-Check auf `/health/ready` konfiguriert (Endpunkt ist in Keycloak 26.x standardmäßig aktiv). Die API wartet via `WaitFor()` auf den Keycloak-Container — sie startet erst, wenn Keycloak den Status "ready" meldet.

**JSON-Import-Prozess**: Keycloak wird beim Start mit dem `--import-realm`-Flag gestartet. Die Realm-JSON-Datei liegt versioniert im Repository unter `/keycloak/` und wird in den Container gemountet. Keycloak importiert beim Start automatisch alle Dateien aus dem Import-Verzeichnis — reproduzierbar und ohne manuelle Schritte.

**Admin-Credentials**: Verwaltet als Aspire-Parameter mit `secret: true`. Der Wert wird lokal über `dotnet user-secrets` im AppHost gesetzt — kein Hardcode im Code, kein Commit ins Repository. Der Parameter wird als Umgebungsvariable in den Keycloak-Container injiziert.

**Datenvolume (Dev)**: Explizites Docker-Volume `mymusic-keycloak-data` auf `/opt/keycloak/data`, damit Benutzerkonten (z. B. ein manuell angelegter Testaccount) über Container-Neustarts hinweg erhalten bleiben. Für Production ist stattdessen eine echte PostgreSQL-Datenbank vorgesehen (siehe [[backup-konzept]]) — Dev und Production nutzen hier bewusst unterschiedliche Mechanismen.

**Port-Konfiguration**: Die beiden Keycloak-Endpunkte `http` und `management` erhalten feste Host-Ports (`8080` bzw. `9000`, identisch zu den container-internen Ports) statt der von Aspire sonst zufällig vergebenen Host-Ports. Ohne festen Port wechselt die Keycloak-URL bei jedem Neustart des AppHosts, was feste Referenzen (Bookmarks, Postman, Redirect-URIs) unbrauchbar macht.

Seit der Umsetzung des Angular-Login-Flows (siehe [[user-stories-authentifizierung]]) gilt dieselbe Begründung auch für das Angular-Frontend: Sein Host-Port ist ebenfalls fest auf `4200` gepinnt (statt des von Aspire sonst vergebenen dynamischen Ports), weil der Keycloak-Realm-Client `mymusic-angular` seine `redirectUris`/`webOrigins` hart auf `http://localhost:4200` hinterlegt hat — ein wechselnder Port hätte den Login-Flow beim Start über den AppHost unbrauchbar gemacht.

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
- [[minimal-api]]
- [[architektur-übersicht]]
- [[user-stories-authentifizierung]]
