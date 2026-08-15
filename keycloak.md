# Keycloak

**Zusammenfassung**: Open-Source-Identitäts- und Zugriffsmanagement. In MyMusic in Version 26.5 für Authentifizierung und Autorisierung vorgesehen.
**Quellen**: Tech Stack Anwendung.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-08-10

---

## Verwendung in MyMusic

Keycloak 26.5 ist Teil des Tech Stacks (Quelle: Tech Stack Anwendung.md). Es läuft als Container-Ressource und wird über [[aspire-orchestrierung]] gestartet (`AddContainer()` mit offiziellem Image).

Die API-Verbindung zu Keycloak erfolgt über eine Env-Variable (`WithEnvironment()`) — Aspire injiziert die Authority URL nicht automatisch.

Konfigurationsentscheidungen (siehe [[aspire-orchestrierung]]):

- **Health Check**: HTTP-Check auf `/health/ready`, API wartet via `WaitFor()` auf Keycloak-Readiness.
- **Realm/Client-Import**: Per `--import-realm`-Flag beim Containerstart, JSON-Datei versioniert im Repository unter `/keycloak/`.
- **Admin-Credentials**: Aspire-Parameter mit `secret: true`, Wert über `dotnet user-secrets` im AppHost — kein Hardcode, kein Commit.
- **Datenvolume (Dev)**: Explizites Docker-Volume `mymusic-keycloak-data` auf `/opt/keycloak/data`, damit Benutzerkonten über Container-Neustarts hinweg erhalten bleiben. Weicht bewusst von Production ab, wo Keycloak an eine PostgreSQL-Datenbank angebunden wird (siehe [[backup-konzept]]).
- **Port-Konfiguration**: Feste Host-Ports `8080` (http) und `9000` (management) statt der von Aspire sonst zufällig vergebenen Ports — die Keycloak-URL bleibt dadurch über Neustarts hinweg stabil.
- **User-Profile-Schema**: Nur `username` und `email` sind Pflichtfelder, `firstName`/`lastName` nicht erforderlich (siehe [[sicherheitskonzept]]).

## Bezug zu CQRS

Queries vom Typ `GetAll` nehmen immer eine `userId` (Quelle: CQRS Framework.md). Diese `userId` stammt typischerweise aus dem authentifizierten Kontext, der durch Keycloak bereitgestellt wird.

## Verwandte Seiten

- [[cqrs-framework]]
- [[aspire-orchestrierung]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]
