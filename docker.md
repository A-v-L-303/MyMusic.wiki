# Docker

**Zusammenfassung**: Docker ist die Containerisierungs-Basis für beide Umgebungen von MyMusic — Development und Production.
**Quellen**: deployment-konzept.md, tech-stack-anwendung.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-08-06

---

## Rolle in MyMusic

MyMusic wird vollständig containerisiert betrieben. Docker bildet die gemeinsame Grundlage für Development und Production, auch wenn die Orchestrierung je Umgebung unterschiedlich gelöst ist.

## Development

In Development übernimmt [[dotnet-aspire]] die Orchestrierung. Aspire startet Docker-Container für Dienste ohne native .NET-Aspire-Integration automatisch:

| Dienst | Aspire-Typ |
|---|---|
| [[keycloak]] | `AddContainer()` mit offiziellem Docker-Image |
| [[angular]]-Frontend | Container (Prod-Modus) |

PostgreSQL und Seq haben First-Party-Aspire-Integrationen und werden ebenfalls als Container gestartet. Details zur Boot-Reihenfolge und Service Discovery sind in [[aspire-orchestrierung]] dokumentiert.

### Docker Volumes (Dev)

Aspire-Container sind per Default ephemer. Um PostgreSQL-Daten über Neustarts hinaus zu erhalten, muss ein explizites Docker Volume an den PostgreSQL-Container gebunden werden.

Auch [[keycloak]] erhält in Dev ein explizites Docker Volume (`/opt/keycloak/data`), damit Benutzerkonten Neustarts überstehen. Das ist eine reine Dev-Entscheidung: In Production (siehe unten) wird Keycloak stattdessen an eine PostgreSQL-Datenbank angebunden (siehe [[backup-konzept]]).

## Production

In Production ist Docker Compose die Deployment-Einheit. Alle Dienste laufen als Container im selben Docker-Netzwerk.

### Dienste

| Dienst | Beschreibung |
|---|---|
| Nginx | Reverse Proxy, TLS-Terminierung, Static File Serving (Angular-Build) |
| ASP.NET Core API | Backend-Container |
| [[keycloak]] | Identity Provider |
| [[postgresql]] | Datenbank |
| [[serilog-seq]] | Log-Aggregation |

### Netzwerk

Die Dienste kommunizieren intern über das Docker-Netzwerk. TLS wird am Nginx-Reverse-Proxy terminiert — die interne Kommunikation zwischen den Containern läuft unverschlüsselt. Details zum TLS-Konzept sind in [[sicherheitskonzept]] dokumentiert.

### Secret Management

Secrets (Keycloak Admin-Credentials, PostgreSQL-Passwort) werden über Environment Variables oder Docker Secrets bereitgestellt. Die finale Entscheidung steht noch aus — siehe [[sicherheitskonzept]].

### Hosting

Der Hosting-Anbieter (VPS / Root-Server) ist noch nicht entschieden — siehe [[deployment-konzept]].

---

## Verwandte Seiten

- [[deployment-konzept]]
- [[dotnet-aspire]]
- [[aspire-orchestrierung]]
- [[keycloak]]
- [[postgresql]]
- [[serilog-seq]]
- [[sicherheitskonzept]]
