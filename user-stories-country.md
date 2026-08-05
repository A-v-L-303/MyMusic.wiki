# User Stories: Country

**Zusammenfassung**: Szenario mit Akzeptanzkriterien für den Country-Slice — read-only Referenzdaten für die Länderliste, verwendet als Auswahl bei der künftigen Label-Pflege. Schließt die in [[offene-themen]] genannte Lücke für diesen Slice.
**Quellen**: [[country]], [[country-referenzdaten]], [[api-endpunkte]], [[tabellenschema]], [[fehler-und-ausnahmekonzept]], Klärung mit dem Benutzer am 2026-08-05
**Zuletzt aktualisiert**: 2026-08-05

---

## Geklärt am 2026-08-05

Beim Erarbeiten dieser Seite war die Sortierung der Länderliste nirgends dokumentiert (weder in [[country]] noch in [[api-endpunkte]]). Mit dem Projektinhaber geklärt: Die Liste wird alphabetisch nach Landesname sortiert.

Der Country-Slice hat, anders als Genre, keinen eigenen Reiter und keine CRUD-Maske ([[api-endpunkte]], Designentscheidung „Countries read-only"). Es gibt daher nur eine User Story statt der bei Genre üblichen fünf (Auflisten, Filtern, Anlegen, Bearbeiten, Löschen).

## US-C1 — Länderliste abrufen

Als angemeldeter Benutzer möchte ich eine vollständige, sortierte Länderliste abrufen können, damit ich später beim Anlegen oder Bearbeiten eines Labels das passende Herkunftsland auswählen kann.

**Akzeptanzkriterien:**

- Der Endpunkt liefert alle Länder aus der Referenzliste ([[country-referenzdaten]], 238 Einträge), ohne Filter und ohne Paginierung (siehe [[api-endpunkte]]).
- Die Liste ist alphabetisch nach Landesname sortiert (Klärung 2026-08-05).
- Ohne gültiges Zugriffstoken wird der Zugriff verweigert und auf die Login-Seite umgeleitet (HTTP 401, siehe [[fehler-und-ausnahmekonzept]]).
- Country-Daten sind nicht benutzerspezifisch — alle angemeldeten Benutzer sehen dieselbe Liste (kein `user_id`, siehe [[tabellenschema]]).
- Es gibt keine Erstellung, Bearbeitung oder Löschung von Ländern durch den Benutzer — die Daten werden einmalig per Migration geseedet (siehe [[country-referenzdaten]]); die Referenzliste gilt als stabil (siehe [[api-endpunkte]]).

---

## Verwandte Seiten

- [[country]]
- [[country-referenzdaten]]
- [[api-endpunkte]]
- [[tabellenschema]]
- [[fehler-und-ausnahmekonzept]]
- [[offene-themen]]
