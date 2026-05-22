# Feature-Roadmap / MVP-Definition

**Zusammenfassung**: Mindestumfang für die erste lauffähige Version (MVP) und Phaseneinteilung aller Features aus [[ziele]].
**Quellen**: ziele.md
**Zuletzt aktualisiert**: 2026-05-21

---

## MVP-Kriterium

Ein MVP gilt als erreicht, wenn folgendes Szenario vollständig durchgespielt werden kann:

> Ein Benutzer kann sich anmelden, einen Record mit Tracks anlegen, die Sammlung durchsuchen, filtern und sortieren sowie Einträge bearbeiten und löschen.

Alle Features, die für dieses Szenario notwendig sind, gehören zum MVP.

---

## Phase 1 — MVP

Mindestumfang für eine erste lauffähige Version.

### Records

- CRUD (Erstellen, Lesen, Bearbeiten, Löschen)
- Album-Cover hochladen und Vorschau anzeigen
- Card-Ansicht mit Paginierung
- Filterung nach Name, Artist, Label, Erscheinungsjahr, Land
- Sortierung nach Name, Erscheinungsjahr, Format
- Record-Detailansicht mit Track-Liste

### Tracks

- CRUD in der Record-Detailansicht (Unteransicht, kein eigener Reiter)

### Artists

- CRUD
- Tabellenansicht mit Paginierung
- Filterung nach Name und Label
- Sortierung nach Name

### Labels

- CRUD
- Tabellenansicht mit Paginierung
- Filterung nach Name und Land
- Sortierung nach Name

### Genres

- CRUD
- Tabellenansicht
- Filterung nach Name

### Authentifizierung

- Anmeldung über [[keycloak]] (Authorization Code + PKCE)
- Mandantentrennung: jeder Benutzer sieht nur seine eigenen Daten

---

## Phase 2 — Erweiterung

Features die nützlich sind, aber für den Kernbetrieb nicht zwingend notwendig.

- **Dashboard / Statistik**: Anzahl Records je Format, Top Artists, Top Labels, Verteilung nach Erscheinungsjahr
- **Volltext-Suche**: Globale Suche über Records, Artists, Labels in einer kombinierten Ansicht
- **CSV-Export**: Export der gesamten Sammlung als CSV-Datei (kein Import)

---

## Phase 3 — Optional

Nice-to-have, kein definierter Zeitpunkt.

- **Discogs-API-Integration**: Metadaten-Suche beim Anlegen eines Records; Treffer als Vorausfüllung, manuell editierbar
- **Zustandsbewertung**: Physischer Zustand eines Tonträgers (Mint, VG+, VG); erfordert Erweiterung des Datenmodells

---

## Verwandte Seiten

- [[ziele]]
- [[projektziel]]
- [[api-endpunkte]]
- [[nicht-funktionale-anforderungen]]
- 