# User Stories: Record und Tracks

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für den Slice Record/Tracks (Block 6) — schließt die in [[offene-themen]] genannte Lücke ("keine strukturierten Szenarien mit messbaren Abnahmekriterien").
**Quellen**: [[ziele]], [[feature-roadmap]], [[api-endpunkte]], [[sicherheitskonzept]], [[fehler-und-ausnahmekonzept]], [[ui-ux-konzept]], [[tabellenschema]], [[unit-tests]], [[record]], [[record-track]], [[zustandsbewertung]], Klärung mit dem Projektinhaber am 2026-08-07, Klärung mit dem Projektinhaber am 2026-08-14, Klärung mit dem Projektinhaber am 2026-08-15, Klärung mit dem Projektinhaber am 2026-08-31
**Zuletzt aktualisiert**: 2026-08-31

---

## Geklärt am 2026-08-07

Bei der Erarbeitung dieser Seite fielen deutlich mehr offene Punkte auf als
bei Genre, Label und Artist — Record/Tracks ist der fachlich umfangreichste
Slice (mehr Felder, Datei-Upload, zwei Entitäten in einem Slice). Mit dem
Projektinhaber geklärt (Details siehe [[record]] und [[record-track]]):

- **Duplikate**: Zwei Records mit identischen Werten für denselben Benutzer
  sind ausdrücklich erlaubt (z. B. ein Album doppelt besessen) — kein
  `UNIQUE`-Constraint auf `record`, anders als bei Genre/Label/Artist.
- **Fremdreferenzen** (`labelId`/`artistId` bei Record, `artistId`/`genreId`
  bei Track): Die Existenzprüfung ist immer mandantengefiltert (`userId` aus
  dem `sub`-Claim) — eine Entität eines anderen Benutzers ist dabei nicht
  sichtbar und wird identisch zu einer nicht existierenden Id behandelt
  (HTTP 400, analog zur `countryId`-Prüfung bei [[label]]). Es gibt keinen
  gesonderten Fall „gehört einem anderen Benutzer" — die Mandantentrennung
  wirkt bereits auf Ebene der Existenzprüfung selbst.
- **Albumname/Trackname**: 1 bis 150 Zeichen. Zeichensatz wie bei Label/Artist
  (Buchstaben inkl. Umlaute, Zahlen, Leerzeichen, `-`, `&`, `'`, `.`, `/`),
  zusätzlich **mit Klammern `()`** — anders als bei Label/Artist, da
  Albumtitel häufig Zusätze wie „(Deluxe Edition)" enthalten.
- **Erscheinungsjahr**: 1860 bis aktuelles Jahr.
- **Album-Cover**: Optional, separater Upload nach dem Anlegen
  (`POST /records/{id}/cover`, siehe [[api-endpunkte]]). Erlaubt: JPEG oder
  PNG, maximal 5 MB.
- **record_side**: 1 bis 3 Zeichen, nur Buchstaben oder Ziffern, keine
  Sonderzeichen (ursprünglich als `VARCHAR(20)` mit Freitext geplant — das war
  zu großzügig bemessen).
