# Keycloak

**Zusammenfassung**: Open-Source-Identitäts- und Zugriffsmanagement. In MyMusic in Version 26.5 für Authentifizierung und Autorisierung vorgesehen.
**Quellen**: Tech Stack Anwendung.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-05-23

---

## Verwendung in MyMusic

Keycloak 26.5 ist Teil des Tech Stacks (Quelle: Tech Stack Anwendung.md). Es läuft als Container-Ressource und wird über [[aspire-orchestrierung]] gestartet (`AddContainer()` mit offiziellem Image).

Die API-Verbindung zu Keycloak erfolgt über eine Env-Variable (`WithEnvironment()`) — Aspire injiziert die Authority URL nicht automatisch.

Konfigurationsentscheidungen (siehe [[aspire-orchestrierung]]):

- **Health Check**: HTTP-Check auf `/health/ready`, API wartet via `WaitFor()` auf Keycloak-Readiness.
- **Realm/Client-Import**: Per `--import-realm`-Flag beim Containerstart, JSON-Datei versioniert im Repository unter `/keycloak/`.
- **Admin-Credentials**: Aspire-Parameter mit `secret: true`, Wert über `dotnet user-secrets` im AppHost — kein Hardcode, kein Commit.

## Bezug zu CQRS

Queries vom Typ `GetAll` nehmen immer eine `userId` (Quelle: CQRS Framework.md). Diese `userId` stammt typischerweise aus dem authentifizierten Kontext, der durch Keycloak bereitgestellt wird.

## Verwandte Seiten

- [[cqrs-framework]]
- [[aspire-orchestrierung]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]
