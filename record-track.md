# Record Track

**Zusammenfassung**: Entität für einzelne Tracks eines Records. Erlaubt trackgenaue Zuordnung von Artist und Genre.
**Quellen**: ER-Modell MyMusic.png, features.md, Klärung Record/Tracks (2026-08-07)
**Zuletzt aktualisiert**: 2026-08-07

---

## Beschreibung

Ein Record Track repräsentiert einen einzelnen Titel auf einem [[record]]. Die Entität ermöglicht es, auf Track-Ebene einen eigenen Artist und ein Genre zu hinterlegen.

## Attribute

Namens- und Wertregeln ergänzt nach Klärung 2026-08-07:

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| record_id | Fremdschlüssel auf [[record]] |
| artist_id | Fremdschlüssel auf [[artist]] (Track-Artist) — muss ein Artist des angemeldeten Benutzers sein |
| genre_id | Fremdschlüssel auf [[genre]] — muss ein Genre des angemeldeten Benutzers sein |
| track_name | Name des Titels. Pflichtfeld, 1 bis 150 Zeichen. Gleiches Zeichenset wie `album_name` bei [[record]] (Buchstaben inkl. Umlaute, Zahlen, Leerzeichen, `-`, `&`, `'`, `.`, `/`, `()`) |
| record_side | Seite des Records (z.B. A, B, 1, 2). Pflichtfeld, 1 bis 3 Zeichen, nur Buchstaben oder Ziffern, keine Sonderzeichen. Default `0` (keine Seite, z.B. CD) |
| track_number | Position des Tracks auf der Seite. Zusammen mit `record_id` und `record_side` eindeutig (siehe [[tabellenschema]]) |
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

## Geklärt am 2026-08-07

Bei der Vorbereitung der User Stories (siehe [[user-stories-record]]) fielen
dieselben Lücken wie bei [[record]] auf: Zeichensatz/Länge von `track_name`,
das Format von `record_side` und die Eindeutigkeit von `track_number` waren
nicht dokumentiert. Mit dem Projektinhaber geklärt:

- **track_name**: Gleiches Zeichenset und gleiche Regeln wie `album_name` bei
  [[record]] — inklusive Klammern `()`.
- **record_side**: Ursprünglich als `VARCHAR(20)` mit Beispielwerten „A, B, 1,
  2, ..." dokumentiert — das war deutlich zu großzügig bemessen. Jetzt: 1 bis
  3 Zeichen, ausschließlich Buchstaben oder Ziffern, keine Sonderzeichen
  (siehe [[tabellenschema]]).
- **track_number**: Muss zusammen mit `record_id` und `record_side` eindeutig
  sein — zwei Tracks dürfen nicht denselben Platz (z. B. „A1") belegen.
  `UNIQUE (record_id, record_side, track_number)`, HTTP 409 bei Verstoß.
- **Fremdreferenzen** (`artistId`, `genreId`): Wie bei [[record]] — die
  Existenzprüfung ist immer mandantengefiltert; ein Artist oder Genre eines
  anderen Benutzers wird identisch zu einer nicht existierenden Id behandelt
  (HTTP 400).

Wie bei [[record]] kein DB-seitiger `CHECK`-Constraint für Zeichensatz — die
Prüfung erfolgt in Domain und Application.

## Verwandte Seiten

- [[record]]
- [[artist]]
- [[genre]]
- [[er-modell]]
- [[domain-driven-design]]
- [[user-stories-record]]
