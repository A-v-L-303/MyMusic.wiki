# Suche

**Zusammenfassung**: Globale Volltextsuche über das bestehende Suchfeld in der Kopfzeile — liefert ausschließlich Records, durchsucht Record-Titel, Artist, Label, Genre und Land per ILIKE, dargestellt als Card-Raster wie die normale Records-Ansicht.
**Quellen**: Klärung mit dem Projektinhaber am 2026-08-24, Klärung mit dem Projektinhaber am 2026-08-25 (Block 10)
**Zuletzt aktualisiert**: 2026-08-29

---

## Ergebnistyp

Die globale Suche liefert ausschließlich Records als Suchergebnisse — keine Artists, Labels oder Genres als eigene Treffer.

## Darstellung

Geklärt am 2026-08-25, nach kurzer Zwischenklärung am selben Tag noch einmal korrigiert: Die Suchergebnisse werden als **Card-Raster** dargestellt — identisches Muster zur normalen Records-Ansicht (`RecordCard`), nicht als Tabelle. Grund für die Korrektur: Eine Tabellendarstellung (ursprünglich analog zu den Tabellen-Slices Artist/Label/Genre geplant) hätte nur die Record-Kopfdaten gezeigt, nicht aber die Tracks — bei einem Treffer über Track-Artist oder Genre (die nur auf `record_track` existieren) wäre so nicht ersichtlich gewesen, welcher Track überhaupt zum Treffer geführt hat.

Suchergebnisse sind **voll editierbar**: Aus jeder Card heraus können die Record-Kopfdaten bearbeitet und der Record gelöscht werden (RecordForm-Modal, Lösch-Bestätigung) — identisches Verhalten zur normalen Records-Ansicht. Ein Klick auf die Card selbst (außerhalb der Icons) navigiert zur Record-Detailansicht (`/records/:id`) inklusive Tracklist — genau dort lassen sich auch die Tracks einsehen und bearbeiten, die zu einem Treffer über Track-Artist oder Genre geführt haben.

## Eingabevalidierung

Geklärt am 2026-08-25: Am Kopfzeilen-Suchfeld gilt eine Mindestlänge von 2 Zeichen sowie dasselbe Zeichenset wie bei `album_name` (siehe [[record]]): Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen sowie `- & ' . / ( )`. Bei Verstoß gegen Mindestlänge oder Zeichensatz erscheint eine Inline-Fehlermeldung am Suchfeld, es erfolgt keine Navigation zu `/search`. Die Prüfung findet ausschließlich im Frontend statt — das Backend (`GET /search?q=...`) validiert `q` nicht serverseitig (konsistent zur Regel „Queries werden im CQRS-Framework nicht validiert", siehe [[api-endpunkte]]).

Korrigiert am 2026-08-29: Die Suche löst live beim Tippen aus, sobald der Benutzer kurz pausiert (debounced) — eine Bestätigung durch die Enter-Taste ist nicht mehr nötig, funktioniert aber weiterhin zusätzlich als sofortiger Auslöser. Eine leere Sucheingabe führt beim ersten Aufruf zu keiner Aktion (kein Submit, kein Backend-Aufruf, keine Fehlermeldung); wird das Suchfeld hingegen geleert, während `/search` mit einem vorherigen Treffer angezeigt wird, verschwinden die Suchergebnisse (Navigation zu `/search` ohne `q`). Das Suchfeld übernimmt außerdem den aktuellen Suchbegriff aus der Route, wenn `/search?q=...` direkt aufgerufen, neu geladen oder per Browser-Verlauf (Zurück/Vor) erreicht wird.

## Eingabepunkt

Das bestehende Suchfeld in der Kopfzeile (siehe [[navigation-konzept]], Abschnitt „Suchfeld") — kein zusätzliches, separates Eingabefeld.

## Suchkriterien

Ein Record ist Treffer, wenn der Suchbegriff per ILIKE (Teilstring, ohne Beachtung von Groß-/Kleinschreibung) auf mindestens eines der folgenden Felder zutrifft — analog zur Admin-Benutzersuche (siehe [[user-stories-admin]] US-AD5):

| Kriterium | Datenbankpfad |
|---|---|
| Record-Titel | `record.album_name` |
| Artist (Record-Haupt-Artist) | `record.artist_id` → Artist-Name (siehe [[record]]) |
| Artist (Track-Artist) | `record_track.artist_id` → Artist-Name (siehe [[record-track]]) |
| Label | `record.label_id` → Label-Name (siehe [[record]]) |
| Genre | `record_track.genre_id` → Genre-Name — Record hat kein eigenes Genre-Feld, nur über die Tracks (siehe [[record-track]]) |
| Land | `record.label_id → label.country_id` → Land-Name — Record hat kein eigenes Länderfeld (siehe [[record]]) |

Ein Record ist bereits Treffer, wenn **eines** dieser Felder passt (keine UND-Verknüpfung über mehrere Kriterien).

## Abgrenzung zum Records-Filter

Die Records-Ansicht hat einen eigenen, unabhängigen Filter (`RecordFilterComponent`, Query-Parameter `name`/`artistId`/`labelId`/`yearFrom`/`yearTo`/`countryId`/`format` bei `GET /records`, siehe [[api-endpunkte]]) — exakte ID-/Wertfilter, ausgewählt über Dropdown/Autocomplete. Das ist ein eigenständiges Feature, unabhängig von dieser globalen Kopfzeilen-Suche (freie Texteingabe, ILIKE-Teilstringsuche über `GET /search?q=...`). Die beiden dürfen nicht verwechselt oder gegeneinander als Begründung verwendet werden.

## Paginierung

Das Suchergebnis ist paginiert, nach demselben generischen Schema wie die übrigen paginierten Listen-Endpunkte (siehe [[api-endpunkte]], Abschnitt „Paginierung").

---

## Verwandte Seiten

- [[ziele]]
- [[feature-roadmap]]
- [[api-endpunkte]]
- [[angular-projektstruktur]]
- [[navigation-konzept]]
- [[design-system-überblick]]
- [[user-stories-admin]]
- [[ui-ux-konzept]]
- [[record]]
