# Design Tokens

**Zusammenfassung**: Alle Foundation-Tokens des MyMusic Design Systems — Farb-Skalen, semantische Farben für Light- und Dark-Mode, Typografie, Abstände, Radien, Elevation und Motion.
**Quellen**: `raw/design_system/colors_and_type.css`
**Zuletzt aktualisiert**: 2026-05-30

---

## Farbskalen (Primitives)

### Grün-Skala (Emerald — Akzentfarbe)

| Token | Wert |
|---|---|
| `--green-50` | `#ecfdf5` |
| `--green-100` | `#d1fae5` |
| `--green-200` | `#a7f3d0` |
| `--green-300` | `#6ee7b7` |
| `--green-400` | `#34d399` |
| `--green-500` | `#10b981` ← Marken-Akzent |
| `--green-600` | `#059669` |
| `--green-700` | `#047857` |
| `--green-800` | `#065f46` |
| `--green-900` | `#064e3b` |
| `--green-950` | `#022c22` |

### Neutral-Skala (kühles Grau)

| Token | Wert |
|---|---|
| `--neutral-0` | `#ffffff` |
| `--neutral-50` | `#f6f7f8` |
| `--neutral-100` | `#eceef0` |
| `--neutral-200` | `#e1e4e6` |
| `--neutral-300` | `#cdd2d5` |
| `--neutral-400` | `#9aa2a7` |
| `--neutral-500` | `#6b7479` |
| `--neutral-600` | `#515a5f` |
| `--neutral-700` | `#3c4347` |
| `--neutral-800` | `#272c2f` |
| `--neutral-900` | `#181c1e` |
| `--neutral-950` | `#0d1011` |

### Status-Farben

| Token | Wert | Verwendung |
|---|---|---|
| `--red-500` | `#ef4444` | Danger |
| `--red-600` | `#dc2626` | Danger Solid |
| `--red-700` | `#b91c1c` | Danger Hover |
| `--amber-500` | `#f59e0b` | Warning |
| `--amber-600` | `#d97706` | Warning Text |
| `--blue-500` | `#3b82f6` | Info |
| `--blue-600` | `#2563eb` | Info Text |

---

## Semantische Tokens — Light-Mode (Standard)

### Hintergründe

| Token | Wert | Verwendung |
|---|---|---|
| `--bg-page` | `--neutral-50` | Seitenhintergrund |
| `--bg-surface` | `--neutral-0` | Karten, Panels |
| `--bg-surface-2` | `--neutral-50` | Modal-Footer, sekundäre Flächen |
| `--bg-inset` | `--neutral-100` | Eingebettete Bereiche, Cover-Placeholder |
| `--bg-hover` | `--neutral-100` | Hover-Zustand |
| `--bg-active` | `--neutral-200` | Gedrückter Zustand |

### Rahmen

| Token | Wert | Verwendung |
|---|---|---|
| `--border` | `#e3e6e8` | Standard-Rahmen (haarfein) |
| `--border-strong` | `#d2d6d9` | Input-Rahmen |
| `--border-focus` | `--green-500` | Fokus-Rahmen |

### Text

| Token | Wert | Verwendung |
|---|---|---|
| `--fg` | `#14181a` | Haupttext |
| `--fg-muted` | `#5b6469` | Sekundärtext, Labels |
| `--fg-subtle` | `#8a9298` | Hinweistext, Placeholder |
| `--fg-on-accent` | `#ffffff` | Text auf Akzentfläche |

### Akzent

| Token | Wert | Verwendung |
|---|---|---|
| `--accent` | `--green-500` | Fokus-Ringe, aktiver Tab-Marker |
| `--accent-solid` | `--green-600` | Primär-Button Füllung |
| `--accent-solid-hover` | `--green-700` | Primär-Button Hover |
| `--accent-text` | `--green-700` | Links, Akzent-Text auf heller Fläche |
| `--accent-subtle-bg` | `--green-50` | Subtile Akzentfläche |
| `--accent-subtle-fg` | `--green-800` | Text auf subtiler Akzentfläche |
| `--accent-subtle-bd` | `--green-200` | Rahmen subtiler Akzentfläche |
| `--focus-ring` | `green-500` @ 35% Deckkraft | 3px Fokus-Schatten |

### Status-Tokens

| Kategorie | `*-fg` | `*-bg` | `*-bd` |
|---|---|---|---|
| Success | `--green-700` | `--green-50` | `--green-200` |
| Warning | `--amber-600` | `#fffbeb` | `#fde68a` |
| Danger | `--red-600` | `#fef2f2` | `#fecaca` |
| Info | `--blue-600` | `#eff6ff` | `#bfdbfe` |

---

## Semantische Tokens — Dark-Mode

Aktiviert via `[data-theme="dark"]` am `<html>`-Element oder automatisch via `prefers-color-scheme: dark`.

### Hintergründe (Dark)

