# Artist

**Zusammenfassung**: Domain-Entität für Künstler in MyMusic. Wird im Reiter Artist in einer Tabelle angezeigt.
**Quellen**: Klärung Paginierung (2026-08-04), Klärung Namensregeln und Label-Filter (2026-08-07)
**Zuletzt aktualisiert**: 2026-08-07

---

## Operationen

Im Reiter Artist sind möglich:

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Artists in einer Tabelle
- Filterung nach Name und Label (Label-Filter zurückgestellt auf Slice 6, siehe „Geklärt am 2026-08-07" unten)
- Paginierung der Tabellenansicht (siehe [[api-endpunkte]])

## Attribute

Aus dem ER-Modell, Namensregeln ergänzt nach Klärung 2026-08-07:

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| artist_name | Name des Künstlers. Pflichtfeld, 3 bis 120 Zeichen, pro Benutzer eindeutig (siehe [[tabellenschema]], `UNIQUE (user_id, artist_name)`). Erlaubtes Zeichenset: Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.` und `/` |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Geklärt am 2026-08-07

Bei der Vorbereitung der User Stories (siehe [[user-stories-artist]]) fielen dieselben
Lücken wie zuvor bei [[genre]] und [[label]] auf: weder Mindestlänge noch
Zeichenset noch Eindeutigkeit des Namens waren für `artist_name` dokumentiert.
Mit dem Projektinhaber geklärt:

- **Eindeutigkeit**: Der Name ist **pro Benutzer eindeutig**, nicht global —
  analog zu Genre und Label (siehe [[tabellenschema]], `UNIQUE (user_id, artist_name)`).
- **Länge**: 3 bis 120 Zeichen.
- **Erlaubtes Zeichenset**: wie bei Label — Buchstaben (inkl. Umlaute), Zahlen,
  Leerzeichen sowie Bindestrich (`-`), Et-Zeichen (`&`), Apostroph (`'`),
  Punkt (`.`) und Schrägstrich (`/`). Explizit **ohne Klammern**. Alle
  anderen Zeichen sind nicht erlaubt.

Wie bei Genre und Label kein DB-seitiger `CHECK`-Constraint für
Mindestlänge/Zeichenset (Postgres-Regex und .NET-Unicode-Matching sind nicht
deckungsgleich) — die Prüfung erfolgt in Domain und Application.

Zusätzlich geklärt: Der laut [[api-endpunkte]] geforderte Filter „nach Label"
bei `GET /artists` kann fachlich nicht direkt umgesetzt werden — die
`artist`-Tabelle hat keine `label_id`-Spalte, die Beziehung zu Label besteht
laut [[tabellenschema]] nur indirekt über `record.artist_id → record.label_id`.
Da `record` erst mit Slice 6 entsteht, wird dieser Filter im Artist-Slice
zurückgestellt (siehe [[user-stories-artist]], US-A2) — analog zur
Löschreferenzprüfung bei [[genre]] und [[label]].

## Beziehungen

- 1:n zu [[record]] — ein Artist kann Hauptkünstler mehrerer Records sein
  (`record.artist_id` nullable — Compilations/Sampler haben keinen
  Record-Artist)
- 1:n zu [[record-track]] — ein Artist kann auf mehreren Tracks referenziert
  sein, auch als Feature-Künstler (`record_track.artist_id` NOT NULL)

Da beide Fremdschlüssel ohne `ON DELETE CASCADE` definiert sind (siehe
[[tabellenschema]]), kann ein referenzierter Artist nicht gelöscht werden —
analog zur Referenzprüfung bei [[genre]] und [[label]] kann das aber erst
real geprüft werden, sobald `record` und `record_track` existieren (Slice 6,
siehe [[user-stories-artist]]).

## Verwandte Seiten

- [[record]]
- [[record-track]]
- [[label]]
- [[er-modell]]
- [[ziele]]
- [[domain-driven-design]]
- [[user-stories-artist]]
