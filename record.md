# Record

**Zusammenfassung**: Zentrale Domain-Entität von MyMusic. Repräsentiert einen Tonträger (Schallplatte, CD etc.) aus der privaten Sammlung. Wird im Reiter Record als Card angezeigt.
**Quellen**: Projektziel.md, Ziele festlegen.md, ER-Modell MyMusic.png, feature-roadmap.md
**Zuletzt aktualisiert**: 2026-05-23

---

## Beschreibung

Ein Record ist eine Schallplatte oder eine CD aus der privaten Sammlung (Quelle: Projektziel.md).

## Operationen

Im Reiter Record sind möglich (Quelle: Ziele festlegen.md):

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Records in einer Card
- Filterung nach Name, Artist, Label, Erscheinungsjahr und Land

## Attribute

Aus dem ER-Modell (Quelle: ER-Modell MyMusic.png):

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| label_id | Fremdschlüssel auf [[label]] |
| artist_id | Fremdschlüssel auf [[artist]] (Hauptkünstler, nullable) |
| album_cover | Cover-Bild des Albums |
| format | Album, CD, MaxiSingle, usw. |
| album_name | Name des Albums |
| release_year | Erscheinungsjahr |
| condition | Physischer Zustand des Tonträgers (Mint, NM, VG+, VG, G+, G, P); NOT NULL, Default VG |
| information | Freitextfeld für weitere Angaben |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Beziehungen

- n:1 zu [[artist]] — Record kann einen Hauptkünstler haben (optional, nullable — z.B. kein Hauptkünstler bei Compilations)
- n:1 zu [[label]] — ein Record gehört einem Label
- 1:n zu [[record-track]] — ein Record hat mehrere Tracks

## Verwandte Seiten

- [[artist]]
- [[label]]
- [[record-track]]
- [[zustandsbewertung]]
- [[er-modell]]
- [[ziele]]
- [[projektziel]]
- [[domain-driven-design]]
