# Keycloak

**Zusammenfassung**: Open-Source-Identitäts- und Zugriffsmanagement. In MyMusic in Version 26.5 für Authentifizierung und Autorisierung vorgesehen.
**Quellen**: Tech Stack Anwendung.md
**Zuletzt aktualisiert**: 2026-05-16

---

## Verwendung in MyMusic

Keycloak 26.5 ist Teil des Tech Stacks (Quelle: Tech Stack Anwendung.md). Konkrete Konfiguration und Integration sind in den Quellen bisher nicht beschrieben. Prüfungsbedürftig.

## Bezug zu CQRS

Queries vom Typ `GetAll` nehmen immer eine `userId` (Quelle: CQRS Framework.md). Diese `userId` stammt typischerweise aus dem authentifizierten Kontext, der durch Keycloak bereitgestellt wird.

## Verwandte Seiten

- [[cqrs-framework]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]
