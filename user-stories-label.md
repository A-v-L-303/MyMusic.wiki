# User Stories: Label

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für den Label-Slice — schließt die in [[offene-themen]] genannte Lücke ("keine strukturierten Szenarien mit messbaren Abnahmekriterien").
**Quellen**: [[ziele]], [[feature-roadmap]], [[api-endpunkte]], [[sicherheitskonzept]], [[fehler-und-ausnahmekonzept]], [[ui-ux-konzept]], [[tabellenschema]], [[unit-tests]], [[label]], Klärung mit dem Projektinhaber am 2026-08-07
**Zuletzt aktualisiert**: 2026-08-07

---

## Geklärt am 2026-08-07

Bei der Erarbeitung dieser Seite fielen dieselben Lücken wie zuvor bei [[genre]]
auf: Weder Eindeutigkeit noch Mindestlänge noch Zeichenset des Namens waren
für `label_name` dokumentiert, und für eine ungültige `country_id` war kein
Fehlerverhalten festgelegt. Mit dem Projektinhaber geklärt (Details siehe
[[label]]):

- **Eindeutigkeit**: Der Name ist **pro Benutzer eindeutig**, nicht global
  (siehe [[tabellenschema]], `UNIQUE (user_id, label_name)`).
- **Mindestlänge**: 1 Zeichen (zusätzlich zu „maximal 60 Zeichen").
- **Erlaubtes Zeichenset**: Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen
  sowie `-`, `&`, `'`, `.` und `/` — ausdrücklich ohne Klammern.
- **Ungültiges Herkunftsland**: HTTP 400 (Validierungsfehler), nicht 404.

---

## US-L1 — Labels auflisten

Als angemeldeter Benutzer möchte ich meine Labels in einer Tabelle sehen, damit ich einen Überblick über meine angelegten Labels habe.

**Akzeptanzkriterien:**

- Die Liste zeigt ausschließlich Labels des angemeldeten Benutzers (`userId` aus dem `sub`-Claim, siehe [[sicherheitskonzept]]).
- Die Liste ist standardmäßig nach Name sortiert.
- Die Liste ist paginiert.
- Jeder Eintrag zeigt das zugehörige Herkunftsland (Name, aus [[country]] aufgelöst).
- Sind keine Labels vorhanden, erscheint statt der Tabelle die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Während des Ladens wird eine animierte Ladeanzeige gezeigt; die Tabelle wird erst nach erfolgreichem Laden gerendert (siehe [[ui-ux-konzept]]).
- Ohne gültiges Zugriffstoken wird der Benutzer auf die Login-Seite umgeleitet (HTTP 401, siehe [[fehler-und-ausnahmekonzept]]).

## US-L2 — Labels nach Name und Land filtern

Als angemeldeter Benutzer möchte ich meine Label-Liste nach Name und/oder Land filtern, damit ich ein bestimmtes Label schnell finde.

**Akzeptanzkriterien:**

- Die Filterung erfolgt über den Label-Namen und/oder das Herkunftsland (`countryId`), einzeln oder kombiniert.
- Liefert der Filter keine Treffer, erscheint die Textmeldung "Keine Daten vorhanden" (siehe [[ui-ux-konzept]]).
- Der Filter wirkt ausschließlich auf die Labels des angemeldeten Benutzers.

## US-L3 — Label anlegen

Als angemeldeter Benutzer möchte ich ein neues Label anlegen, damit ich es später Records zuordnen kann.

**Akzeptanzkriterien:**

- Der Name ist ein Pflichtfeld mit 1 bis 60 Zeichen (siehe [[tabellenschema]]).
- Der Name darf nur Buchstaben, Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.` und `/` enthalten.
- Das Herkunftsland ist ein Pflichtfeld, ausgewählt aus der Länderliste (`GET /countries`, siehe [[country]]).
- Das Freitextfeld "information" ist optional, maximal 255 Zeichen.
- Fehlt der Name, unter- oder überschreitet er die Längenvorgabe, enthält er ein nicht erlaubtes Zeichen, fehlt das Herkunftsland, oder referenziert `countryId` kein existierendes Land, erscheint eine Inline-Fehlermeldung am jeweiligen Feld, kein Modal (HTTP 400, siehe [[fehler-und-ausnahmekonzept]]).
- Existiert für den angemeldeten Benutzer bereits ein Label mit demselben Namen, erscheint ein Fehler-Modal mit OK-Bestätigung (HTTP 409, siehe [[fehler-und-ausnahmekonzept]]); ein anderer Benutzer kann denselben Namen verwenden.
- Nach erfolgreichem Anlegen erscheint das neue Label in der Liste des Benutzers.
- Das neue Label wird mit der `userId` des angemeldeten Benutzers gespeichert, nicht mit einem vom Client übermittelten Wert (siehe [[sicherheitskonzept]]).

## US-L4 — Label bearbeiten

Als angemeldeter Benutzer möchte ich Name, Herkunftsland oder Freitext eines eigenen Labels ändern, damit ich Tippfehler oder Aktualisierungen nachpflegen kann.

**Akzeptanzkriterien:**

- Dieselben Validierungs- und Konfliktregeln wie beim Anlegen gelten auch beim Bearbeiten (Pflichtfelder, Längenvorgaben, erlaubtes Zeichenset, gültiges Land, pro Benutzer eindeutiger Name).
- Der Benutzer kann ausschließlich eigene Labels bearbeiten.
- Ruft der Benutzer ein fremdes oder nicht existierendes Label auf, erscheint ein Fehler-Modal "Label nicht gefunden" (HTTP 404, nicht 403 — die Existenz einer fremden Ressource wird nicht bestätigt, siehe [[sicherheitskonzept]]).

## US-L5 — Label löschen

Als angemeldeter Benutzer möchte ich ein eigenes Label löschen, damit nicht mehr benötigte Einträge aus meiner Sammlung verschwinden.

**Akzeptanzkriterien:**

- Der Handler prüft vor dem Löschen, ob das Label noch von mindestens einem `record`-Eintrag referenziert wird (siehe [[tabellenschema]], `record.label_id NOT NULL`).
- Ist das Label referenziert: Löschen ist nicht möglich. Es erscheint ein Fehler-Modal mit entsprechender Meldung (HTTP 409 — Konflikt, siehe [[fehler-und-ausnahmekonzept]]); es wird keine Sicherheitsabfrage angezeigt, da die Aktion ohnehin nicht ausgeführt werden kann.
- Ist das Label nicht referenziert: Vor dem Löschen erscheint ein Bestätigungs-Modal mit Sicherheitsabfrage; erst nach expliziter Bestätigung wird gelöscht (siehe [[ui-ux-konzept]]).
- Der Benutzer kann ausschließlich eigene Labels löschen.
- Ruft der Benutzer ein fremdes oder nicht existierendes Label auf, erscheint ein Fehler-Modal "Label nicht gefunden" (HTTP 404, siehe [[sicherheitskonzept]]).
- Nach erfolgreichem Löschen verschwindet das Label aus der Liste.

**Geklärt am 2026-08-07**: Die Tabelle `record` existiert erst mit Slice 6
(Record/Tracks) — zum Zeitpunkt der Backend-Umsetzung von Label kann ein
Label also noch von keinem Record referenziert sein. Der
`DeleteLabelCommandHandler` löscht daher im Label-Slice ohne
Referenzprüfung; die reale Prüfung wird analog zu [[genre]] (siehe
[[user-stories-genre]], US-G5) als Pflichtpunkt in
`01 Repos/MyMusic/TASK.md` (Slice 6) nachzutragen sein. Das hier
beschriebene Zielverhalten (Prüfung vor dem Löschen) bleibt unverändert und
ist erst mit Slice 6 vollständig erfüllt.

---

## Verwandte Seiten

- [[label]]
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
- [[country]]
