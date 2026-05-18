# Minimal API

**Zusammenfassung**: ASP.NET-Core-Stil für schlanke HTTP-Endpunkte ohne Controller-Boilerplate. In MyMusic der gewählte Stil für die Web APIs im API Layer.
**Quellen**: Architektur.md, Tech Stack Anwendung.md
**Zuletzt aktualisiert**: 2026-05-16

---

## Verwendung in MyMusic

Der API Layer von MyMusic stellt Endpunkte im Minimal-API-Stil bereit (Quelle: Architektur.md). Grundlage ist ASP.NET Core 10 (Quelle: Tech Stack Anwendung.md).

## Bezug zu CQRS

Endpunkte rufen typischerweise [[cqrs]]-Commands und -Queries auf. Konventionen siehe [[cqrs-framework]].

## Verwandte Seiten

- [[architektur-übersicht]]
- [[cqrs]]
- [[cqrs-framework]]
- [[swagger]]
- [[tech-stack-anwendung]]
