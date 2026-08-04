# Domain Regeln

**Zusammenfassung**: Verbindliche Coding-Regeln für alle Entitäten und Value Objects im Domain Layer von MyMusic.
**Quellen**: Domain Regeln.md, Block-2-Umsetzung Genre (2026-08-04)
**Zuletzt aktualisiert**: 2026-08-04

---

## Verzeichnisstruktur

```
Domain/
├── DomainModels/{Kategorie}/{Entität}/
│   ├── {Entität}.cs
│   ├── ValueObjects/{Entität}Features.cs
│   └── Enums/{Entität}Type.cs
└── Contracts/Repository/
    └── IRepository.cs
```

`{Kategorie}` folgt derselben Konvention wie im Application Layer (siehe
[[application-layer]], Abschnitt „Kategorie-Konvention") — für Genre, Country,
Label und Artist gilt `Stammdaten`.

### Materialisierung durch EF Core

Der `internal`-Konstruktor mit dem vollen Parametersatz (inkl. `id`) dient EF
Core zugleich als Constructor-Binding-Ziel beim Lesen aus der Datenbank — kein
zusätzlicher parameterloser Konstruktor und keine öffentlichen Setter nötig.
Details: `docs/adr/0006-domain-entity-materialisierung-und-namenskollision.md`
im Anwendungs-Repository.

## Entitäten (Aggregate)

Alle Entitäten folgen diesen Kernregeln (Quelle: Domain Regeln.md):

- Alle Properties: `private set` oder `private init` — kein direktes Setzen von außen.
- Konstruktor: `internal` — kein `new Entity()` von außen erlaubt.
- Erzeugung ausschließlich über die statische `Create(...)`-Methode (Factory Method Pattern).
- `Update(...)` gibt immer eine **neue Instanz** zurück — `this` wird nie mutiert (Immutability).
- Validierung im Konstruktor mit Exception (deutsche Fehlermeldungen).

Damit ist es strukturell unmöglich, eine Entität in einem ungültigen Zustand zu instanziieren.

## Value Objects

Value Objects ergänzen Entitäten um wertebasierte Konzepte ohne eigene Identität (Quelle: Domain Regeln.md):

- Als `record`-Typ implementiert (eingebaute Wertegleichheit über alle Properties).
- Konstruktor `private` — Einstieg ausschließlich über `Create()` → Builder.

## Regelübersicht

| Regel                               | Begründung                                   |
|-------------------------------------|----------------------------------------------|
| Keine `public` Setter               | Konsistenz durch Domain-Methoden erzwingen   |
| `Update()` gibt neue Instanz zurück | Immutability nach Erzeugung                  |
| Validierung im Konstruktor          | Ungültige Zustände sind nicht instanziierbar |
| Einheiten direkt im Value Object    | Keine losen Strings im Handler               |

## Verwandte Seiten

- [[design-patterns]]
- [[domain-driven-design]]
- [[codierrichtlinien]]
- [[record]]
- [[artist]]
- [[label]]
- [[genre]]
- [[record-track]]
- [[application-layer]]
