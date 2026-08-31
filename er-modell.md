# ER-Modell MyMusic

**Zusammenfassung**: Quellenübersicht für das Entity-Relationship-Modell der MyMusic-Datenbank. Zeigt alle Tabellen, Felder, Primär-/Fremdschlüssel und Kardinalitäten.
**Quellen**: ER-Modell MyMusic.png, Klärung Sammlungsnummer (2026-08-31)
**Zuletzt aktualisiert**: 2026-08-31

---

## Entitäten und Felder

### record

| Feld | Typ |
|---|---|
| id | PK |
| collection_number | fortlaufende Nummer je Benutzer, beginnend bei 1 |
| label_id | FK → label |
| artist_id | FK → artist |
| album_cover | |
| format | Album, CD, MaxiSingle, usw. |
| album_name | |
| release_year | |
| condition | Mint, NM, VG+, VG, G+, G, P |
| information | |
| user_id | Keycloak-Benutzer-ID |

### record_track

| Feld         | Typ                       |
| ------------ | ------------------------- |
| id           | PK                        |
| record_id    | FK → record               |
| artist_id    | FK → artist               |
| genre_id     | FK → genre                |
| track_name   |                           |
| record_side  |                           |
| track_number |                           |
| information  |                           |
| user_id      | Keycloak-Benutzer-ID      |

### artist

| Feld | Typ |
|---|---|
| id | PK |
| artist_name | |
| user_id | Keycloak-Benutzer-ID |

### label

| Feld | Typ |
|---|---|
| id | PK |
| country_id | FK → country |
| label_name | |
| information | |
| user_id | Keycloak-Benutzer-ID |

### country

| Feld | Typ |
|---|---|
| id | PK |
| country_name | |
| country_code | |

### genre

| Feld | Typ |
|---|---|
| id | PK |
| genre | |
| user_id | Keycloak-Benutzer-ID |

---

## Beziehungen

| Von | Zu | Kardinalität |
|---|---|---|
| record | artist | n:1 |
| record | label | n:1 |
| record | record_track | 1:n |
| record_track | artist | n:1 |
| record_track | genre | n:1 |
| label | country | n:1 |

---

## Hinweise

- `artist_id` erscheint sowohl auf `record` als auch auf `record_track`. `record.artist_id` ordnet das Gesamtwerk (Album, Maxi-Single usw.) einem Artist zu. `record_track.artist_id` ist die trackgenaue Zuordnung. Mehrere Tracks können denselben Artist referenzieren (n:1).
- `user_id` ist kein Fremdschlüssel auf eine eigene User-Tabelle, sondern wird direkt aus den [[keycloak]]-Benutzerdaten übernommen. Betroffen: record, record_track, artist, label, genre.

## Verwandte Seiten

- [[record]]
- [[record-track]]
- [[artist]]
- [[label]]
- [[country]]
- [[genre]]
- [[postgresql]]
- [[entity-framework]]
