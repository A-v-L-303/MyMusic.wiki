# Komponenten-Klassen

**Zusammenfassung**: Alle CSS-Klassen des MyMusic Design Systems — Buttons, Formfelder, Karten, Badges, Grade-Badges (Goldmine), Tabs, Navigation, Modal und Zustands-Klassen.
**Quellen**: `raw/design_system/components.css`, Korrektur gegen `src/frontend/src/styles/design-system/components.css` (2026-08-14)
**Zuletzt aktualisiert**: 2026-08-14

---

## Buttons

Basis-Klasse: `.btn` — Höhe 34px, Padding 0 14px, `border-radius: --radius-md`, Transition auf Background/Border/Color/Shadow.

| Klasse | Variante | Beschreibung |
|---|---|---|
| `.btn-primary` | Primär | Grüne Füllung (`--accent-solid`), weiße Schrift |
| `.btn-secondary` | Sekundär | Weiße Füllung, Rahmen, neutraler Text |
| `.btn-ghost` | Ghost | Transparent, gedämpfter Text; Hover zeigt Hintergrund |
| `.btn-danger` | Gefährlich | Rote Füllung (`--danger-solid`), weiße Schrift |

**Größen:**

| Klasse | Höhe | Padding | Schrift |
|---|---|---|---|
| `.btn-sm` | 28px | 0 10px | 12px, `--radius-sm` |
| *(Standard)* | 34px | 0 14px | 13px |
| `.btn-lg` | 40px | 0 18px | 14px |
| `.btn-icon` | 34×34px | 0 | — |
| `.btn-icon.btn-sm` | 28×28px | 0 | — |

Icons im Button: 15×15px. Disabled-Zustand: 50% Deckkraft, `cursor: not-allowed`. Fokus: 3px grüner `--focus-ring`.

---

## Formfelder

### Basis-Felder

Klassen: `.input`, `.select`, `.textarea` — volle Breite, 34px Höhe (Textarea min. 76px), `--radius-md`, Inter 13px.

Zustände:
- Hover: stärkerer Rahmen (`--neutral-400`)
- Fokus: grüner Rahmen + 3px `--focus-ring`
- Fehler: `.is-error` — roter Rahmen, roter Fokus-Ring

### Strukturklassen für Felder

| Klasse | Beschreibung |
|---|---|
| `.field` | Flex-Column-Wrapper mit 6px Gap |
| `.label` | 12px, Medium, `--fg-muted`; `.req` für Pflichtfeld-Stern (rot) |
| `.hint` | 12px, `--fg-subtle`; `.hint.is-error` für Fehlermeldung |

### Suchfeld

`.search` — relativer Container mit führendem Icon (16px, absolut positioniert links). Input bekommt `padding-left: 32px`.

### Checkbox

`.checkbox` — Flex-Inline mit 8px Gap. Accent-Color: `--accent-solid`.

---

## Karten

### Einfache Karte

`.card` — Weißer Hintergrund, `--border`-Rahmen, `--radius-lg` (10px), `--shadow-xs`.
`.card-pad` — Fügt `--space-5` Innenabstand hinzu.

### Record-Karte (Cover-Karte)

`.record-card` — Haupt-Darstellungsform der Sammlung. Hover: `-2px translateY`, `--shadow-md`, stärkerer Rahmen.

| Klasse | Beschreibung |
|---|---|
| `.record-cover` | Quadratisches Cover (aspect-ratio 1:1), `--bg-inset` als Placeholder |
| `.record-cover img` | Füllt Cover vollständig (object-fit: cover) |
| `.record-cover .fmt` | Format-Pille (LP/CD) oben rechts: 11px, GROSS, semi-transparenter dunkler Hintergrund, Blur |
| `.record-meta` | Padding 10px 12px 12px, Flex-Column, 3px Gap |
| `.record-title` | 13px, Semibold, abgeschnitten mit Ellipsis |
| `.record-artist` | 12px, `--fg-muted`, abgeschnitten |
| `.record-sub` | 11px, `--fg-subtle`; Jahr, Label, Katalognummer |

### Stat-Karte (Dashboard)

`.stat-card` — Padding 16px 18px, Flex-Column.

| Klasse | Beschreibung |
|---|---|
| `.stat-value` | 30px, Bold, enges Tracking — für Sammlungs-Zähler |
| `.stat-label` | 12px, `--fg-muted` — Bezeichnung der Kennzahl |

---

## Badges

Basis-Klasse: `.badge` — 20px Höhe, 0 8px Padding, 11px Schrift, Semibold, `--radius-full`.

| Klasse | Verwendung |
|---|---|
| `.badge-neutral` | Standard-Badge (grauer Hintergrund) |
| `.badge-accent` | Grüne Akzent-Hervorhebung |
| `.badge-success` | Erfolg/aktiv |
| `.badge-warning` | Warnung |
| `.badge-danger` | Fehler/Problem |
| `.badge-info` | Information |

`.badge .dot` — 6px runder Punkt als optionaler Indikator vor dem Label-Text.

---

## Grade-Badges (Goldmine-Zustandsbewertung)

