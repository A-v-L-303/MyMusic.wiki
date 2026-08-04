# Genre

**Zusammenfassung**: Entität für Musikgenres in MyMusic. Wird auf Track-Ebene referenziert.
**Quellen**: ER-Modell MyMusic.png, features.md, Klärung 2026-07-29, Klärung 2026-08-04 (Umsetzung Block 2)
**Zuletzt aktualisiert**: 2026-08-04

---

## Beschreibung

Genre ist eine eigenständige Entität und wird nicht als Freitext auf dem Track gespeichert, sondern normalisiert als Fremdschlüssel auf [[record-track]] referenziert.

## Attribute

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| genre | Name des Genres, 3–50 Zeichen, pflicht, pro Benutzer eindeutig, nur Buchstaben, Zahlen, Leerzeichen sowie `-`, `&`, `'` |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

Eindeutigkeit gilt pro Benutzer, nicht global (`UNIQUE (user_id, genre)`, siehe
[[tabellenschema]]) — konsistent mit der sonst strikten Mandantentrennung. Ein
doppelter Name innerhalb der eigenen Sammlung führt zu HTTP 409 (siehe
[[fehler-und-ausnahmekonzept]]). Geklärt am 2026-07-29, siehe [[user-stories-genre]].

Mindestlänge (3 Zeichen) und erlaubtes Zeichenset (Buchstaben/Zahlen/Leerzeichen
sowie Bindestrich, Et-Zeichen und Apostroph — deckt reale Genre-Namen wie
„Hip-Hop", „R&B", „Rock'n'Roll" ab) am 2026-08-04 bei der Umsetzung von Block 2
geklärt, siehe [[user-stories-genre]].

## UI-Anforderungen

Genre hat einen eigenen Reiter in der Anwendung: Tabellenansicht mit Paginierung,
hinzufügen, bearbeiten, entfernen, Filterung nach Name, Sortierung nach Name.
(Quelle: features.md; Paginierung und Sortierung ergänzt am 2026-07-29, siehe
[[user-stories-genre]])

## Beziehungen

- 1:n zu [[record-track]] — ein Genre kann vielen Tracks zugeordnet sein

## Löschverhalten

Ein Genre, das noch von mindestens einem [[record-track]] referenziert wird,
kann nicht gelöscht werden (Prüfung im Handler vor dem Löschversuch, HTTP 409;
zusätzlich als `ON DELETE RESTRICT` in der DB abgesichert, siehe
[[tabellenschema]]). Ist das Genre nicht referenziert, wird es nach
Bestätigung der Sicherheitsabfrage gelöscht. Geklärt am 2026-07-29, siehe
[[user-stories-genre]].

## Verwandte Seiten

- [[record-track]]
- [[record]]
- [[er-modell]]
- [[domain-driven-design]]
- [[tabellenschema]]
- [[fehler-und-ausnahmekonzept]]
- [[user-stories-genre]]
