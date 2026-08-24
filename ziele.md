# Ziele

**Zusammenfassung**: Vollständige Funktionsanforderungen an die Webanwendung MyMusic, gegliedert nach Reiter und Priorität.
**Quellen**: Ziele festlegen.md, features.md, Klärung 2026-08-20, Klärung 2026-08-23, Klärung mit dem Projektinhaber am 2026-08-24
**Zuletzt aktualisiert**: 2026-08-24

---

## Übergeordnetes Ziel

Es existiert eine Webanwendung zur Verwaltung einer Schallplatten- und CD-Sammlung (Quelle: Ziele festlegen.md).

## Reiter Record

- Alle Records werden als Cards angezeigt.
- Einen Record hinzufügen, bearbeiten und entfernen.
- Album-Cover beim Hinzufügen und Bearbeiten hochladen; Vorschau wird angezeigt.
- Filterung nach Name, Artist, Label, Erscheinungsjahr und Land.
- Sortierung nach Name, Erscheinungsjahr und Format.
- Paginierung der Card-Ansicht.
- Record-Detailansicht mit Track-Liste (Unteransicht, kein eigener Reiter).

(Quelle: Ziele festlegen.md, features.md)

Siehe [[record]] für die Entität.

## Reiter Artist

- Alle Artists werden in einer Tabelle angezeigt.
- Einen Artist hinzufügen, bearbeiten und entfernen.
- Filterung nach Name und Label.
- Sortierung nach Name.
- Paginierung der Tabellenansicht.

(Quelle: Ziele festlegen.md, features.md)

Siehe [[artist]] für die Entität.

## Reiter Label

- Alle Labels werden in einer Tabelle angezeigt.
- Ein Label hinzufügen, bearbeiten und entfernen.
- Filterung nach Name und Land.
- Sortierung nach Name.
- Paginierung der Tabellenansicht.

(Quelle: Ziele festlegen.md, features.md)

Siehe [[label]] für die Entität.

## Reiter Genre

- Alle Genres werden in einer Tabelle angezeigt.
- Ein Genre hinzufügen, bearbeiten und entfernen.
- Filterung nach Name.
- Sortierung nach Name.
- Paginierung der Tabellenansicht.

(Quelle: features.md; Paginierung und Sortierung ergänzt am 2026-07-29 zur Auflösung
eines Widerspruchs zu [[api-endpunkte]], siehe [[user-stories-genre]])

Siehe [[genre]] für die Entität.

## Track-Verwaltung (Unteransicht von Record)

- Tracks werden in der Record-Detailansicht aufgelistet.
- Einen Track hinzufügen, bearbeiten und entfernen.
- Kein eigenständiger Reiter.

(Quelle: features.md)

Siehe [[record-track]] für die Entität.

## Dashboard / Statistik-Seite

- Gesamtanzahl Records, aufgeteilt nach Format (LP, CD, Maxi-Single usw.).
- Anzahl Artists, Labels, Genres.
- Top Artists nach Anzahl Records (max. 10).
- Top Labels nach Anzahl Records (max. 10).
- Verteilung der Records nach Erscheinungsjahr als Balkendiagramm.

(Quelle: features.md)

## Volltext-Suche

- Globale Suche über alle Reiter hinweg.
- Suchergebnis zeigt ausschließlich passende Records (keine Artists oder Labels als eigene Treffer).
- Suchkriterien: Record-Titel, Artist, Label, Genre, Land — Treffer per ILIKE (Teilstring, ohne Beachtung von Groß-/Kleinschreibung), analog zur Admin-Benutzersuche (siehe [[user-stories-admin]]).

(Quelle: features.md, Klärung mit dem Projektinhaber am 2026-08-24)

Siehe [[suche]] für Details.

## Discogs-API-Integration

Beim Hinzufügen eines Records kann über die [[discogs-api]] nach Metadaten gesucht werden. Ein Treffer füllt das RecordForm vor: Cover, Erscheinungsjahr, Tracks, Artist, Label und Genre — die Werte bleiben manuell editierbar. Das Format wird nicht vorausgefüllt, da Discogs' Format-Vokabular zu stark vom eigenen `record_format`-Enum abweicht — der Benutzer wählt es manuell. Referenziert ein Treffer einen noch nicht vorhandenen Artist, ein Label oder ein Genre, wird der Benutzer vor der Übernahme gefragt, ob dieser Datensatz neu angelegt werden soll. (Quelle: features.md, Klärung 2026-08-20)

## Zustandsbewertung

Bewertung des physischen Zustands eines Tonträgers (z.B. Mint, VG+, VG). Erfordert Erweiterung des Datenmodells. (Quelle: features.md)

## Verwandte Seiten

- [[projektziel]]
- [[ist-analyse]]
- [[grobe-testplanung]]
- [[record]]
- [[artist]]
- [[label]]
- [[genre]]
- [[record-track]]
- [[discogs-api]]
