# Ziele

**Zusammenfassung**: Vollständige Funktionsanforderungen an die Webanwendung MyMusic, gegliedert nach Reiter und Priorität.
**Quellen**: Ziele festlegen.md, features.md
**Zuletzt aktualisiert**: 2026-05-22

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
- Top Artists nach Anzahl Records.
- Top Labels nach Anzahl Records.
- Verteilung der Records nach Erscheinungsjahr als Balkendiagramm.

(Quelle: features.md)

## Volltext-Suche

- Globale Suche über alle Reiter hinweg.
- Suchergebnis zeigt passende Records, Artists und Labels in einer kombinierten Ansicht.

(Quelle: features.md)

## Discogs-API-Integration

Beim Hinzufügen eines Records kann über die [[discogs-api]] nach Metadaten gesucht werden (Album-Name, Erscheinungsjahr, Label, Cover). Treffer werden als Vorausfüllung übernommen, bleiben manuell editierbar. (Quelle: features.md)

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
