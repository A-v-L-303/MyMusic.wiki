# Angular

**Zusammenfassung**: Frontend-Framework von Google. In MyMusic in Version 22 als Client-Anwendung im Frontend-Layer.
**Quellen**: Tech Stack Anwendung.md, Architektur.md, Änderung Tech-Stack.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-07-15

---

## Verwendung in MyMusic

Der Client ist eine Angular-22-Anwendung. Sie konsumiert die Backend-Endpunkte direkt. Für das Styling wird [[tailwind-css]] eingesetzt (Quelle: Änderung Tech-Stack.md).

Hinweis: Am 2026-07-15 wurde die Version von Angular 21 auf Angular 22 angehoben (Entscheidung des Projektinhabers). Begründung: Mehrere in Angular 21 noch experimentelle Features haben in Angular 22 Produktivstatus. Die Quelldokumente in `raw/` (Architektur.md, Tech Stack Anwendung.md) nennen noch Version 21.

## Aspire-Integration

Angular läuft in Aspire über `AddNpmApp()` (Dev) bzw. als Container (Prod). Es startet als letzter Dienst, nachdem die API bereit ist (Quelle: aspire-orchestrierung-planung.md).

Aspire kann den API-Endpunkt nicht direkt in den Angular-Build injizieren. Angular lädt stattdessen eine `runtime-config.json` beim App-Start — der Wert darin kommt aus der Aspire-Umgebung zur Laufzeit.

## Funktionsumfang

Die UI realisiert die in [[ziele]] beschriebenen Reiter:

- Record (Card-Ansicht, Filter nach Name, Artist, Label, Erscheinungsjahr, Land)
- Artist (Tabellenansicht, Filter nach Name, Label)
- Label (Tabellenansicht, Filter nach Name, Land)
- Genre (Tabellenansicht, Filter nach Name)
- Dashboard / Statistik (Anzahl Records je Format, Top Artists, Top Labels, Jahresverteilung)

## Verwandte Seiten

- [[ziele]]
- [[record]]
- [[artist]]
- [[label]]
- [[genre]]
- [[tailwind-css]]
- [[aspire-orchestrierung]]
- [[architektur-übersicht]]
- [[tech-stack-anwendung]]
