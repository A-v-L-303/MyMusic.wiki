# User Stories: Genre

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für den Genre-Slice — schließt die in [[offene-themen]] genannte Lücke ("keine strukturierten Szenarien mit messbaren Abnahmekriterien").
**Quellen**: [[ziele]], [[feature-roadmap]], [[api-endpunkte]], [[sicherheitskonzept]], [[fehler-und-ausnahmekonzept]], [[ui-ux-konzept]], [[tabellenschema]], [[unit-tests]], Klärung mit dem Benutzer am 2026-07-29, Klärung Umsetzung Block 2 am 2026-08-04
**Zuletzt aktualisiert**: 2026-08-04

---

## Geklärt am 2026-07-29

Bei der Erarbeitung dieser Seite wurden drei Widersprüche bzw. Lücken in der bestehenden Wiki-Dokumentation gefunden und mit dem Benutzer geklärt (die jeweils betroffenen Seiten wurden entsprechend aktualisiert):

- **Paginierung**: [[api-endpunkte]] nannte für `GET /genres` eine Paginierung, [[ziele]] und [[feature-roadmap]] nannten für den Genre-Reiter keine. Entscheidung: Die Genre-Liste **wird paginiert**.
- **Eindeutigkeit des Namens**: [[fehler-und-ausnahmekonzept]] nennt einen doppelten Genre-Namen als Beispiel für HTTP 409, das Datenbankschema hatte aber keinen entsprechenden Constraint. Entscheidung: Der Name ist **pro Benutzer eindeutig**, nicht global (siehe [[tabellenschema]], `UNIQUE (user_id, genre)`).
- **Sortierung**: Für Artist und Label ist "Sortierung nach Name" explizit dokumentiert, für Genre fehlte das. Entscheidung: Die Genre-Liste **wird nach Name sortiert**.

## Geklärt am 2026-08-04 (Umsetzung Block 2)

Bei der Backend-Umsetzung festgestellt: Weder diese Seite noch [[genre]] legten eine Mindestlänge oder ein erlaubtes Zeichenset für den Namen fest — ein einzelnes Zeichen oder beliebige Sonderzeichen wären damit ein gültiger Name gewesen. Mit dem Projektinhaber geklärt:

