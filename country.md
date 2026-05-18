# Country

**Zusammenfassung**: Entität für Länder in MyMusic. Wird auf Label-Ebene referenziert und ermöglicht die Filterung nach Herkunftsland des Labels.
**Quellen**: ER-Modell MyMusic.png
**Zuletzt aktualisiert**: 2026-05-18

---

## Beschreibung

Country ist eine eigenständige Entität und repräsentiert das Herkunftsland eines [[label|Labels]]. Über diese Beziehung lassen sich Records indirekt nach Land filtern (Quelle: Ziele festlegen.md).

## Attribute

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| country_name | Vollständiger Landesname |
| country_code | Ländercode (z.B. ISO 3166) |

## Beziehungen

- 1:n zu [[label]] — ein Land kann vielen Labels zugeordnet sein

## Verwandte Seiten

- [[label]]
- [[record]]
- [[er-modell]]
- [[domain-driven-design]]
