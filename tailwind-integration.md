# Tailwind-Integration

**Zusammenfassung**: Beschreibt, wie `tailwind.config.js` die Design-System-Tokens auf Tailwind v3 Utility-Klassen mapped und wie Dark-Mode, Farben, Typografie und Schatten im Angular-Projekt konfiguriert werden.
**Quellen**: `raw/design_system/tailwind/tailwind.config.js`
**Zuletzt aktualisiert**: 2026-05-30

---

## Überblick

Die Datei `tailwind/tailwind.config.js` ist eine Brücke zwischen den CSS-Custom-Properties aus [[`colors_and_type.css`|design-tokens]] und den Tailwind-Utility-Klassen. Sie erweitert das Tailwind-Theme (`theme.extend`) — alle Standard-Tailwind-Klassen bleiben erhalten.

---

## Einbindung im Angular-Projekt

1. `colors_and_type.css` in der globalen `styles.css` importieren:
   ```css
   @import "../colors_and_type.css";
   ```
2. `tailwind.config.js` in das Angular-Projekt übernehmen; `content` zeigt auf Templates:
   ```js
   content: ["./src/**/*.{html,ts}"]
   ```
3. Tailwind CSS einbinden (via PostCSS).

---

## Dark-Mode-Konfiguration

```js
darkMode: ["selector", '[data-theme="dark"]']
```

Dark-Mode wird **nicht** via `.dark`-Klasse gesteuert (Tailwind-Standard), sondern via `data-theme="dark"` am `<html>`-Element. Dies ist konsistent mit den CSS-Custom-Properties.

Da die semantischen Tokens (z.B. `--bg-surface`) bereits theme-sensitiv sind, werden für die semantischen Utility-Klassen **keine `dark:`-Varianten** benötigt.

---

## Farb-Konfiguration

### Brand-Skala (statisch)

```
brand-50  … brand-950
```

Statische Hex-Werte der Emerald-Skala. Unterstützen Tailwind-Opazitäts-Modifier:
```html
<div class="bg-brand-500/20">…</div>
```

### Semantische Tokens (theme-sensitiv)

Alle semantischen Tokens referenzieren die CSS-Variablen und wechseln automatisch mit `[data-theme="dark"]`:

| Tailwind-Klasse | CSS-Variable | Beschreibung |
|---|---|---|
| `bg-accent` | `--accent` | Fokus-Ringe, aktive Markierungen |
| `bg-accent-solid` | `--accent-solid` | Primär-Button Füllung |
| `text-accent-text` | `--accent-text` | Links, Akzent-Text |
| `bg-accent-subtle` | `--accent-subtle-bg` | Subtile Akzentfläche |
| `text-on-accent` | `--fg-on-accent` | Text auf Akzentfläche |
| `bg-page` | `--bg-page` | Seitenhintergrund |
| `bg-surface` | `--bg-surface` | Karten, Panels |
| `bg-surface-2` | `--bg-surface-2` | Sekundäre Flächen |
| `bg-inset` | `--bg-inset` | Eingebettete Bereiche |
| `bg-hover` | `--bg-hover` | Hover-Zustände |
| `text-fg` | `--fg` | Haupttext |
| `text-fg-muted` | `--fg-muted` | Sekundärtext |
| `text-fg-subtle` | `--fg-subtle` | Hinweistext |
| `border-line` | `--border` | Standard-Rahmen |
| `border-line-strong` | `--border-strong` | Input-Rahmen |

### Status-Farben

| Präfix | Token-Gruppe |
|---|---|
| `text-success` / `bg-success-bg` / `border-success-line` | Success |
| `text-warning` / `bg-warning-bg` / `border-warning-line` | Warning |
| `text-danger` / `bg-danger-bg` / `border-danger-line` | Danger |
| `bg-danger-solid` | Danger-Solid (Buttons) |
| `text-info` / `bg-info-bg` / `border-info-line` | Info |

---

## Typografie

Font-Familie überschreibt Tailwind-Standard:

```js
fontFamily: {
  sans: ['Inter', ...],
  mono: ['JetBrains Mono', ...]
}
```

Schriftgröße überschreibt `base` auf **14px** (Tailwind-Standard: 16px):

| Klasse | Größe |
|---|---|
| `text-2xs` | 11px |
| `text-xs` | 12px |
| `text-sm` | 13px |
| `text-base` | **14px** |
| `text-md` | 16px |
| `text-lg` | 18px |
| `text-xl` | 20px |
| `text-2xl` | 24px |
| `text-3xl` | 30px |

Letter-Spacing-Erweiterungen: `tracking-tightish` (-0.011em), `tracking-label` (0.06em).

---

## Radien

`rounded` (DEFAULT) = **8px** — überschreibt Tailwind-Standard von 4px:

| Klasse | Wert |
|---|---|
| `rounded-xs` | 4px |
| `rounded-sm` | 6px |
| `rounded` / `rounded-md` | 8px |
| `rounded-lg` | 10px |
| `rounded-xl` | 14px |

---

## Schatten (Elevation)

Alle Schatten referenzieren die CSS-Variablen und vertiefen sich automatisch im Dark-Mode:

| Klasse | Variable |
|---|---|
| `shadow-xs` | `--shadow-xs` |
| `shadow-sm` | `--shadow-sm` |
| `shadow-md` | `--shadow-md` |
| `shadow-lg` | `--shadow-lg` |

---

## Ring-Farbe

```js
ringColor: { DEFAULT: "var(--accent)" }
```

`ring` und `focus:ring` nutzen automatisch die Akzentfarbe.

---

## Verwandte Seiten

- [[design-system-überblick]]
- [[design-tokens]]
- [[tailwind-css]]
- [[angular]]
