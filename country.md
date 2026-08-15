# Country

**Zusammenfassung**: Entität für Länder in MyMusic. Wird auf Label-Ebene referenziert und ermöglicht die Filterung nach Herkunftsland des Labels.
**Quellen**: ER-Modell MyMusic.png, countries.sql
**Zuletzt aktualisiert**: 2026-08-05

---

## Beschreibung

Country ist eine eigenständige Entität und repräsentiert das Herkunftsland eines [[Labels|label]]. Über diese Beziehung lassen sich Records indirekt nach Land filtern (Quelle: Ziele festlegen.md).

## Attribute

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| country_name | Vollständiger Landesname |
| country_code | Ländercode (z.B. ISO 3166) |

## Beziehungen

- 1:n zu [[label]] — ein Land kann vielen Labels zugeordnet sein

## Datenherkunft

Die Referenzdaten (Länderliste) stammen aus einem vom Projektinhaber bereitgestellten SQLite-Export (`countries.sql`). Die vollständige Liste inkl. der bei der Aufnahme vorgenommenen Korrekturen ist auf [[country-referenzdaten]] dokumentiert. Das Seeding der Postgres-Tabelle erfolgt im Rahmen des jeweiligen Implementierungs-Slice (noch offen). (Quelle: countries.sql)

## Verwandte Seiten

- [[label]]
- [[record]]
- [[er-modell]]
- [[domain-driven-design]]
- [[country-referenzdaten]]
