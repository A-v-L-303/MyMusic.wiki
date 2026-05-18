# Record Track

**Zusammenfassung**: Entität für einzelne Tracks eines Records. Erlaubt trackgenaue Zuordnung von Artist und Genre.
**Quellen**: ER-Modell MyMusic.png, features.md
**Zuletzt aktualisiert**: 2026-05-18 (4)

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
| record_side | Seite des Records (z.B. A, B) |
| track_number | Position des Tracks auf der Seite |
| information | Freitextfeld für weitere Angaben |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## UI-Anforderungen

Track-Verwaltung ist kein eigener Reiter, sondern eine Unteransicht der Record-Detailansicht. Funktionen: hinzufügen, bearbeiten, entfernen.

## Beziehungen

- n:1 zu [[record]] — ein Track gehört zu genau einem Record
- n:1 zu [[artist]] — ein Track hat einen Artist (kann vom Haupt-Artist des Records abweichen)
- n:1 zu [[genre]] — ein Track hat ein Genre

## Hinweis: Doppelte Artist-Referenz

`artist_id` erscheint sowohl auf `record` als auch auf `record_track`. `record.artist_id` ordnet das Gesamtwerk (Album, Maxi-Single usw.) einem Artist zu. `record_track.artist_id` ist die trackgenaue Zuordnung. Beide Referenzen sind unabhängig voneinander.

## Verwandte Seiten

- [[record]]
- [[artist]]
- [[genre]]
- [[er-modell]]
- [[domain-driven-design]]
