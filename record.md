# Record

**Zusammenfassung**: Zentrale Domain-Entität von MyMusic. Repräsentiert einen Tonträger (Schallplatte, CD etc.) aus der privaten Sammlung. Wird im Reiter Record als Card angezeigt.
**Quellen**: Projektziel.md, Ziele festlegen.md, ER-Modell MyMusic.png, feature-roadmap.md, Klärung Paginierung (2026-08-04), Klärung Record/Tracks (2026-08-07)
**Zuletzt aktualisiert**: 2026-08-07

---

## Beschreibung

Ein Record ist eine Schallplatte oder eine CD aus der privaten Sammlung (Quelle: Projektziel.md).

## Operationen

Im Reiter Record sind möglich (Quelle: Ziele festlegen.md):

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Records in einer Card
- Filterung nach Name, Artist, Label, Erscheinungsjahr (von-bis-Zeitraum) und Land
- Sortierung wählbar nach Name, Erscheinungsjahr oder Format (Default: Name aufsteigend, siehe [[api-endpunkte]])
- Paginierung der Card-Ansicht (siehe [[api-endpunkte]])

## Attribute

Aus dem ER-Modell (Quelle: ER-Modell MyMusic.png), Namens- und Wertregeln ergänzt nach Klärung 2026-08-07:

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| label_id | Fremdschlüssel auf [[label]] — muss ein Label des angemeldeten Benutzers sein |
| artist_id | Fremdschlüssel auf [[artist]] (Hauptkünstler, nullable) — falls gesetzt, muss es ein Artist des angemeldeten Benutzers sein |
| album_cover | Cover-Bild des Albums, optional. Upload separat über `POST /records/{id}/cover`: JPEG oder PNG, maximal 5 MB |
| format | Album, CD, MaxiSingle, usw. (siehe [[tabellenschema]], ENUM `record_format`) |
| album_name | Name des Albums. Pflichtfeld, 1 bis 150 Zeichen. Erlaubtes Zeichenset: Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.`, `/` und `()` |
| release_year | Erscheinungsjahr. Pflichtfeld, gültiger Bereich 1860 bis aktuelles Jahr |
| condition | Physischer Zustand des Tonträgers (Mint, NM, VG+, VG, G+, G, P); NOT NULL, Default VG (siehe [[zustandsbewertung]]) |
| information | Freitextfeld für weitere Angaben |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Beziehungen

- n:1 zu [[artist]] — Record kann einen Hauptkünstler haben (optional, nullable — z.B. kein Hauptkünstler bei Compilations)
- n:1 zu [[label]] — ein Record gehört einem Label
- 1:n zu [[record-track]] — ein Record hat mehrere Tracks

## Geklärt am 2026-08-07

Bei der Vorbereitung der User Stories (siehe [[user-stories-record]]) fielen
dieselben Lücken wie zuvor bei [[genre]], [[label]] und [[artist]] auf: Weder
Zeichensatz noch Mindestlänge des Albumnamens noch ein gültiger Wertebereich
für das Erscheinungsjahr waren dokumentiert. Zusätzlich musste geklärt werden,
wie mit Duplikaten und mit Fremdreferenzen auf Daten anderer Benutzer
umgegangen wird. Mit dem Projektinhaber geklärt:

- **Duplikate**: Anders als bei Genre, Label und Artist sind zwei Records mit
  identischen Werten (z. B. gleicher Albumname, Artist, Label) für denselben
  Benutzer ausdrücklich erlaubt — z. B. wenn ein Album doppelt besessen wird.
  Kein `UNIQUE`-Constraint auf `record` (siehe [[tabellenschema]]).
- **Albumname**: Pflichtfeld, 1 bis 150 Zeichen. Erlaubtes Zeichenset wie bei
  Label/Artist (Buchstaben inkl. Umlaute, Zahlen, Leerzeichen, `-`, `&`, `'`,
  `.`, `/`), zusätzlich **mit Klammern `()`** erlaubt — anders als bei
  Label/Artist, da Albumtitel häufig Zusätze wie „(Deluxe Edition)" enthalten.
- **Erscheinungsjahr**: Gültiger Bereich 1860 (früheste plausible
  Tonträger-Jahreszahl) bis zum aktuellen Jahr.
- **Fremdreferenzen** (`labelId`, `artistId`): Die Existenzprüfung erfolgt wie
  bei jeder anderen Abfrage grundsätzlich mandantengefiltert (`userId` aus dem
  `sub`-Claim) — ein Label oder Artist eines anderen Benutzers ist dabei nicht
  sichtbar und wird serverseitig identisch zu einer nicht existierenden Id
  behandelt (HTTP 400, analog zur `countryId`-Prüfung bei [[label]]). Es gibt
  keinen gesonderten Fall „gehört einem anderen Benutzer".
- **Album-Cover**: Optional, Upload separat über `POST /records/{id}/cover`
  (siehe [[api-endpunkte]]) nach dem Anlegen des Records. Erlaubt: JPEG oder
  PNG, maximal 5 MB.

Wie bei Genre, Label und Artist kein DB-seitiger `CHECK`-Constraint für
Zeichensatz/Wertebereich (Postgres-Regex und .NET-Unicode-Matching sind nicht
deckungsgleich) — die Prüfung erfolgt in Domain und Application.

## Verwandte Seiten

- [[artist]]
- [[label]]
- [[record-track]]
- [[zustandsbewertung]]
- [[er-modell]]
- [[ziele]]
- [[projektziel]]
- [[domain-driven-design]]
- [[user-stories-record]]
