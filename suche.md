# Suche

**Zusammenfassung**: Globale Volltextsuche über das bestehende Suchfeld in der Kopfzeile — liefert ausschließlich Records, durchsucht Record-Titel, Artist, Label, Genre und Land per ILIKE.
**Quellen**: features.md, Klärung mit dem Projektinhaber am 2026-08-24
**Zuletzt aktualisiert**: 2026-08-24

---

## Ergebnistyp

Die globale Suche liefert ausschließlich Records als Suchergebnisse — keine Artists, Labels oder Genres als eigene Treffer.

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
