# Deployment-Konzept

**Zusammenfassung**: Geplante Strategie für den Betrieb von MyMusic in Development und Production.
**Quellen**: Gespräch 2026-05-21
**Zuletzt aktualisiert**: 2026-05-21

---

## Containerisierung

MyMusic wird vollständig containerisiert betrieben. [[Docker|docker]] ist die Basis für beide Umgebungen.

## Development

In der Development-Umgebung übernimmt [[dotnet-aspire]] die Orchestrierung aller Dienste. Die Aspire-Konfiguration ist in [[aspire-orchestrierung]] dokumentiert.

## Production

In Production wird Docker Compose als Deployment-Einheit eingesetzt. Ein Reverse Proxy (Nginx) sitzt vor den Anwendungsdiensten und übernimmt TLS-Terminierung, Routing und die Auslieferung des Angular-Builds als statische Dateien.

### Dienste

| Dienst | Beschreibung |
|---|---|
| Nginx | Reverse Proxy, Static File Serving (Angular) |
| ASP.NET Core API | Backend |
| Keycloak | Identity Provider ([[keycloak]]) |
| PostgreSQL | Datenbank ([[postgresql]]) |
| Seq | Log-Aggregation ([[serilog-seq]]) |

### TLS

TLS wird in Production am Reverse Proxy terminiert. Die interne Kommunikation zwischen den Diensten läuft innerhalb des Docker-Netzwerks. Die genaue TLS-Strategie ist noch offen — siehe [[sicherheitskonzept]].

### Secret Management

Secrets (Keycloak Admin-Credentials, PostgreSQL-Passwort) werden in Production über Environment Variables oder Docker Secrets bereitgestellt. Die finale Entscheidung steht noch aus — siehe [[sicherheitskonzept]].

### Hosting

Der Hosting-Anbieter (VPS / Root-Server) ist noch nicht entschieden.

---

## Verwandte Seiten

- [[aspire-orchestrierung]]
- [[dotnet-aspire]]
- [[sicherheitskonzept]]
- [[backup-konzept]]
- [[keycloak]]
- [[postgresql]]
- [[serilog-seq]]