- **track_number**: Muss zusammen mit `record_id` und `record_side` eindeutig
  sein (kein doppeltes „A1" auf demselben Record), HTTP 409 bei Verstoß.
- **Sortierung**: Anders als bei Genre/Label/Artist (feste Sortierung nach
  Name) ist bei Records ein wählbarer Sortierparameter vorgesehen
  (`sortBy` = `name`/`releaseYear`/`format`, `sortDirection` = `asc`/`desc`),
  Default `name`/`asc`.
- **Jahresfilter**: Als Von-Bis-Zeitraum (`yearFrom`/`yearTo`), kein
  Einzeljahr.
- **Fehlerdarstellung bei ungültigem Cover-Upload** (falsches Format, Datei
  zu groß): **Modal**, nicht Inline — Ausnahme von der allgemeinen
  400-Regel in [[fehler-und-ausnahmekonzept]], da Datei-Uploads dort nicht
  als eigene Kategorie geführt sind (siehe dortiger Nachtrag).

## Geklärt am 2026-08-15

Vor der Umsetzung von US-R8 (Block 6i) mit dem Projektinhaber geklärt, weil
die Formulierung „unabhängig vom Anlegen/Bearbeiten des Records" offenließ,
wo der Upload-Trigger in der Oberfläche sitzt:

- **Trigger-Platzierung**: Der Cover-Upload wird im `RecordForm`-Modal
  ausgelöst — sowohl beim Anlegen als auch beim Bearbeiten eines Records.
  Nicht im Record-Detail-Modal (US-R7) und nicht als eigenes Icon auf der
  Record-Card. „Unabhängig vom Anlegen/Bearbeiten" bezieht sich technisch
  auf den separaten HTTP-Aufruf (`POST /records/{id}/cover` bleibt ein
  eigener Request nach dem Speichern des Records), nicht auf die
  UI-Platzierung des Auslösers.
- **Kein Löschen**: Ein einmal gesetztes Cover kann ersetzt, aber nicht
  entfernt werden. Der Endpunkt `POST /records/{id}/cover` unterstützt nur
  Setzen/Ersetzen; ein `DELETE`-Endpunkt existiert nicht. Eine Löschfunktion
  wäre ein eigener, separat zu planender Block.
- **Fehlerfall beim Speichern**: Record-Speichern (Create/Update) und
  Cover-Upload sind unabhängige Vorgänge — schlägt der Cover-Upload fehl
  (z. B. wegen eines Race zwischen Client- und Server-Validierung), bleibt
  der bereits gespeicherte Record trotzdem bestehen; nur der Cover-Upload
  wird mit einem Fehler-Modal gemeldet.

## Geklärt am 2026-08-31

Ergänzung: Record erhält ein neues, benutzerbezogenes Feld
`collectionNumber` — eine fortlaufende, serverseitig vergebene Nummer je
Benutzer, beginnend bei 1, die dem Benutzer ermöglicht, seine physischen
Tonträger real durchsuchbar zu machen (z. B. per Aufkleber mit dieser
Nummer). Mit dem Projektinhaber geklärt (Details siehe [[record]] und ADR
0030 im Repository):

- Vergabe: `Max` der vorhandenen Nummern des Benutzers `+ 1`, nicht
  editierbar, kein Feld im Record-Formular.
- Löschverhalten: Eine durch Löschen freigewordene Nummer bleibt dauerhaft
  ungenutzt (keine Neunummerierung) — betrifft US-R1 (Anzeige) und US-R6
  (Löschen).
- Anzeige als Badge auf Card (US-R1) und in der Detailansicht (US-R7).
- Sammlungsnummer aufsteigend wird die neue Standard-Sortierung (US-R1,
  US-R3), ersetzt „Albumname aufsteigend". Alle bisherigen Sortieroptionen
  bleiben zusätzlich wählbar, `collectionNumber` wird als vierte Option
  ergänzt.
- Keine Filterung nach der Sammlungsnummer (US-R2 bleibt unverändert).

**Nicht Teil dieser Seite**: Die Löschreferenzprüfungen in
`DeleteGenreCommandHandler`, `DeleteLabelCommandHandler` und
`DeleteArtistCommandHandler` gegen `record`/`record_track` sowie der
`labelId`-Filter bei `GET /artists` sind bereits als Zielverhalten in
[[user-stories-genre]] (US-G5), [[user-stories-label]] (US-L5),
[[user-stories-artist]] (US-A5, US-A2) dokumentiert. Ihre reale Umsetzung ist
ein Pflichtpunkt von Block 6 (siehe `01 Repos/MyMusic/TASK.md`), erzeugt aber
keine neuen User Stories.

---

## Record

### US-R1 — Records auflisten

Als angemeldeter Benutzer möchte ich meine Records als Cards sehen, damit ich einen visuellen Überblick über meine Sammlung habe.

**Akzeptanzkriterien:**

- Die Liste zeigt ausschließlich Records des angemeldeten Benutzers (`userId` aus dem `sub`-Claim, siehe [[sicherheitskonzept]]).
- Die Liste ist standardmäßig nach Sammlungsnummer aufsteigend sortiert (siehe US-R3, Klärung 2026-08-31).
- Die Liste ist paginiert.
- Jede Card zeigt mindestens: Sammlungsnummer als Badge, Albumname, Hauptkünstler (falls vorhanden), Label, Erscheinungsjahr, Format und Zustand als Grade-Badge (siehe [[komponenten-klassen]]) sowie das Album-Cover, falls vorhanden.
- Sind keine Records vorhanden, erscheint statt der Cards die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Während des Ladens wird eine animierte Ladeanzeige gezeigt; die Cards werden erst nach erfolgreichem Laden gerendert (siehe [[ui-ux-konzept]]).
- Ohne gültiges Zugriffstoken wird der Benutzer auf die Login-Seite umgeleitet (HTTP 401, siehe [[fehler-und-ausnahmekonzept]]).

### US-R2 — Records filtern

Als angemeldeter Benutzer möchte ich meine Records nach Name, Artist, Label, Erscheinungszeitraum, Herkunftsland und Format filtern, damit ich einen bestimmten Record schnell finde.

**Akzeptanzkriterien:**

- Filterbar nach: Albumname (Teiltreffer), `artistId`, `labelId`, Erscheinungsjahr als Zeitraum (`yearFrom`/`yearTo`), `countryId` und `format` — einzeln oder beliebig kombiniert.
- `countryId` filtert über die Beziehung `record.label_id → label.country_id` (Record hat kein eigenes Länderfeld, siehe [[record]]).
- `format` filtert exakt auf einen der zehn `record_format`-Werte (kein Gruppieren nach Vinyl/CD), als natives Dropdown im Frontend mit Default "Alle" (Klärung 2026-08-14, siehe [[ui-ux-konzept]] und [[api-endpunkte]]). Ein nicht erkannter Format-Wert wirkt wie kein Filter, kein HTTP 400.
- Liefert der Filter keine Treffer, erscheint die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Der Filter wirkt ausschließlich auf die Records des angemeldeten Benutzers.

### US-R3 — Records sortieren

Als angemeldeter Benutzer möchte ich meine Record-Liste nach Name, Erscheinungsjahr oder Format sortieren, damit ich sie in der für mich passenden Reihenfolge sehe.

**Akzeptanzkriterien:**

- Sortierbar nach `collectionNumber`, `name`, `releaseYear` oder `format`, jeweils auf- oder absteigend (`sortBy`/`sortDirection`, siehe [[api-endpunkte]]).
- Ohne Angabe: Sortierung nach Sammlungsnummer aufsteigend (Klärung 2026-08-31).
- Sortierung wirkt zusammen mit aktiven Filtern (US-R2).

### US-R4 — Record anlegen

Als angemeldeter Benutzer möchte ich einen neuen Record anlegen, damit ich ihn meiner Sammlung hinzufügen kann.

**Akzeptanzkriterien:**

- Pflichtfelder: `labelId`, `format`, Albumname (1–150 Zeichen, erlaubtes Zeichenset: Buchstaben inkl. Umlaute, Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.`, `/`, `()`), Erscheinungsjahr (1860 bis aktuelles Jahr).
- Optional: `artistId` (Hauptkünstler), `information` (max. 255 Zeichen), Zustand (`condition`, Default `VG` wenn nicht angegeben, siehe [[zustandsbewertung]]).
- `labelId` muss ein Label des angemeldeten Benutzers referenzieren; `artistId`, falls gesetzt, muss ein Artist des angemeldeten Benutzers referenzieren. Andernfalls Inline-Fehlermeldung am jeweiligen Feld (HTTP 400, siehe [[fehler-und-ausnahmekonzept]]) — eine ungültige und eine einem anderen Benutzer gehörende Id werden dabei gleich behandelt (siehe „Geklärt am 2026-08-07").
- Fehlt ein Pflichtfeld, unter- oder überschreitet ein Textfeld die Längenvorgabe, enthält es ein nicht erlaubtes Zeichen, oder liegt das Erscheinungsjahr außerhalb des gültigen Bereichs, erscheint eine Inline-Fehlermeldung am jeweiligen Feld, kein Modal (HTTP 400).
- Records mit identischen Werten wie ein bereits vorhandener Record werden trotzdem angelegt — keine Eindeutigkeitsprüfung (siehe [[record]]).
- Der neue Record wird mit der `userId` des angemeldeten Benutzers gespeichert, nicht mit einem vom Client übermittelten Wert (siehe [[sicherheitskonzept]]).
- Nach erfolgreichem Anlegen erscheint der neue Record in der Liste des Benutzers, zunächst ohne Cover.
- Ein Album-Cover kann anschließend optional separat hochgeladen werden (siehe US-R8).

### US-R5 — Record bearbeiten

Als angemeldeter Benutzer möchte ich Angaben eines eigenen Records ändern, damit ich Tippfehler oder Aktualisierungen nachpflegen kann.

**Akzeptanzkriterien:**

- Dieselben Validierungsregeln wie beim Anlegen gelten auch beim Bearbeiten (Pflichtfelder, Längenvorgaben, erlaubtes Zeichenset, gültiger Jahresbereich, gültige und eigene `labelId`/`artistId`).
- Der Benutzer kann ausschließlich eigene Records bearbeiten.
- Ruft der Benutzer einen fremden oder nicht existierenden Record auf, erscheint ein Fehler-Modal "Record nicht gefunden" (HTTP 404, nicht 403 — die Existenz einer fremden Ressource wird nicht bestätigt, siehe [[sicherheitskonzept]]).

### US-R6 — Record löschen

Als angemeldeter Benutzer möchte ich einen eigenen Record löschen, damit nicht mehr benötigte Einträge aus meiner Sammlung verschwinden.

**Akzeptanzkriterien:**

- Vor dem Löschen erscheint ein Bestätigungs-Modal mit Sicherheitsabfrage; erst nach expliziter Bestätigung wird gelöscht (siehe [[ui-ux-konzept]]).
- Der Benutzer kann ausschließlich eigene Records löschen.
- Ruft der Benutzer einen fremden oder nicht existierenden Record auf, erscheint ein Fehler-Modal "Record nicht gefunden" (HTTP 404, siehe [[sicherheitskonzept]]).
- Mit dem Record werden auch alle zugehörigen Tracks gelöscht (`ON DELETE CASCADE`, siehe [[tabellenschema]]).
- Nach erfolgreichem Löschen verschwindet der Record aus der Liste.

### US-R7 — Record-Detailansicht

Als angemeldeter Benutzer möchte ich die Detailansicht eines Records mit seiner Track-Liste öffnen, damit ich alle Informationen zu diesem Tonträger sehe.

**Akzeptanzkriterien:**

- `GET /records/{id}` liefert den Record inklusive aller zugehörigen Tracks in einer Antwort (siehe [[api-endpunkte]]).
- Der Benutzer kann ausschließlich eigene Records öffnen; bei fremder oder nicht existierender Id erscheint ein Fehler-Modal "Record nicht gefunden" (HTTP 404).
- Die Detailseite (`/records/:id`) bietet einen expliziten Zurück-Link zur Record-Liste (keine Breadcrumbs, siehe [[ui-ux-konzept]]).

### US-R8 — Album-Cover hochladen

Als angemeldeter Benutzer möchte ich für einen eigenen Record ein Album-Cover hochladen, damit ich meine Sammlung visuell erkenne.

**Akzeptanzkriterien:**

- Upload über `POST /records/{id}/cover` (`multipart/form-data`), unabhängig vom Anlegen/Bearbeiten des Records.
- Erlaubte Formate: JPEG, PNG. Maximale Dateigröße: 5 MB.
- Der Benutzer kann ausschließlich für eigene Records ein Cover hochladen; bei fremder oder nicht existierender Id: HTTP 404.
- Nach erfolgreichem Upload erscheint das Cover in der Card-Ansicht (US-R1) und in der Detailansicht (US-R7).
- Bei ungültigem Format oder zu großer Datei erscheint ein Modal mit Fehlermeldung (siehe „Geklärt am 2026-08-07" oben und [[fehler-und-ausnahmekonzept]]).

---

## Tracks

Tracks sind keine eigenständige Ansicht, sondern eine Unteransicht der Record-Detailansicht (siehe [[record-track]]).

### US-T1 — Track hinzufügen

Als angemeldeter Benutzer möchte ich einem eigenen Record einen Track hinzufügen, damit die Tracklist vollständig ist.

**Akzeptanzkriterien:**

- Pflichtfelder: `artistId`, `genreId`, Trackname (1–150 Zeichen, gleiches Zeichenset wie Albumname), `trackNumber`.
- Optional: `recordSide` (1–3 Zeichen, nur Buchstaben oder Ziffern, Default `0`), `information` (max. 255 Zeichen).
- `artistId` und `genreId` müssen einen Artist bzw. ein Genre des angemeldeten Benutzers referenzieren; andernfalls Inline-Fehlermeldung (HTTP 400) — analog zur Referenzprüfung bei Record (siehe „Geklärt am 2026-08-07").
- Die Kombination aus `recordSide` und `trackNumber` muss innerhalb des Records eindeutig sein; bei Verstoß erscheint ein Fehler-Modal (HTTP 409, siehe [[fehler-und-ausnahmekonzept]]).
- Der Benutzer kann Tracks ausschließlich zu eigenen Records hinzufügen; bei fremdem oder nicht existierendem Record: HTTP 404.
- Nach erfolgreichem Hinzufügen erscheint der Track in der Tracklist der Detailansicht.

### US-T2 — Track bearbeiten

Als angemeldeter Benutzer möchte ich einen Track eines eigenen Records bearbeiten, damit ich Fehler korrigieren kann.

**Akzeptanzkriterien:**

- Dieselben Validierungsregeln wie beim Hinzufügen gelten auch beim Bearbeiten.
- Der Benutzer kann ausschließlich Tracks eigener Records bearbeiten; bei fremdem/nicht existierendem Record oder Track: HTTP 404.

### US-T3 — Track löschen

Als angemeldeter Benutzer möchte ich einen Track eines eigenen Records löschen, damit die Tracklist korrekt bleibt.

**Akzeptanzkriterien:**

- Vor dem Löschen erscheint ein Bestätigungs-Modal mit Sicherheitsabfrage (siehe [[ui-ux-konzept]]).
- Der Benutzer kann ausschließlich Tracks eigener Records löschen; bei fremdem/nicht existierendem Record oder Track: HTTP 404.
- Nach erfolgreichem Löschen verschwindet der Track aus der Tracklist.

---

## Verwandte Seiten

- [[record]]
- [[record-track]]
- [[zustandsbewertung]]
- [[artist]]
- [[label]]
- [[genre]]
- [[country]]
- [[ziele]]
- [[feature-roadmap]]
- [[api-endpunkte]]
- [[sicherheitskonzept]]
- [[fehler-und-ausnahmekonzept]]
- [[ui-ux-konzept]]
- [[tabellenschema]]
- [[unit-tests]]
- [[grobe-testplanung]]
- [[offene-themen]]
- [[user-stories-genre]]
- [[user-stories-label]]
- [[user-stories-artist]]