| Token | Wert |
|---|---|
| `--bg-page` | `#0d1011` |
| `--bg-surface` | `#15191b` |
| `--bg-surface-2` | `#1a1f21` |
| `--bg-inset` | `#1f2528` |
| `--bg-hover` | `#20262a` |
| `--bg-active` | `#2a3236` |

### Rahmen (Dark)

| Token | Wert |
|---|---|
| `--border` | `#262c2f` |
| `--border-strong` | `#353c40` |

### Text (Dark)

| Token | Wert |
|---|---|
| `--fg` | `#e9edee` |
| `--fg-muted` | `#9aa3a6` |
| `--fg-subtle` | `#6b7479` |
| `--fg-on-accent` | `#022c22` |

### Akzent (Dark)

| Token | Wert |
|---|---|
| `--accent-solid` | `--green-500` (heller als Light) |
| `--accent-solid-hover` | `--green-400` |
| `--accent-text` | `--green-400` |
| `--accent-subtle-bg` | `rgba(16,185,129,.12)` |
| `--accent-subtle-fg` | `--green-300` |

Im Dark-Mode trennen **Rahmen** die Ebenen; Schatten werden tiefer.

---

## Typografie

### Fonts

| Token | Wert |
|---|---|
| `--font-sans` | Inter, system-ui, -apple-system, Segoe UI, Roboto |
| `--font-mono` | JetBrains Mono, ui-monospace, SF Mono, Menlo |

### Schriftgrößen

| Token | Wert | Einsatz |
|---|---|---|
| `--text-2xs` | 11px | Eyebrow/Overline-Labels |
| `--text-xs` | 12px | Sekundäre Hinweise, kleine Badges |
| `--text-sm` | 13px | Body-Text in Komponenten |
| `--text-base` | **14px** | Haupt-Body-Größe |
| `--text-md` | 16px | Wortmarke, H4 |
| `--text-lg` | 18px | H3 |
| `--text-xl` | 20px | H2 |
| `--text-2xl` | 24px | H1 / Seitentitel |
| `--text-3xl` | 30px | Statistik-Zahlen (stat-card) |

### Zeilenabstand, Gewicht, Tracking

| Token | Wert |
|---|---|
| `--leading-tight` | 1.25 |
| `--leading-snug` | 1.4 |
| `--leading-normal` | 1.55 |
| `--weight-regular` | 400 |
| `--weight-medium` | 500 |
| `--weight-semibold` | 600 |
| `--weight-bold` | 700 |
| `--tracking-tight` | -0.011em (Überschriften) |
| `--tracking-wide` | 0.02em |
| `--tracking-label` | 0.06em (Eyebrow-Labels) |

### Hilfsklassen

- `.tnum` — tabellarische Ziffernausrichtung für Katalognummern, Jahre, Laufzeiten, Zähler
- `.eyebrow` — 11px, Semibold, GROSSBUCHSTABEN, `--fg-subtle`
- `.mono` — JetBrains Mono für IDs und Laufzeiten

---

## Abstände (4px-Basisraster)

| Token | Wert |
|---|---|
| `--space-0` | 0 |
| `--space-1` | 4px |
| `--space-2` | 8px |
| `--space-3` | 12px |
| `--space-4` | 16px |
| `--space-5` | 20px |
| `--space-6` | 24px |
| `--space-8` | 32px |
| `--space-10` | 40px |
| `--space-12` | 48px |
| `--space-16` | 64px |

`--space-3/4/5` dominieren innerhalb der Komponenten.

---

## Radien

| Token | Wert | Einsatz |
|---|---|---|
| `--radius-xs` | 4px | Kleinste Elemente |
| `--radius-sm` | 6px | Kleine Badges, Tab-Ecken |
| `--radius-md` | 8px | Buttons, Inputs |
| `--radius-lg` | 10px | Karten |
| `--radius-xl` | 14px | Modals, große Flächen |
| `--radius-full` | 9999px | Badges/Pillen (voll gerundet) |

---

## Elevation (Schatten)

### Light-Mode

| Token | Einsatz |
|---|---|
| `--shadow-xs` | Ruhende Karten (kaum sichtbar) |
| `--shadow-sm` | Leicht angehobene Elemente |
| `--shadow-md` | Karten beim Hover (+2px Verschiebung) |
| `--shadow-lg` | Modals |

Im Dark-Mode sind alle Schatten tiefer (höhere `rgba(0,0,0,...)` Werte).

---

## Motion

| Token | Wert |
|---|---|
| `--ease` | `cubic-bezier(0.2, 0, 0, 1)` |
| `--dur-fast` | 120ms |
| `--dur` | 180ms |

Schnell und funktional. Kein Bouncen, keine dekorative Animation.
- Hover: Wechsel von Hintergrund/Elevation
- Karten: verschieben sich um -2px beim Hover
- Loading: dünner grüner Spinner oder Shimmer-Skeleton

---

## Verwandte Seiten

- [[design-system-überblick]]
- [[komponenten-klassen]]
- [[tailwind-integration]]
- [[zustandsbewertung]]
