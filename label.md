# Label

**Zusammenfassung**: Entität für Musiklabels in MyMusic. Wird im Reiter Label in einer Tabelle angezeigt.
**Quellen**: Klärung Paginierung (2026-08-04)
**Zuletzt aktualisiert**: 2026-08-04

---

## Operationen

Im Reiter Label sind möglich:

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Labels in einer Tabelle
- Filterung nach Name und Land
- Paginierung der Tabellenansicht (siehe [[api-endpunkte]])

## Attribute

Aus dem ER-Modell:

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| country_id | Fremdschlüssel auf [[country]] |
| label_name | Name des Labels |
| information | Freitextfeld für weitere Angaben |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Beziehungen

- n:1 zu [[country]] — ein Label hat ein Herkunftsland
- 1:n zu [[record]] — ein Label kann mehreren Records zugeordnet sein

## Verwandte Seiten

- [[record]]
- [[country]]
- [[artist]]
- [[er-modell]]
- [[ziele]]
- [[domain-driven-design]]
