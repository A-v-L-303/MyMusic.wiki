# API-Endpunkte

**Zusammenfassung**: Planungsübersicht aller REST-Endpunkte der MyMusic-Anwendung mit HTTP-Methode, Pfad und Zweck. Kein Implementierungsdetail.
**Quellen**: ziele.md, er-modell.md
**Zuletzt aktualisiert**: 2026-05-20

---

## Basis-URL

```
/api/v1
```

Versionierungspräfix als Basis für spätere Erweiterungen.

---

## Records

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /records | Liste mit Filter (name, artistId, labelId, year, country), Sortierung und Paginierung |
| GET | /records/{id} | Detailansicht inkl. Track-Liste |
| POST | /records | Record anlegen |
| PUT | /records/{id} | Record bearbeiten |
| DELETE | /records/{id} | Record löschen |
| POST | /records/{id}/cover | Album-Cover hochladen (multipart/form-data) |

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
| GET | /dashboard | Aggregierte Statistiken (Anzahl Records je Format, Artists, Labels, Genres, Top-Artists, Top-Labels, Jahresverteilung) |

---

## Volltext-Suche

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /search?q=... | Suche über Records, Artists und Labels in einer kombinierten Antwort |

---

## Optional

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /discogs/search?q=... | Discogs-Metadaten-Lookup (serverseitig proxyen — API-Token bleibt im Backend) |
| GET | /export/csv | CSV-Export der gesamten Sammlung (Records, Artists, Labels) |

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
