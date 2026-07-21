# Discogs-API

**Zusammenfassung**: Externe REST-API von Discogs zur Metadatensuche; wird serverseitig über einen eigenen Endpunkt `/discogs/search` proxied, sodass der API-Token im Backend verbleibt.
**Quellen**: ziele.md, feature-roadmap.md, api-endpunkte.md
**Zuletzt aktualisiert**: 2026-05-23

---

## Zweck

Beim Anlegen eines Records kann der Benutzer nach Metadaten aus der Discogs-Datenbank suchen (Album-Name, Erscheinungsjahr, Label, Cover). Treffer werden als Vorausfüllung in das Formular übernommen und bleiben manuell editierbar. (Quelle: ziele.md, feature-roadmap.md)

---

## Eigener REST-Endpunkt

```
GET /api/v1/discogs/search?q=...
```

Das Backend proxied die Anfrage an die Discogs-API und gibt nur die benötigten Felder zurück. Der Client kommuniziert ausschließlich mit dem eigenen Backend, nicht direkt mit Discogs. (Quelle: api-endpunkte.md)

---

## Designentscheidung: Serverseitiger Proxy

Der API-Token für Discogs gehört nicht ins Frontend. Gründe:

- Token wäre im Browser-Quelltext sichtbar.
- Das Backend kann die Antwort filtern und auf die tatsächlich benötigten Felder reduzieren.
- Rate-Limiting und Fehlerbehandlung liegen zentral im Backend.

(Quelle: api-endpunkte.md)

---

## Umfang im MVP

Die Discogs-Integration ist Teil von Phase 1 (MVP). Sie ist kein optionales Feature. (Quelle: feature-roadmap.md)

---

## Verwandte Seiten

- [[api-endpunkte]]
- [[ziele]]
- [[feature-roadmap]]
- [[record]]
- [[minimal-api]]