Basis-Klasse: `.grade` — 20px Höhe, `--radius-sm`, 11px, Bold, 700 Gewicht.

Alle Stufen laut [[Goldmine-Standard|zustandsbewertung]]:

| Klasse | Stufe | Light: Farbe | Semantik |
|---|---|---|---|
| `.grade-m` | Mint | Grün (`#green-50` / `#green-800`) | Beste Bewertung |
| `.grade-nm` | Near Mint | Grün (`#ecfdf5` / `#047857`) | |
| `.grade-vgp` | Very Good Plus | Grün (`#f0fdf4` / `#15803d`) | |
| `.grade-vg` | Very Good | Amber (`#fffbeb` / `#b45309`) | |
| `.grade-f` | Good Plus | Rot (`#fef2f2` / `#b91c1c`) | |
| `.grade-g` | Good | Amber-Orange (`#fff7ed` / `#c2410c`) | |
| `.grade-p` | Poor | Dunkelrot (`#fef2f2` / `#991b1b`) | Schlechteste Bewertung |

Im Dark-Mode: M/NM/VG+ → Grün-Töne; VG/G → Amber-Töne; G+/P → Rot-Töne (jeweils mit niedrigen rgba-Werten für Hintergrund).

> Zustandsbewertungen tragen **immer den Buchstabencode** (M/NM/…), nie nur Farbe — Barrierefreiheits-Regel.

---

## Tabs

`.tabs` — Flex-Row mit 2px Gap, Border-Bottom (`--border`).

`.tab` — 40px Höhe, 0 14px Padding, 13px Medium. Zeigt Icon (16px) + Label.

| Zustand | Klasse | Aussehen |
|---|---|---|
| Standard | — | `--fg-muted`, kein Hintergrund |
| Hover | `:hover` | `--fg`, `--bg-hover` |
| Aktiv | `.is-active` | `--accent-text`; 2px grüner Unterstrich (`::after`) |

---

## Navigation (App Bar)

`.appbar` — 56px Höhe, Flex-Row, `--space-5` Padding, weißer Hintergrund mit Border-Bottom.

`.brand` — Logo + Wortmarke nebeneinander.
- `.brand .mark` — 22×22px Markenzeichen-SVG
- `.brand span` — Wortmarke „MyMusic", Bold, 16px

Laut [[navigation-konzept]]: Header-Buttons (Admin, Benutzername, Logout) sind **reine Labels** ohne Icon.

**Breite (Geklärt am 2026-08-13):** Der `.appbar`-Hintergrund bleibt randlos über die volle Fensterbreite. Der Inhalt der Appbar (Brand, Navigation, Suchfeld, rechte Button-Gruppe) sitzt zusätzlich in einem `max-width: 1080px`, zentrierten Container — dieselbe Breite wie `.page` (siehe [[ui-ux-konzept]]). Das Referenz-CSS in `raw/design_system/components.css` definiert `.appbar` bisher ohne diese Breitenbegrenzung; die Datei bleibt unverändert, die Begrenzung ist eine dokumentierte Abweichung vom Hi-Fi-Kit.

---

## Modal

`.scrim` — Vollflächen-Overlay (fixed inset-0), `rgba(8,12,14,.55)`, `backdrop-filter: blur(2px)`, z-index 50. Zentriert das Modal.

`.modal` — max. 460px Breite, `--bg-surface`, `--border`-Rahmen, `--radius-xl` (14px), `--shadow-lg`.

| Klasse | Beschreibung |
|---|---|
| `.modal-head` | Padding `--space-5` oben; Flex zwischen Titel und Schließen-Button |
| `.modal-body` | Padding `--space-3` seitlich `--space-5`; 13px, `--fg-muted` |
| `.modal-foot` | Flex-End, `--space-2` Gap; `--bg-surface-2` Hintergrund, Border-Top; Buttons rechtsbündig |
| `.modal-danger-icon` | 36×36px, `--radius-md`, `--danger-bg`/`--danger-fg` — für Lösch-Dialoge |

Lösch-Dialoge nennen explizit das Objekt und die Unwiderruflichkeit (laut [[ui-ux-konzept]]).

---

## Zustands-Klassen

### Empty State

`.empty` — Zentriert, `--space-12` vertikales Padding, 13px, `--fg-subtle`. **Reiner Text** — keine Illustration, kein Icon (laut Produktkonzept).

### Spinner

`.spinner` — 22×22px, `border-radius: 50%`, dünner Kreisrahmen mit grüner `border-top-color`; `animation: spin 0.7s linear infinite`. Zeigt Lade-Vorgang an.

### Skeleton

`.skeleton` — Shimmer-Animation: Gradient von `--bg-inset` → `--bg-hover` → `--bg-inset`, 400% Breite, 1.4s ease infinite. Karten erscheinen erst wenn Daten vorliegen.

---

## Verwandte Seiten

- [[design-system-überblick]]
- [[design-tokens]]
- [[tailwind-integration]]
- [[zustandsbewertung]]
- [[ui-ux-konzept]]
- [[navigation-konzept]]
- [[ui-kit]]
