# Feature-Roadmap / MVP-Definition

**Zusammenfassung**: Mindestumfang für die erste lauffähige Version (MVP) und Phaseneinteilung aller Features aus [[ziele]].
**Quellen**: ziele.md, Klärung 2026-08-23, Klärung mit dem Projektinhaber am 2026-08-24
**Zuletzt aktualisiert**: 2026-08-24

---

## MVP-Kriterium

Ein MVP gilt als erreicht, wenn folgendes Szenario vollständig durchgespielt werden kann:

> Ein Benutzer kann sich anmelden, einen Record mit Tracks anlegen (wahlweise durch Discogs-Metadaten vorausgefüllt), die Sammlung durchsuchen, filtern und sortieren, den physischen Zustand eines Tonträgers bewerten sowie Einträge bearbeiten und löschen.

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
- Tabellenansicht mit Paginierung
- Filterung nach Name
- Sortierung nach Name

(Paginierung und Sortierung ergänzt am 2026-07-29 zur Auflösung eines Widerspruchs
zu [[api-endpunkte]], siehe [[user-stories-genre]])

### Authentifizierung

- Anmeldung über [[keycloak]] (Authorization Code + PKCE)
- Mandantentrennung: jeder Benutzer sieht nur seine eigenen Daten

### Dashboard / Statistik

- Anzahl Records je Format, Top Artists (max. 10), Top Labels (max. 10), Verteilung nach Erscheinungsjahr

### Volltext-Suche

- Globale Suche liefert ausschließlich Records; Suchkriterien: Record-Titel, Artist, Label, Genre, Land (ILIKE, siehe [[suche]])

### Discogs-API-Integration

- Metadaten-Suche beim Anlegen eines Records; Treffer als Vorausfüllung, manuell editierbar

Siehe [[discogs-api]] für Details.

### Zustandsbewertung

- Physischer Zustand eines Tonträgers (Mint, VG+, VG); erfordert Erweiterung des Datenmodells

---

## Verwandte Seiten

- [[ziele]]
- [[projektziel]]
- [[api-endpunkte]]
- [[nicht-funktionale-anforderungen]]
- [[keycloak]]
- [[sicherheitskonzept]]
- [[discogs-api]]
- [[planungsschritte]]
