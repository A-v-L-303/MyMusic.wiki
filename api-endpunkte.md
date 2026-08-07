# API-Endpunkte

**Zusammenfassung**: Planungsübersicht aller REST-Endpunkte der MyMusic-Anwendung mit HTTP-Methode, Pfad und Zweck. Kein Implementierungsdetail.
**Quellen**: ziele.md, er-modell.md, Korrektur nach Block-2-Umsetzung (2026-07-29), Klärung Paginierung (2026-08-04), Klärung Record/Tracks (2026-08-07)
**Zuletzt aktualisiert**: 2026-08-07

---

## Basis-URL

```
/api
```

Ursprünglich war hier ein Versionierungspräfix `/api/v1` geplant. Die tatsächliche
Umsetzung (Block 0b: `GET /api/me`; Block 2: `/api/genres`) verwendet aber kein
Versionspräfix. Korrigiert am 2026-07-29, um Doku und Code deckungsgleich zu
halten — die Pfade in den folgenden Tabellen (`/genres`, `/records` usw.) hängen
direkt an `/api`, nicht an `/api/v1`.

---

## Records

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /records | Liste mit Filter (name, artistId, labelId, yearFrom, yearTo, countryId), wählbarer Sortierung und Paginierung |
| GET | /records/{id} | Detailansicht inkl. Track-Liste |
| POST | /records | Record anlegen |
| PUT | /records/{id} | Record bearbeiten |
| DELETE | /records/{id} | Record löschen |
| POST | /records/{id}/cover | Album-Cover hochladen (multipart/form-data, JPEG/PNG, max. 5 MB) |

**Filter** (Klärung 2026-08-07): `countryId` filtert über die Beziehung
`record.label_id → label.country_id` (Record hat kein eigenes Länderfeld,
siehe [[record]]); `yearFrom`/`yearTo` filtern `release_year` als Zeitraum
(nicht als Einzeljahr).

**Sortierung** (Klärung 2026-08-07): Anders als bei Genre/Label/Artist (feste
Sortierung nach Name) ist bei Records die Sortierung über die Query-Parameter
`sortBy` (`name` | `releaseYear` | `format`) und `sortDirection` (`asc` |
`desc`) wählbar. Default: `sortBy=name`, `sortDirection=asc`.

---

## Tracks (Sub-Ressource von Record)

Tracks existieren ausschließlich im Kontext eines Records. Kein eigenständiger Top-Level-Endpunkt.

| Methode | Pfad | Beschreibung |
|---|---|---|
| POST | /records/{id}/tracks | Track hinzufügen |
| PUT | /records/{id}/tracks/{trackId} | Track bearbeiten |
| DELETE | /records/{id}/tracks/{trackId} | Track löschen |

Tracks werden nicht einzeln abgerufen — sie kommen als Teil der Antwort von `GET /records/{id}`.

---

## Artists

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /artists | Liste mit Filter (name, labelId), Sortierung und Paginierung |
| GET | /artists/{id} | Einzelner Artist |
| POST | /artists | Artist anlegen |
| PUT | /artists/{id} | Artist bearbeiten |
| DELETE | /artists/{id} | Artist löschen |

---

## Labels

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /labels | Liste mit Filter (name, countryId), Sortierung und Paginierung |
| GET | /labels/{id} | Einzelnes Label |
| POST | /labels | Label anlegen |
| PUT | /labels/{id} | Label bearbeiten |
| DELETE | /labels/{id} | Label löschen |

---

## Genres

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /genres | Liste mit Filter (name) und Paginierung |
| GET | /genres/{id} | Einzelnes Genre |
| POST | /genres | Genre anlegen |
| PUT | /genres/{id} | Genre bearbeiten |
| DELETE | /genres/{id} | Genre löschen |

---

## Countries (Referenzdaten, read-only)

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /countries | Vollständige Liste — kein Filter oder Paginierung erforderlich |

Countries haben keine CRUD-Maske. Sie werden als Referenz für das Label-Formular benötigt.

---

## Dashboard

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /dashboard | Aggregierte Statistiken (Anzahl Records je Format, Artists, Labels, Genres, Top-Artists, Top-Labels, Jahresverteilung) — keine Paginierung, da aggregierte/Top-N-Daten statt einer durchblätterbaren Liste |

---

## Volltext-Suche

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /search?q=... | Suche über Records, Artists und Labels in einer kombinierten Antwort, paginiert |

---

## Discogs

Siehe [[discogs-api]] für Details zur Designentscheidung.

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /discogs/search?q=... | Discogs-Metadaten-Lookup (serverseitig proxyen — API-Token bleibt im Backend) |

---

## Paginierung

Gilt für alle paginierten Listen-Endpunkte (Records, Artists, Labels, Genres,
Suche). Geklärt am 2026-08-04, nachdem Paginierung an mehreren Stellen im
Wiki zwar erwähnt, aber nirgends technisch spezifiziert war.

**Query-Parameter**:

| Parameter | Bedeutung | Default | Maximum |
|---|---|---|---|
| `page` | Seitennummer, 1-basiert | 1 | – |
| `pageSize` | Anzahl Einträge pro Seite | 20 | 100 |

**Response-Form**: `{Entität}ListResponse` (Namensschema analog zu
`{Entität}Response`/`{Entität}EntityResponse`, siehe [[codierrichtlinien]])
mit den Feldern:

| Feld | Bedeutung |
|---|---|
| `Items` | Die Einträge der aktuellen Seite |
| `TotalCount` | Gesamtanzahl aller Treffer (über alle Seiten) |
| `Page` | Aktuelle Seitennummer |
| `PageSize` | Verwendete Seitengröße |
| `TotalPages` | Gesamtanzahl Seiten |

**Ausgeschlossen**: `GET /countries` (vollständige Referenzliste) und
`GET /dashboard` (aggregierte/Top-N-Daten) — siehe jeweilige Begründung in
den Tabellen oben.

---

## Designentscheidungen

**Track als Sub-Ressource**: Tracks haben keine eigenständige Bedeutung außerhalb eines Records. Ein `GET /tracks/{id}` wäre ohne Record-Kontext bedeutungslos.

**Cover als separater Endpunkt**: `multipart/form-data` im selben PUT-Endpunkt wie JSON-Daten zu mischen erhöht die Komplexität unnötig. Ein dedizierter Upload-Endpunkt ist sauberer.

**Discogs serverseitig proxyen**: Der API-Token für Discogs gehört nicht ins Frontend. Das Backend übersetzt und gibt nur die benötigten Felder zurück.

**Countries read-only**: Keine Verwaltungsmaske vorgesehen. Referenzdaten werden einmalig befüllt und gelten als stabil.

---

## Verwandte Seiten

- [[minimal-api]]
- [[cqrs]]
- [[ziele]]
- [[er-modell]]
- [[record]]
- [[record-track]]
- [[artist]]
- [[label]]
- [[genre]]
- [[country]]
- [[swagger]]
- [[discogs-api]]
