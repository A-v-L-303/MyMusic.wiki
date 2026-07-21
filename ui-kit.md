# UI-Kit

**Zusammenfassung**: Hi-Fi-Nachbildung des MyMusic-Frontends als interaktive HTML/React-Demo — zeigt alle Komponenten in echten Produktoberflächen, kein isoliertes Storybook.
**Quellen**: `raw/design_system/ui_kits/web/README.md`
**Zuletzt aktualisiert**: 2026-05-30

---

## Zweck

Das UI-Kit unter `raw/design_system/ui_kits/web/` ist eine vollständige, browseröffenbare Nachbildung des MyMusic-Frontends. Es demonstriert, wie die [Komponenten-Klassen](komponenten-klassen) in echten Produktoberflächen zusammenspielen — kein Storybook mit isolierten Komponenten, sondern das reale Interface mit Mock-Daten.

---

## Öffnen

`index.html` direkt im Browser öffnen. Es lädt React + Babel + Inter + das Design System CSS (keine Build-Pipeline notwendig).

---

## Enthaltene Oberflächen

| Oberfläche | Beschreibung |
|---|---|
| **App Bar** | Markenzeichen, immer sichtbares Suchfeld, Label-only-Buttons (Admin / Benutzername / Logout), Light/Dark-Toggle (gespeichert in `localStorage`) |
| **Tab Bar** | Dashboard · Records · Option ▾ (Dropdown: Artists / Labels / Genres) |
| **Records-Raster** | Cover-Art-Karten mit Format-Pille + Goldmine-Grade; Format-Segmentfilter; Live-Suche; Text-only Empty State |
| **Record-Detail-Modal** | Pressungs-Details + Tracklist; Edit / Delete-Aktionen |
| **RecordForm-Modal** | Formular mit verschachteltem Discogs-Suchmodal (z-gestapelt) — Ergebnis auswählen schließt Discogs-Modal, Formular bleibt offen |
| **Lösch-Bestätigung** | Danger-Styling, expliziter Unwiderruflichkeits-Text (deutsch) |

---

## Dateien

| Datei | Inhalt |
|---|---|
| `components.jsx` | Exportiert `Icon`, `Btn`, `Grade`, `Badge`, `AppBar`, `Tabs`, `Cover`, `RecordCard`, `Modal` nach `window` |
| `index.html` | App-Shell, Mock-Daten, View- und Modal-Orchestrierung |

---

## Hinweise

- Cover sind **Platzhalter** (tonale Fläche + dezenter Vinyl-Glyph) — echte Cover kommen aus der Sammlung / Discogs.
- Icons sind inline Lucide-Pfade.
- Standard-Theme im UI-Kit: **Dark**; per Toggle auf Light wechselbar.
- Beispieldaten (Albumtitel, Künstler, Labels) sind illustrative Platzhalter, keine echten Katalogdaten.

---

## Design-Prototyp

### Records-Übersicht

![Records-Übersicht](photo_2026-05-30_17-48-03.jpg)

### Record-Detail-Modal

![Record-Detail-Modal](photo_2026-05-30_17-48-03-2.jpg)

---

## Verwandte Seiten

- [[design-system-überblick]]
- [[komponenten-klassen]]
- [[navigation-konzept]]
- [[ui-ux-konzept]]
