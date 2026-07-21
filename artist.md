# Artist

**Zusammenfassung**: Domain-Entität für Künstler in MyMusic. Wird im Reiter Artist in einer Tabelle angezeigt.
**Quellen**: Ziele festlegen.md, ER-Modell MyMusic.png
**Zuletzt aktualisiert**: 2026-05-21

---

## Operationen

Im Reiter Artist sind möglich (Quelle: Ziele festlegen.md):

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Artists in einer Tabelle
- Filterung nach Name und Label

## Attribute

Aus dem ER-Modell (Quelle: ER-Modell MyMusic.png):

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| artist_name | Name des Künstlers |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Beziehungen

- 1:n zu [[record]] — ein Artist kann Hauptkünstler mehrerer Records sein
- 1:n zu [[record-track]] — ein Artist kann auf mehreren Tracks referenziert sein (auch als Feature-Künstler)

## Verwandte Seiten

- [[record]]
- [[record-track]]
- [[er-modell]]
- [[ziele]]
- [[domain-driven-design]]
