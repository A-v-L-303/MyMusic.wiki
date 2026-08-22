# Discogs-API

**Zusammenfassung**: Externe REST-API von Discogs zur Metadatensuche; wird serverseitig über einen eigenen Endpunkt `/discogs/search` proxied, sodass der API-Token im Backend verbleibt.
**Quellen**: ziele.md, feature-roadmap.md, api-endpunkte.md, Klärung 2026-08-20, Klärung 2026-08-22 (Block 8b)
**Zuletzt aktualisiert**: 2026-08-22

---

## Zweck

Beim Anlegen oder Bearbeiten eines Records kann der Benutzer nach Metadaten aus der Discogs-Datenbank suchen. Nach Auswahl eines Treffers werden automatisch übernommen — ohne weiteren Auswahl-Assistenten — und bleiben danach manuell editierbar:

- **Direkt im RecordForm**: Albumname, Erscheinungsjahr, Label, Artist, Cover.
- **Nach dem ersten Speichern des Records** (das RecordForm selbst hat keine Tracks-Eingabe, siehe [[record-track]]): alle Tracks der Discogs-Tracklist inkl. Trackname, Seite/Tracknummer, Track-Artist und Track-Genre.

Das Format wird nicht vorausgefüllt (siehe Abschnitt „Format-Mapping" unten). Genre ist kein Feld auf `Record` (nur auf `record_track`, siehe [[record-track]]) — Discogs' Release-Genre/Style wird deshalb nicht ins RecordForm übernommen, sondern als das eine Genre verwendet, das jeder importierte Track bekommt. (Quelle: ziele.md, feature-roadmap.md, Klärung 2026-08-20, Klärung 2026-08-22)

---

## Eigener REST-Endpunkt

```
GET /api/discogs/search?q=...
```

Das Backend proxied die Anfrage an die Discogs-API und gibt nur die benötigten Felder zurück. Der Client kommuniziert ausschließlich mit dem eigenen Backend, nicht direkt mit Discogs. (Quelle: api-endpunkte.md)

---

## Zweistufiger Abruf (geklärt 2026-08-20)

Die Suche liefert nur Kurzdaten (Titel, Erscheinungsjahr, Label als Text, kleines Thumbnail) — für Cover in Originalgröße, Tracklist und Format-Detail ist ein zweiter Abruf nötig:

1. `GET /discogs/search?q=...` liefert die Trefferliste zur Auswahl.
2. Der Benutzer wählt einen Treffer aus.
3. Das Frontend ruft `GET /discogs/releases/{id}` auf (`{id}` = Discogs-Release-ID aus dem Suchtreffer).
4. Die Antwort liefert die vollständigen Felder für die RecordForm-Vorausfüllung.

(Quelle: Klärung 2026-08-20)

---

## Neuanlage von Artist/Label/Genre (geklärt 2026-08-20, präzisiert 2026-08-22)

Referenziert ein übernommener Treffer einen Artist, ein Label oder ein Genre, das beim Benutzer noch nicht existiert, wird vor der Übernahme per Rückfrage geklärt, ob der jeweilige Datensatz neu angelegt werden soll. Keine automatische, stille Neuanlage. Die Rückfrage erscheint einmal je distinktem Namen — bei einer Compilation mit mehreren unterschiedlichen Track-Artists (siehe Abschnitt „Track-Artist bei Various-Artists-Releases" unten) also potenziell mehrfach hintereinander. (Quelle: Klärung 2026-08-20, Klärung 2026-08-22)

---

## Track-Artist bei Various-Artists-Releases (geklärt 2026-08-22)

Ein Record hat höchstens einen Artist, ein Track dagegen immer genau einen — beide Referenzen sind unabhängig voneinander (siehe [[record-track]], Abschnitt „Doppelte Artist-Referenz"). Bei einem Album mit durchgehendem Hauptkünstler haben Record-Artist und alle Track-Artists denselben Wert. Bei einer Compilation (Various Artists) kann jeder Track einen eigenen, vom Record-Artist abweichenden Artist haben — Discogs liefert diese Pro-Track-Artists dann in seinen Rohdaten, und genau diese werden pro Track übernommen, nicht pauschal der Record-Artist. Liefert Discogs bei einer Compilation ausnahmsweise keine Pro-Track-Artists, ist das eine Grenze der Discogs-Datenqualität, kein eigener Korrekturmechanismus in MyMusic. (Quelle: Klärung 2026-08-22)

---

## Cover-Übernahme (geklärt 2026-08-22)

Das Cover eines übernommenen Treffers wird automatisch heruntergeladen und wie ein manuell hochgeladenes Cover gespeichert — keine separate Bestätigung, kein Vorschau-only-Zustand. (Quelle: Klärung 2026-08-22)

---

## Format-Mapping (geklärt 2026-08-20)

Discogs bildet das Format eines Release über `formats[].name` (z. B. Vinyl, CD, Cassette, File, ...) und ein offenes Freitext-Array `formats[].descriptions` (z. B. LP, Album, Single, EP, Compilation, Test Pressing, Picture Disc, ...) ab. Das eigene ENUM `record_format` kennt dagegen nur zehn feste Werte (siehe [[tabellenschema]]). Die Vokabulare weichen zu stark voneinander ab, um sie automatisch verlässlich zu mappen: Das Format wird bei der Discogs-Übernahme **nicht** vorausgefüllt, der Benutzer wählt es manuell im RecordForm. (Quelle: Klärung 2026-08-20)

---

## Designentscheidung: Serverseitiger Proxy

Der API-Token für Discogs gehört nicht ins Frontend. Gründe:

- Token wäre im Browser-Quelltext sichtbar.
- Das Backend kann die Antwort filtern und auf die tatsächlich benötigten Felder reduzieren.
- Rate-Limiting und Fehlerbehandlung liegen zentral im Backend.

(Quelle: api-endpunkte.md)

---

## Rate-Limiting gegenüber Discogs (geklärt 2026-08-20)

Discogs limitiert extern (typischerweise 60 Requests/Min bei authentifizierten Anfragen). Kein eigenes Throttling, kein Caching der Discogs-Antworten. Ein 429 von Discogs wird wie jeder andere Discogs-Fehler über das bestehende Fehlerkonzept behandelt (siehe [[fehler-und-ausnahmekonzept]]). (Quelle: Klärung 2026-08-20)

---

## Umfang im MVP

Die Discogs-Integration ist Teil von Phase 1 (MVP). Sie ist kein optionales Feature. (Quelle: feature-roadmap.md)

---

## Verwandte Seiten

- [[api-endpunkte]]
- [[ziele]]
- [[feature-roadmap]]
- [[record]]
- [[record-track]]
- [[minimal-api]]
- [[fehler-und-ausnahmekonzept]]
- [[tabellenschema]]