- **Mindestlänge**: Der Name muss mindestens **3 Zeichen** lang sein (zusätzlich zu „maximal 50 Zeichen").
- **Erlaubtes Zeichenset**: Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen sowie Bindestrich (`-`), Et-Zeichen (`&`) und Apostroph (`'`) — deckt reale Genre-Namen wie „Hip-Hop", „R&B", „Rock'n'Roll", „K-Pop" ab. Alle anderen Zeichen (z. B. `< > { } " ; @ #`) sind nicht erlaubt.

Beide Regeln gelten sowohl beim Anlegen (US-G3) als auch beim Bearbeiten (US-G4) und sind unten in den jeweiligen Akzeptanzkriterien nachgetragen.

---

## US-G1 — Genres auflisten

Als angemeldeter Benutzer möchte ich meine Genres in einer Tabelle sehen, damit ich einen Überblick über meine angelegten Genres habe.

**Akzeptanzkriterien:**

- Die Liste zeigt ausschließlich Genres des angemeldeten Benutzers (`userId` aus dem `sub`-Claim, siehe [[sicherheitskonzept]]).
- Die Liste ist standardmäßig nach Name sortiert.
- Die Liste ist paginiert.
- Sind keine Genres vorhanden, erscheint statt der Tabelle die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Während des Ladens wird eine animierte Ladeanzeige gezeigt; die Tabelle wird erst nach erfolgreichem Laden gerendert (siehe [[ui-ux-konzept]]).
- Ohne gültiges Zugriffstoken wird der Benutzer auf die Login-Seite umgeleitet (HTTP 401, siehe [[fehler-und-ausnahmekonzept]]).

## US-G2 — Genres nach Name filtern

Als angemeldeter Benutzer möchte ich meine Genre-Liste nach Name filtern, damit ich ein bestimmtes Genre schnell finde.

**Akzeptanzkriterien:**

- Die Filterung erfolgt über den Genre-Namen.
- Liefert der Filter keine Treffer, erscheint die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Der Filter wirkt ausschließlich auf die Genres des angemeldeten Benutzers.

## US-G3 — Genre anlegen

Als angemeldeter Benutzer möchte ich ein neues Genre anlegen, damit ich es später Tracks zuordnen kann.

**Akzeptanzkriterien:**

- Der Name ist ein Pflichtfeld mit 3 bis 50 Zeichen (siehe [[tabellenschema]]).
- Der Name darf nur Buchstaben, Zahlen, Leerzeichen sowie `-`, `&` und `'` enthalten.
- Fehlt der Name, unter- oder überschreitet er die Längenvorgabe, oder enthält er ein nicht erlaubtes Zeichen, erscheint eine Inline-Fehlermeldung am Feld, kein Modal (HTTP 400, siehe [[fehler-und-ausnahmekonzept]]).
- Existiert für den angemeldeten Benutzer bereits ein Genre mit demselben Namen, erscheint ein Fehler-Modal mit OK-Bestätigung (HTTP 409, siehe [[fehler-und-ausnahmekonzept]]); ein anderer Benutzer kann denselben Namen verwenden.
- Nach erfolgreichem Anlegen erscheint das neue Genre in der Liste des Benutzers.
- Das neue Genre wird mit der `userId` des angemeldeten Benutzers gespeichert, nicht mit einem vom Client übermittelten Wert (siehe [[sicherheitskonzept]]).

## US-G4 — Genre bearbeiten

Als angemeldeter Benutzer möchte ich den Namen eines eigenen Genres ändern, damit ich Tippfehler oder Umbenennungen nachpflegen kann.

**Akzeptanzkriterien:**

- Dieselben Validierungs- und Konfliktregeln wie beim Anlegen gelten auch beim Bearbeiten (Pflichtfeld, 3 bis 50 Zeichen, erlaubtes Zeichenset, pro Benutzer eindeutig).
- Der Benutzer kann ausschließlich eigene Genres bearbeiten.
- Ruft der Benutzer ein fremdes oder nicht existierendes Genre auf, erscheint ein Fehler-Modal "Genre nicht gefunden" (HTTP 404, nicht 403 — die Existenz einer fremden Ressource wird nicht bestätigt, siehe [[sicherheitskonzept]]).

## US-G5 — Genre löschen

Als angemeldeter Benutzer möchte ich ein eigenes Genre löschen, damit nicht mehr benötigte Einträge aus meiner Sammlung verschwinden.

**Akzeptanzkriterien:**

- Der Handler prüft vor dem Löschen, ob das Genre noch von mindestens einem `record_track`-Eintrag referenziert wird.
- Ist das Genre referenziert: Löschen ist nicht möglich. Es erscheint ein Fehler-Modal mit entsprechender Meldung (HTTP 409 — Konflikt, siehe [[fehler-und-ausnahmekonzept]]); es wird keine Sicherheitsabfrage angezeigt, da die Aktion ohnehin nicht ausgeführt werden kann.
- Ist das Genre nicht referenziert: Vor dem Löschen erscheint ein Bestätigungs-Modal mit Sicherheitsabfrage; erst nach expliziter Bestätigung wird gelöscht (siehe [[ui-ux-konzept]]).
- Der Benutzer kann ausschließlich eigene Genres löschen.
- Ruft der Benutzer ein fremdes oder nicht existierendes Genre auf, erscheint ein Fehler-Modal "Genre nicht gefunden" (HTTP 404, siehe [[sicherheitskonzept]]).
- Nach erfolgreichem Löschen verschwindet das Genre aus der Liste.

Geklärt am 2026-07-29: Das Löschverhalten bei Referenzierung wurde mit dem
Projektinhaber festgelegt (siehe [[tabellenschema]] für die zugehörige
Datenbank-Absicherung). Die Einordnung als HTTP 409 folgt der bestehenden
Definition in [[fehler-und-ausnahmekonzept]] ("Konflikt") — dort bisher nur mit
dem Beispiel des doppelten Namens belegt, hier um den Referenz-Fall erweitert.

**Geklärt am 2026-08-04 (Umsetzung Block 2)**: Die Tabelle `record_track`
existiert erst mit Slice 6 (Record/Tracks) — zum Zeitpunkt der
Backend-Umsetzung von Genre kann ein Genre also noch von keinem Track
referenziert sein. `DeleteGenreCommandHandler` löscht daher im Genre-Slice
ohne Referenzprüfung; die reale Prüfung wird als Pflichtpunkt in
`01 Repos/MyMusic/TASK.md` (Slice 6) nachgetragen. Das hier beschriebene
Zielverhalten (Prüfung vor dem Löschen) bleibt unverändert und ist erst mit
Slice 6 vollständig erfüllt.

---

## Verwandte Seiten

- [[genre]]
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
