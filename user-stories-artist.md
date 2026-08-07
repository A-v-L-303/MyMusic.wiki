# User Stories: Artist

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für den Artist-Slice — schließt die in [[offene-themen]] genannte Lücke ("keine strukturierten Szenarien mit messbaren Abnahmekriterien").
**Quellen**: [[ziele]], [[feature-roadmap]], [[api-endpunkte]], [[sicherheitskonzept]], [[fehler-und-ausnahmekonzept]], [[ui-ux-konzept]], [[tabellenschema]], [[unit-tests]], [[artist]], Klärung mit dem Projektinhaber am 2026-08-07
**Zuletzt aktualisiert**: 2026-08-07

---

## Geklärt am 2026-08-07

Bei der Erarbeitung dieser Seite fielen dieselben Lücken wie zuvor bei
[[genre]] und [[label]] auf: Weder Mindestlänge noch Zeichenset noch
Eindeutigkeit des Namens waren für `artist_name` dokumentiert. Zusätzlich
zeigte sich eine strukturelle Lücke beim laut [[api-endpunkte]] geforderten
Label-Filter. Mit dem Projektinhaber geklärt (Details siehe [[artist]]):

- **Länge**: 3 bis 120 Zeichen.
- **Erlaubtes Zeichenset**: wie bei [[label]] — Buchstaben (inkl. Umlaute),
  Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.` und `/` — ausdrücklich ohne
  Klammern.
- **Eindeutigkeit**: Der Name ist pro Benutzer eindeutig, nicht global
  (siehe [[tabellenschema]], `UNIQUE (user_id, artist_name)`).
- **Label-Filter bei `GET /artists`**: Die `artist`-Tabelle hat keine
  `label_id`-Spalte — die Beziehung zu Label besteht laut [[tabellenschema]]
  nur indirekt über `record.artist_id → record.label_id`. Da `record` erst
  mit Slice 6 entsteht, wird der Label-Filter im Artist-Slice
  zurückgestellt (siehe US-A2 unten); das Zielverhalten bleibt dokumentiert.

---

## US-A1 — Artists auflisten

Als angemeldeter Benutzer möchte ich meine Artists in einer Tabelle sehen, damit ich einen Überblick über meine angelegten Künstler habe.

**Akzeptanzkriterien:**

- Die Liste zeigt ausschließlich Artists des angemeldeten Benutzers (`userId` aus dem `sub`-Claim, siehe [[sicherheitskonzept]]).
- Die Liste ist standardmäßig nach Name sortiert.
- Die Liste ist paginiert.
- Sind keine Artists vorhanden, erscheint statt der Tabelle die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Während des Ladens wird eine animierte Ladeanzeige gezeigt; die Tabelle wird erst nach erfolgreichem Laden gerendert (siehe [[ui-ux-konzept]]).
- Ohne gültiges Zugriffstoken wird der Benutzer auf die Login-Seite umgeleitet (HTTP 401, siehe [[fehler-und-ausnahmekonzept]]).

## US-A2 — Artists nach Name filtern

Als angemeldeter Benutzer möchte ich meine Artist-Liste nach Name filtern, damit ich einen bestimmten Künstler schnell finde.

**Akzeptanzkriterien:**

- Die Filterung erfolgt über den Artist-Namen.
- Liefert der Filter keine Treffer, erscheint die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Der Filter wirkt ausschließlich auf die Artists des angemeldeten Benutzers.

**Geklärt am 2026-08-07**: Laut [[ziele]] und [[api-endpunkte]] ist zusätzlich
ein Filter "nach Label" vorgesehen. Die `artist`-Tabelle hat aber keine
`label_id`-Spalte; die Beziehung zu Label besteht nur indirekt über
`record.artist_id → record.label_id` (siehe [[tabellenschema]]), und
`record` existiert erst mit dem noch offenen Slice 6. Der Label-Filter wird
daher im Artist-Slice **nicht umgesetzt** — er ist als Pflichtpunkt in
`01 Repos/MyMusic/TASK.md` (Slice 6) nachzutragen, analog zur
Löschreferenzprüfung bei [[genre]] (US-G5) und [[label]] (US-L5). Das
Zielverhalten (kombinierbarer Filter nach Name und Label) bleibt
unverändert und ist erst mit Slice 6 vollständig erfüllt.

## US-A3 — Artist anlegen

Als angemeldeter Benutzer möchte ich einen neuen Artist anlegen, damit ich ihn später Records und Tracks zuordnen kann.

**Akzeptanzkriterien:**

- Der Name ist ein Pflichtfeld mit 3 bis 120 Zeichen (siehe [[tabellenschema]]).
- Der Name darf nur Buchstaben, Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.` und `/` enthalten.
- Fehlt der Name, unter- oder überschreitet er die Längenvorgabe, oder enthält er ein nicht erlaubtes Zeichen, erscheint eine Inline-Fehlermeldung am Namensfeld, kein Modal (HTTP 400, siehe [[fehler-und-ausnahmekonzept]]).
- Existiert für den angemeldeten Benutzer bereits ein Artist mit demselben Namen, erscheint ein Fehler-Modal mit OK-Bestätigung (HTTP 409, siehe [[fehler-und-ausnahmekonzept]]); ein anderer Benutzer kann denselben Namen verwenden.
- Nach erfolgreichem Anlegen erscheint der neue Artist in der Liste des Benutzers.
- Der neue Artist wird mit der `userId` des angemeldeten Benutzers gespeichert, nicht mit einem vom Client übermittelten Wert (siehe [[sicherheitskonzept]]).

