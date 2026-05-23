# Keycloak

**Zusammenfassung**: Open-Source-Identitäts- und Zugriffsmanagement. In MyMusic in Version 26.5 für Authentifizierung und Autorisierung vorgesehen.
**Quellen**: Tech Stack Anwendung.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-05-19

---

## Verwendung in MyMusic

Keycloak 26.5 ist Teil des Tech Stacks. Es läuft als Container-Ressource und wird über [[aspire-orchestrierung]] gestartet (`AddContainer()` mit offiziellem Image).

Die API-Verbindung zu Keycloak erfolgt über eine Env-Variable (`WithEnvironment()`) — Aspire injiziert die Authority URL nicht automatisch.

Vor der Implementierung offen: Realm/Client-Konfiguration (Import via JSON oder manuell), Health Check, Verwaltung der Admin-Credentials als Secret.

## Bezug zu CQRS

Queries vom Typ `GetAll` nehmen immer eine `userId`. Diese `userId` stammt typischerweise aus dem authentifizierten Kontext, der durch Keycloak bereitgestellt wird.

## Verwandte Seiten

- [[cqrs-framework]]
- [[aspire-orchestrierung]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]
