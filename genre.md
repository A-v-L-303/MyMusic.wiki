# Genre

**Zusammenfassung**: Entität für Musikgenres in MyMusic. Wird auf Track-Ebene referenziert.
**Quellen**: ER-Modell MyMusic.png, features.md
**Zuletzt aktualisiert**: 2026-05-18

---

## Beschreibung

Genre ist eine eigenständige Entität und wird nicht als Freitext auf dem Track gespeichert, sondern normalisiert als Fremdschlüssel auf [[record-track]] referenziert.

## Attribute

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| genre | Name des Genres |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## UI-Anforderungen

Genre hat einen eigenen Reiter in der Anwendung: Tabellenansicht, hinzufügen, bearbeiten, entfernen, Filterung nach Name. (Quelle: features.md)

## Beziehungen

- 1:n zu [[record-track]] — ein Genre kann vielen Tracks zugeordnet sein

## Verwandte Seiten

- [[record-track]]
- [[record]]
- [[er-modell]]
- [[domain-driven-design]]
