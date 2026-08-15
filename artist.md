# Artist

**Zusammenfassung**: Domain-Entität für Künstler in MyMusic. Wird im Reiter Artist in einer Tabelle angezeigt.
**Quellen**: Ziele festlegen.md, ER-Modell MyMusic.png, Klärung Paginierung (2026-08-04), Klärung Namensregeln und Label-Filter (2026-08-07), Verifikation Label-Filter und Löschreferenzprüfung gegen Code Block 6d / PR #34 (2026-08-08)
**Zuletzt aktualisiert**: 2026-08-08

---

## Operationen

Im Reiter Artist sind möglich (Quelle: Ziele festlegen.md):

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Artists in einer Tabelle
- Filterung nach Name und Label (Label-Filter mit Block 6d umgesetzt, siehe „Geklärt am 2026-08-07" unten)
- Paginierung der Tabellenansicht (siehe [[api-endpunkte]])

## Attribute

Aus dem ER-Modell (Quelle: ER-Modell MyMusic.png), Namensregeln ergänzt nach Klärung 2026-08-07:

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
bei `GET /artists` lässt sich fachlich nicht direkt umsetzen — die
`artist`-Tabelle hat keine `label_id`-Spalte, die Beziehung zu Label besteht
laut [[tabellenschema]] nur indirekt über `record.artist_id → record.label_id`.
Da `record` erst mit Slice 6 entsteht, wurde dieser Filter im Artist-Slice
zunächst zurückgestellt (siehe [[user-stories-artist]], US-A2). Mit Block 6d
(Löschreferenz-/Filter-Nachträge, PR #34) real umgesetzt und gegen den Code
verifiziert: `GetPagedArtistsQueryHandler` löst über
`ResolveArtistIdsForLabelAsync` die zu einer `labelId` gehörenden Artist-Ids
indirekt über `record.label_id` auf und filtert die Artist-Liste darüber.

## Beziehungen

- 1:n zu [[record]] — ein Artist kann Hauptkünstler mehrerer Records sein
  (`record.artist_id` nullable — Compilations/Sampler haben keinen
  Record-Artist)
- 1:n zu [[record-track]] — ein Artist kann auf mehreren Tracks referenziert
  sein, auch als Feature-Künstler (`record_track.artist_id` NOT NULL)

Da beide Fremdschlüssel ohne `ON DELETE CASCADE` definiert sind (siehe
[[tabellenschema]]), kann ein referenzierter Artist nicht gelöscht werden —
analog zur Referenzprüfung bei [[genre]] und [[label]]. Mit Block 6d
(Löschreferenz-Nachträge, PR #34) real umgesetzt und gegen den Code
verifiziert: `DeleteArtistCommandHandler` prüft zuerst auf referenzierende
Records (`record.artist_id`) und danach — nur falls keine Records
referenzieren — auf referenzierende Tracks (`record_track.artist_id`); in
beiden Fällen HTTP 409.

## Verwandte Seiten

- [[record]]
- [[record-track]]
- [[label]]
- [[er-modell]]
- [[ziele]]
- [[domain-driven-design]]
- [[user-stories-artist]]
