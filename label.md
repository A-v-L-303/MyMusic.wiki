# Label

**Zusammenfassung**: Entität für Musiklabels in MyMusic. Wird im Reiter Label in einer Tabelle angezeigt.
**Quellen**: Ziele festlegen.md, ER-Modell MyMusic.png
**Zuletzt aktualisiert**: 2026-05-21

---

## Operationen

Im Reiter Label sind möglich (Quelle: Ziele festlegen.md):

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Labels in einer Tabelle
- Filterung nach Name und Land

## Attribute

Aus dem ER-Modell (Quelle: ER-Modell MyMusic.png):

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
