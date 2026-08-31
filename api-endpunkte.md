# API-Endpunkte

**Zusammenfassung**: Planungsübersicht aller REST-Endpunkte der MyMusic-Anwendung mit HTTP-Methode, Pfad und Zweck. Kein Implementierungsdetail.
**Quellen**: ziele.md, er-modell.md, Korrektur nach Block-2-Umsetzung (2026-07-29), Klärung Paginierung (2026-08-04), Klärung Record/Tracks (2026-08-07), Klärung unpaginierte `/all`-Endpunkte (2026-08-14), Klärung Format-Filter (2026-08-14), Block 7c Admin-Bereich (2026-08-17), Block 7h Admin-Benutzersuche (2026-08-20), Klärung Discogs-Zweistufigkeit (2026-08-20), Klärung Dashboard-Top-N (2026-08-23), Klärung mit dem Projektinhaber am 2026-08-24, Klärung Sammlungsnummer (2026-08-31)
**Zuletzt aktualisiert**: 2026-08-31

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
| GET | /records | Liste mit Filter (name, artistId, labelId, yearFrom, yearTo, countryId, format), wählbarer Sortierung und Paginierung |
| GET | /records/{id} | Detailansicht inkl. Track-Liste |
| POST | /records | Record anlegen |
| PUT | /records/{id} | Record bearbeiten |
| DELETE | /records/{id} | Record löschen |
| POST | /records/{id}/cover | Album-Cover hochladen (multipart/form-data, JPEG/PNG, max. 5 MB) |

**Filter** (Klärung 2026-08-07): `countryId` filtert über die Beziehung
`record.label_id → label.country_id` (Record hat kein eigenes Länderfeld,
siehe [[record]]); `yearFrom`/`yearTo` filtern `release_year` als Zeitraum
(nicht als Einzeljahr).

**Format-Filter** (Klärung 2026-08-14): `format` filtert exakt auf einen der
zehn `record_format`-Werte (kein Gruppieren nach Vinyl/CD — diese Gruppierung
existiert im Datenmodell nicht). Ohne Angabe oder bei einem unbekannten Wert
wirkt kein Filter (kein HTTP 400, analog zu `sortBy`/`sortDirection` —
Queries werden im CQRS-Framework nicht validiert, siehe
[[cqrs-framework]]). Im Frontend als natives Dropdown-Filterfeld
umgesetzt, Default "Alle" (siehe [[ui-ux-konzept]]).

**Sortierung** (Klärung 2026-08-07, Default korrigiert Klärung 2026-08-31):
Anders als bei Genre/Label/Artist (feste Sortierung nach Name) ist bei
Records die Sortierung über die Query-Parameter `sortBy` (`collectionNumber`
| `name` | `releaseYear` | `format`) und `sortDirection` (`asc` | `desc`)
wählbar. Default: `sortBy=collectionNumber`, `sortDirection=asc` — die
Sammlungsnummer (siehe [[record]]) ist die neue Standard-Sortierung, löst
den bisherigen Default „Albumname aufsteigend" ab.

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
| GET | /artists/all | Vollständige, alphabetisch sortierte Liste des angemeldeten Benutzers — ohne Paginierung, für Referenz-/Auswahlzwecke (siehe Klärung unten) |
| GET | /artists/{id} | Einzelner Artist |
| POST | /artists | Artist anlegen |
| PUT | /artists/{id} | Artist bearbeiten |
| DELETE | /artists/{id} | Artist löschen |

---

## Labels

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /labels | Liste mit Filter (name, countryId), Sortierung und Paginierung |
| GET | /labels/all | Vollständige, alphabetisch sortierte Liste des angemeldeten Benutzers — ohne Paginierung, für Referenz-/Auswahlzwecke (siehe Klärung unten) |
| GET | /labels/{id} | Einzelnes Label |
| POST | /labels | Label anlegen |
| PUT | /labels/{id} | Label bearbeiten |
| DELETE | /labels/{id} | Label löschen |

---

## Genres

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /genres | Liste mit Filter (name) und Paginierung |
| GET | /genres/all | Vollständige, alphabetisch sortierte Liste des angemeldeten Benutzers — ohne Paginierung, für Referenz-/Auswahlzwecke (siehe Klärung unten) |
| GET | /genres/{id} | Einzelnes Genre |
| POST | /genres | Genre anlegen |
| PUT | /genres/{id} | Genre bearbeiten |
| DELETE | /genres/{id} | Genre löschen |

