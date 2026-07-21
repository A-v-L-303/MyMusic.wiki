# Record Track

**Zusammenfassung**: Entität für einzelne Tracks eines Records. Erlaubt trackgenaue Zuordnung von Artist und Genre.
**Quellen**: ER-Modell MyMusic.png, features.md
**Zuletzt aktualisiert**: 2026-05-18

---

## Beschreibung

Ein Record Track repräsentiert einen einzelnen Titel auf einem [[record]]. Die Entität ermöglicht es, auf Track-Ebene einen eigenen Artist und ein Genre zu hinterlegen.

## Attribute

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| record_id | Fremdschlüssel auf [[record]] |
| artist_id | Fremdschlüssel auf [[artist]] (Track-Artist) |
| genre_id | Fremdschlüssel auf [[genre]] |
| track_name | Name des Titels |
| record_side | Seite von Record (z.B. A, B) |
| track_number | Position des Tracks auf der Seite |
| information | Freitextfeld für weitere Angaben |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Beziehungen

- n:1 zu [[record]] — ein Track gehört zu genau einem Record
- n:1 zu [[artist]] — ein Track hat einen Artist (kann vom Record-Hauptartist abweichen)
- n:1 zu [[genre]] — ein Track hat ein Genre

## UI-Anforderungen

Track-Verwaltung ist keine eigener Reiter, sondern eine Unteransicht der Record-Detailansicht. Funktionen: hinzufügen, bearbeiten, entfernen. (Quelle: features.md)

## Hinweis: Doppelte Artist-Referenz

`artist_id` erscheint sowohl auf `record` als auch auf `record_track`. `record.artist_id` ist optional (nullable) — bei Compilations ohne einzelnen Hauptkünstler bleibt das Feld leer. `record_track.artist_id` ist Pflicht (NOT NULL) — jeder Track hat immer einen Artist. Beide Referenzen sind unabhängig voneinander.

## Verwandte Seiten

- [[record]]
- [[artist]]
- [[genre]]
- [[er-modell]]
- [[domain-driven-design]]
