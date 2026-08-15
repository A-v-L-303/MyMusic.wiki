# Minimal API

**Zusammenfassung**: ASP.NET-Core-Stil für schlanke HTTP-Endpunkte ohne Controller-Boilerplate. In MyMusic der gewählte Stil für die Web APIs im API Layer.
**Quellen**: Architektur.md, Tech Stack Anwendung.md, Klärung 2026-07-29 (Block 2)
**Zuletzt aktualisiert**: 2026-07-29

---

## Verwendung in MyMusic

Der API Layer von MyMusic stellt Endpunkte im Minimal-API-Stil bereit (Quelle: Architektur.md). Grundlage ist ASP.NET Core 10 (Quelle: Tech Stack Anwendung.md).

## Verzeichnisstruktur

Analog zu [[application-layer]] und [[domain-regeln]] werden Endpoint-Dateien nach
Kategorie und Entität gruppiert, nicht flach im Projektstamm abgelegt:

```
Api/
├── Endpoints/{Kategorie}/{Entität}/
│   ├── {Entität}Endpoints.cs
│   └── {Entität}Request.cs (falls ein Request-DTO gebraucht wird)
├── CurrentUserService.cs        -- Cross-Cutting-Infrastruktur, bleibt im Projektstamm
├── GlobalExceptionHandler.cs    -- Cross-Cutting-Infrastruktur, bleibt im Projektstamm
├── GlobalUsing.cs
└── Program.cs
```

Festgelegt am 2026-07-29 bei der Umsetzung von Block 2 (Genre); zuvor lag
`MeEndpoints.cs` flach im Projektstamm und wurde nach
`Endpoints/System/CurrentUser/` verschoben, damit ein einheitliches Muster gilt.

## Bezug zu CQRS

Endpunkte rufen typischerweise [[cqrs]]-Commands und -Queries auf. Konventionen siehe [[cqrs-framework]].

## Verwandte Seiten

- [[architektur-übersicht]]
- [[cqrs]]
- [[cqrs-framework]]
- [[swagger]]
- [[tech-stack-anwendung]]