**Klärung 2026-08-14 (`/all`-Endpunkte für Artist, Label, Genre)**: Beim
Vorbereiten des Records-Frontend-Slices fiel auf, dass `GET /artists`,
`GET /labels` und `GET /genres` als Auswahlgrundlage für Dropdowns
(RecordForm, RecordTrack-Formulare) ungeeignet sind — sie sind auf
`pageSize` ≤ 100 gedeckelt (siehe Abschnitt „Paginierung" unten), Benutzer
mit mehr Einträgen würden unbemerkt unvollständige Auswahllisten sehen. Wie
bei [[country]] (`GET /countries`) gibt es daher zusätzlich einen
unpaginierten `/all`-Endpunkt je Entität. Anders als bei Country (keine
`user_id`) filtert `/all` bei Artist, Label und Genre mandantengetrennt nach
dem angemeldeten Benutzer — konsistent mit der in [[cqrs-framework]] bereits
dokumentierten Grundregel „`GetAll`-Query nimmt immer `userId`". Die
bestehenden paginierten Endpunkte bleiben unverändert und werden weiterhin
für die jeweiligen Tabellenansichten (Artists/Labels/Genres) verwendet.

**Klärung 2026-08-15 (tatsächliche Verwendung der `/all`-Endpunkte)**: Das
umgesetzte `RecordForm` (Block 6g) weicht vom oben beschriebenen Zweck ab —
Label und Artist werden dort über Autocomplete mit dem paginierten
`GET /labels`/`GET /artists` (Freitext-Suche, `getPaged`) ausgewählt, nicht
über `/labels/all`/`/artists/all`. Für das Track-Formular (Block 6j) wurde
mit dem Projektinhaber geklärt: **Genre** wird über `GET /genres/all` als
`<select>`-Dropdown gelöst (kleine, überschaubare Liste, entspricht dem
ursprünglich dokumentierten Zweck), **Artist** dagegen ebenfalls über
Autocomplete mit `GET /artists` (identisch zum bereits etablierten
Artist-Feld in `RecordForm`, da Artist-Listen groß werden können). Die
`/labels/all`- und `/artists/all`-Endpunkte bleiben damit aktuell ungenutzt.

---

## Countries (Referenzdaten, read-only)

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /countries | Vollständige Liste — kein Filter oder Paginierung erforderlich |

Countries haben keine CRUD-Maske. Sie werden als Referenz für das Label-Formular benötigt.

---

## Admin

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /admin/users | Paginierte Liste aller Keycloak-Benutzer (Benutzername, E-Mail, Rolle), nur Rolle Admin; optionaler `search`-Parameter filtert nach Benutzername/E-Mail (Teilstring) oder Benutzer-ID (exakt) |
| DELETE | /admin/users/{id} | Benutzer inkl. aller App-Daten löschen, danach der Keycloak-Account; nur Rolle Admin, Selbstlöschung gesperrt |

Die Daten stammen aus der Keycloak Admin REST API, ausschließlich über diese beiden Backend-Endpunkte abgerufen — kein Direktaufruf der Keycloak Admin REST API aus dem Frontend. Beide Endpunkte verlangen zusätzlich zur Authentifizierung die Keycloak-Realm-Rolle `Admin` (serverseitige Autorisierung über eine eigene Policy, die den `realm_access`-Claim des JWT auswertet — nicht nur die clientseitige Ausblendung des Admin-Buttons).

## Dashboard

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /dashboard | Aggregierte Statistiken (Anzahl Records je Format, Artists, Labels, Genres, Top-Artists, Top-Labels, Jahresverteilung) — keine Paginierung, da aggregierte/Top-N-Daten statt einer durchblätterbaren Liste; Top-Artists und Top-Labels jeweils max. 10 Einträge |

---

## Volltext-Suche

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /search?q=... | Suche liefert ausschließlich Records; Kriterien: Record-Titel, Artist, Label, Genre, Land per ILIKE (siehe [[suche]]); paginiert |

---

## Discogs

Siehe [[discogs-api]] für Details zur Designentscheidung.

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | /discogs/search?q=... | Discogs-Metadaten-Lookup (serverseitig proxyen — API-Token bleibt im Backend) |
| GET | /discogs/releases/{id} | Discogs-Release-Detailabruf (Cover, Tracklist, Format) für einen gewählten Suchtreffer |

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

**Ausgeschlossen**: `GET /countries` (vollständige Referenzliste),
`GET /artists/all`, `GET /labels/all`, `GET /genres/all` (vollständige,
mandantengefilterte Referenzlisten für Dropdown-/Auswahlzwecke) und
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
- [[suche]]
