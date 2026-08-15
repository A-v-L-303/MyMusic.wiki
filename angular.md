# Angular

**Zusammenfassung**: Frontend-Framework von Google. In MyMusic in Version 22 als Client-Anwendung im Frontend-Layer.
**Quellen**: Tech Stack Anwendung.md, Architektur.md, Änderung Tech-Stack.md, aspire-orchestrierung-planung.md
**Zuletzt aktualisiert**: 2026-08-08

---

## Verwendung in MyMusic

Der Client ist eine Angular-22-Anwendung. Sie konsumiert die Backend-Endpunkte direkt. Für das Styling wird [[tailwind-css]] eingesetzt (Quelle: Änderung Tech-Stack.md).

Hinweis: Am 2026-07-15 wurde die Version von Angular 21 auf Angular 22 angehoben (Entscheidung des Projektinhabers). Begründung: Mehrere in Angular 21 noch experimentelle Features haben in Angular 22 Produktivstatus. Die Quelldokumente in `raw/` (Architektur.md, Tech Stack Anwendung.md) nennen noch Version 21.

Umgesetzt (Block 0c, `01 Repos/MyMusic/src/frontend/`, 2026-08-08): Angular 22 verwendet standardmäßig **Vitest** statt Karma/Jasmine und ist **zoneless** (kein `zone.js` mehr in den Standard-Dependencies) — beides war vorher nicht dokumentiert, da rein experimentell.

## Aspire-Integration

Angular läuft in Aspire über `AddJavaScriptApp()` (Dev) bzw. als Container (Prod) — **nicht** über `AddNpmApp()`. Letzteres stammte aus dem separaten Paket `Aspire.Hosting.NodeJs`, das bei Version 9.5.2 eingefroren wurde und nicht zur im Projekt verwendeten Aspire-Version 13.4.6 passt. Der Ersatz `AddJavaScriptApp()` (sowie `AddNodeApp()`, `AddViteApp()`, `AddNextJsApp()`, `AddBunApp()`) stammt aus dem neuen, dedizierten Paket `Aspire.Hosting.JavaScript` (verifiziert gegen die installierte 13.4.6-Assembly und den offiziellen Aspire-Sample `playground/AspireWithJavaScript` im Repository `dotnet/aspire`, Tag `v13.4.6`). Es startet als letzter Dienst, nachdem die API bereit ist (Quelle: aspire-orchestrierung-planung.md).

Aspire kann den API-Endpunkt nicht direkt in den Angular-Build injizieren. Angular lädt stattdessen eine `runtime-config.json` beim App-Start — der Wert darin kommt aus der Aspire-Umgebung zur Laufzeit. Details zum Mechanismus (Node-Skript plus `.WithEnvironment(...)` am AppHost) siehe `docs/adr/0009-angular-runtime-config-mechanismus.md` im Repository.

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