## US-A4 — Artist bearbeiten

Als angemeldeter Benutzer möchte ich den Namen eines eigenen Artists ändern, damit ich Tippfehler oder Aktualisierungen nachpflegen kann.

**Akzeptanzkriterien:**

- Dieselben Validierungs- und Konfliktregeln wie beim Anlegen gelten auch beim Bearbeiten (Pflichtfeld, Längenvorgabe, erlaubtes Zeichenset, pro Benutzer eindeutiger Name).
- Der Benutzer kann ausschließlich eigene Artists bearbeiten.
- Ruft der Benutzer einen fremden oder nicht existierenden Artist auf, erscheint ein Fehler-Modal "Artist nicht gefunden" (HTTP 404, nicht 403 — die Existenz einer fremden Ressource wird nicht bestätigt, siehe [[sicherheitskonzept]]).

## US-A5 — Artist löschen

Als angemeldeter Benutzer möchte ich einen eigenen Artist löschen, damit nicht mehr benötigte Einträge aus meiner Sammlung verschwinden.

**Akzeptanzkriterien:**

- Der Handler prüft vor dem Löschen, ob der Artist noch von mindestens einem `record`- oder `record_track`-Eintrag referenziert wird (siehe [[tabellenschema]], `record.artist_id` und `record_track.artist_id`).
- Ist der Artist referenziert: Löschen ist nicht möglich. Es erscheint ein Fehler-Modal mit entsprechender Meldung (HTTP 409 — Konflikt, siehe [[fehler-und-ausnahmekonzept]]); es wird keine Sicherheitsabfrage angezeigt, da die Aktion ohnehin nicht ausgeführt werden kann.
- Ist der Artist nicht referenziert: Vor dem Löschen erscheint ein Bestätigungs-Modal mit Sicherheitsabfrage; erst nach expliziter Bestätigung wird gelöscht (siehe [[ui-ux-konzept]]).
- Der Benutzer kann ausschließlich eigene Artists löschen.
- Ruft der Benutzer einen fremden oder nicht existierenden Artist auf, erscheint ein Fehler-Modal "Artist nicht gefunden" (HTTP 404, siehe [[sicherheitskonzept]]).
- Nach erfolgreichem Löschen verschwindet der Artist aus der Liste.

**Geklärt am 2026-08-07**: Die Tabellen `record` und `record_track`
existieren erst mit Slice 6 (Record/Tracks) — zum Zeitpunkt der
Backend-Umsetzung von Artist kann ein Artist also noch von keinem Record
oder Track referenziert sein. Der `DeleteArtistCommandHandler` löscht daher
im Artist-Slice ohne Referenzprüfung; die reale Prüfung wird analog zu
[[genre]] (siehe [[user-stories-genre]], US-G5) und [[label]] (siehe
[[user-stories-label]], US-L5) als Pflichtpunkt in
`01 Repos/MyMusic/TASK.md` (Slice 6) nachzutragen sein. Das hier
beschriebene Zielverhalten (Prüfung vor dem Löschen) bleibt unverändert und
ist erst mit Slice 6 vollständig erfüllt.

---

## Verwandte Seiten

- [[artist]]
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
- [[label]]
