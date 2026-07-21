# .NET Aspire

**Zusammenfassung**: Microsoft-Stack für die Orchestrierung verteilter .NET-Anwendungen mit Service-Discovery, Telemetrie und Konfiguration. In MyMusic in Version 13 vorgesehen.
**Quellen**: Tech Stack Anwendung.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-05-19

---

## Verwendung in MyMusic

.NET Aspire 13 orchestriert alle MyMusic-Dienste (Quelle: Tech Stack Anwendung.md). Die konkrete Konfiguration ist in [[aspire-orchestrierung]] beschrieben.

Drei Solution-Projekte bilden die Aspire-Infrastruktur:

- `MyMusic.AppHost` — Orchestrierer, kennt alle Projekte und Ressourcen
- `MyMusic.ServiceDefaults` — gemeinsame Konfiguration (OpenTelemetry, Health Checks, Service Discovery)
- `MyMusic.Migrator` — einmaliger EF-Migrations-Job, startet vor der API

## Verwandte Seiten

- [[aspire-orchestrierung]]
- [[architektur-übersicht]]
- [[serilog-seq]]
- [[tech-stack-anwendung]]
