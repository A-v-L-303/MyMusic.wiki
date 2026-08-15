# Label

**Zusammenfassung**: Entität für Musiklabels in MyMusic. Wird im Reiter Label in einer Tabelle angezeigt.
**Quellen**: Ziele festlegen.md, ER-Modell MyMusic.png, Klärung Paginierung (2026-08-04), Klärung Namensregeln (2026-08-07), Verifikation Löschreferenzprüfung gegen Code Block 6d / PR #34 (2026-08-08)
**Zuletzt aktualisiert**: 2026-08-08

---

## Operationen

Im Reiter Label sind möglich (Quelle: Ziele festlegen.md):

- Hinzufügen
- Bearbeiten
- Entfernen
- Anzeige aller Labels in einer Tabelle
- Filterung nach Name und Land
- Paginierung der Tabellenansicht (siehe [[api-endpunkte]])

## Attribute

Aus dem ER-Modell (Quelle: ER-Modell MyMusic.png), Namensregeln ergänzt nach Klärung 2026-08-07:

| Feld | Beschreibung |
|---|---|
| id | Primärschlüssel |
| country_id | Fremdschlüssel auf [[country]] |
| label_name | Name des Labels. Pflichtfeld, 1 bis 60 Zeichen, pro Benutzer eindeutig (siehe [[tabellenschema]], `UNIQUE (user_id, label_name)`). Erlaubtes Zeichenset: Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen sowie `-`, `&`, `'`, `.` und `/` |
| information | Freitextfeld für weitere Angaben, optional, max. 255 Zeichen |
| user_id | Keycloak-Benutzer-ID (keine eigene User-Tabelle, Wert aus [[keycloak]]) |

## Geklärt am 2026-08-07

Bei der Vorbereitung der User Stories (siehe [[user-stories-label]]) fielen dieselben
Lücken wie zuvor bei [[genre]] auf: weder Mindestlänge noch Zeichenset noch
Eindeutigkeit des Namens waren für `label_name` dokumentiert. Mit dem
Projektinhaber geklärt:

- **Eindeutigkeit**: Der Name ist **pro Benutzer eindeutig**, nicht global —
  analog zu Genre (siehe [[tabellenschema]], `UNIQUE (user_id, label_name)`).
- **Mindestlänge**: 1 Zeichen (zusätzlich zu „maximal 60 Zeichen") — reale
  Labelnamen können sehr kurz sein (z. B. „4AD").
- **Erlaubtes Zeichenset**: Buchstaben (inkl. Umlaute), Zahlen, Leerzeichen
  sowie Bindestrich (`-`), Et-Zeichen (`&`), Apostroph (`'`), Punkt (`.`) und
  Schrägstrich (`/`) — deckt reale Labelnamen wie „A&M Records", „4 A.D.",
  „Rough Trade" ab. Explizit **ohne Klammern**. Alle anderen Zeichen sind
  nicht erlaubt.
- **Ungültiges Herkunftsland**: Wird beim Anlegen/Bearbeiten eine
  nicht existierende `country_id` übergeben, ist das ein Validierungsfehler
  (HTTP 400), keine 404-Behandlung (siehe [[user-stories-label]]).

Wie bei Genre kein DB-seitiger `CHECK`-Constraint für Mindestlänge/Zeichenset
(Postgres-Regex und .NET-Unicode-Matching sind nicht deckungsgleich) — die
Prüfung erfolgt in Domain und Application.

## Beziehungen

- n:1 zu [[country]] — ein Label hat ein Herkunftsland
- 1:n zu [[record]] — ein Label kann mehreren Records zugeordnet sein. Da
  `record.label_id` `NOT NULL` ist, kann ein referenziertes Label nicht
  gelöscht werden — analog zur Referenzprüfung bei [[genre]]. Mit Block 6d
  (Löschreferenz-Nachträge, PR #34) real umgesetzt und gegen den Code
  verifiziert: `DeleteLabelCommandHandler` prüft vor dem Löschen auf
  referenzierende Records (`record.label_id`) und wirft bei Verwendung
  HTTP 409.

## Verwandte Seiten

- [[record]]
- [[country]]
- [[artist]]
- [[er-modell]]
- [[ziele]]
- [[domain-driven-design]]
