# Design System – Überblick

**Zusammenfassung**: Überblick über das MyMusic Design System — Zweck, Struktur, visuelle Grundlagen und Verwendungshinweise.
**Quellen**: `raw/design_system/README.md`, Korrektur 2026-08-23, Klärung mit dem Projektinhaber am 2026-08-24
**Zuletzt aktualisiert**: 2026-08-24

---

## Was ist das Design System?

Das MyMusic Design System ist eine **visuelle Stilreferenz** für das Angular/Tailwind-Frontend. Es definiert Farben, Typografie, Abstände, Radien und fertige Komponenten-Klassen — framework-agnostisch als reine CSS-Tokens und Klassen, zugleich vollständig Tailwind-kompatibel.

Es ist klar, kompakt und **datenorientiert**: scannbare Dichte statt Dekoration, mit einer einzigen bewussten Akzentfarbe.

---

## Dateistruktur

| Pfad | Inhalt |
|---|---|
| `colors_and_type.css` | Foundation-Tokens: Farben (Light+Dark), Typografie, Abstände, Radien, Elevation |
| `components.css` | Komponenten-Klassen: Buttons, Felder, Karten, Badges, Tabs, AppBar, Modal, States |
| `tailwind/tailwind.config.js` | Tailwind v3-Theme — mappt alle Tokens auf Utility-Klassen |
| `assets/mark.svg` | Markenzeichen (grüne Musiknoten), themen-unabhängig; wird auch als Favicon der Anwendung eingebunden |
| `preview/*.html` | 17 HTML-Previews je Token-Gruppe und Komponente |
| `ui_kits/web/` | Hi-Fi-Nachbildung des Frontends (`index.html` + `components.jsx`) |

---

## Produktkontext

MyMusic katalogisiert Platten (LPs und CDs) mit Tracks, einer **Zustandsbewertung nach [[Goldmine-Standard|zustandsbewertung]]** (Mint → Poor), Künstler, Label, Genre und Herkunftsland. Datensätze können über die [[Discogs-API|discogs-api]] angereichert werden.

Zentrale Oberflächen:

- **Dashboard** — Sammlungs-Statistiken
- **Records** — Hauptbibliothek als Cover-Raster
- **Record-Detail** (`/records/:id`) — Pressungs-Details + Tracklist
- **Option ▾** (Dropdown) — Verwaltung von Künstlern, Labels, Genres
- **Suche** (`/search?q=`) — Records-Ergebnisse, immer sichtbares Suchfeld im Header
- **Admin** (`/admin`, rollenbasiert) — Benutzerverwaltung via [[Keycloak|keycloak]]
- **Modals** — RecordForm (mit verschachteltem Discogs-Suchmodal), Löschbestätigung, Benutzerprofil

Technischer Kontext: [[Angular|angular]] + [[Tailwind CSS|tailwind-css]] im Frontend; [[.NET Minimal API|minimal-api]] + [[PostgreSQL|postgresql]] im Backend; [[Keycloak|keycloak]] für Authentifizierung.

---

## Visuelle Grundlagen

**Akzent.** Eine Markenfarbe: **Emerald `#10b981`**. Sparsam eingesetzt — aktiver Tab, Fokus-Ringe, Primäraktionen, Links, kleine Highlights. Flächen nutzen `--accent-solid` (`#059669`, emerald-600) mit weißer Schrift; Text/Links verwenden `--accent-text` (`#047857`).

**Neutrale Töne.** Kühle Grau-Skala. Light: nahezu weiße Seite (`#f6f7f8`), weiße Flächen, haarfeine Rahmen. Dark: fast schwarze Seite (`#0d1011`), abgesetzte Flächen (`#15191b`), kontrastarme Rahmen (`#262c2f`).

**Typografie.** Durchgängig **Inter**, kompakte **14px-Grundgröße**. Überschriften Semibold (600), enges Tracking. Ziffern tabellarisch (`.tnum`) für Katalognummern, Jahre und Laufzeiten.

**Layout.** 4px-Basisraster. Das Cover-Raster ist das prägende Layout: quadratisches Albumcover mit 1px-Rahmen und Format-Pille.

**Rahmen statt Flächen.** Trennung entsteht durch haarfeine Rahmen und Flächen-Tönungen — keine kräftigen farbigen Füllungen oder Karten-mit-farbigem-linken-Rand.

**Icons.** [Lucide](https://lucide.dev) — 2px-Strich, runde Enden. Tabs zeigen Icon + Label; Header-Buttons sind reine Labels. Keine Emojis, keine Unicode-Glyph-Icons.

**No-Gos.** Keine violetten/blauen Verläufe, keine Emojis, keine zweite Akzentfarbe, keine dekorativen Schlagschatten.

Alle Details siehe [[design-tokens]].

---

## Inhaltliche Grundlagen

- **Sprache:** UI-Texte deutsch (z.B. „Keine Daten vorhanden"); Code/Labels englisch.
- **Tonalität:** schlicht, präzise, unaufgeregt — Werkzeug für Sammler.
- **Schreibweise:** Satzschreibweise bei Buttons/Labels; Eyebrows/Overlines in GROSSBUCHSTABEN.
- **Destruktive Texte:** Lösch-Dialoge nennen das Objekt und die Unwiderruflichkeit.
- **Domänen-Vokabular:** Platte (Record), Pressung, Goldmine-Zustand (M/NM/VG+/VG/G+/G/P), Label, Katalognummer, Discogs.

---

## Verwendung

1. `colors_and_type.css` einbinden, dann `components.css`.
2. Inter (Google Fonts oder self-hosted woff2) und Lucide laden.
3. Standard-Theme = Light; Dark-Mode via `data-theme="dark"` am `<html>` oder OS-Präferenz (`prefers-color-scheme`).
4. Komponieren mit den Klassen `.btn`, `.input`, `.card`, `.badge`, `.grade`, `.tab`, `.modal` — **oder** utility-first mit Tailwind (siehe [[tailwind-integration]]).
5. `mark.svg` zusätzlich als Favicon einbinden (Browser-Tab-Icon) — nicht nur inline im Header.

---

## Verwandte Seiten

- [[design-tokens]]
- [[komponenten-klassen]]
- [[tailwind-integration]]
- [[ui-kit]]
- [[ui-ux-konzept]]
- [[navigation-konzept]]
- [[tailwind-css]]
- [[zustandsbewertung]]
- [[suche]]
