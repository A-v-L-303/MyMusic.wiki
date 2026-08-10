# UI/UX-Konzept

**Zusammenfassung**: Verbindliche UI/UX-Entscheidungen zu Interaktionsmustern, Zuständen und Flows in MyMusic.
**Quellen**: Planungsdiskussion
**Zuletzt aktualisiert**: 2026-08-10

---

## Breadcrumbs

Keine Breadcrumbs. Das Routing ist zu flach — `/records/:id` ist die einzige Seite mit echter Eltern-Kind-Beziehung. Browser-Back-Button und ein expliziter Zurück-Link auf `/records/:id` reichen aus.

---

## Delete-Bestätigung

Beim Löschen eines Datensatzes öffnet sich ein **Bestätigungs-Modal** mit einer Sicherheitsabfrage. Der User muss explizit bestätigen, bevor der Löschvorgang ausgeführt wird. Kein Inline-Confirm, kein Toast.

---

## Discogs-Flow in RecordForm

Der Discogs-Import läuft über ein **verschachteltes Modal**:

1. User öffnet das RecordForm-Modal (Anlegen oder Bearbeiten)
2. User klickt auf "Discogs-Suche" — es öffnet sich ein zweites Modal über dem RecordForm-Modal
3. Im Discogs-Modal: Suchfeld + Ergebnisliste
4. User wählt einen Treffer aus
5. Felder werden ins RecordForm übernommen
6. Discogs-Modal schließt sich, RecordForm bleibt geöffnet

---

## Empty States

Wenn keine Datensätze vorhanden sind oder eine Suche keine Treffer liefert, wird anstelle der Cards eine **Textmeldung** angezeigt ("Keine Daten vorhanden"). Kein Bild, kein Icon — nur Text.

---

## Loading States

Während Daten geladen werden, wird eine **animierte Ladeanzeige** angezeigt. Die Cards werden erst nach erfolgreichem Laden gerendert.

---

## Login-Flow

Nach dem Keycloak-Redirect landet der User auf der **zuletzt besuchten Seite** (nicht pauschal auf `/dashboard`). Die zuletzt besuchte URL wird vor dem Redirect gespeichert und nach erfolgreicher Authentifizierung wiederhergestellt.

---

## Seiten-Layout: Tabellen-Slices (Artist, Label, Genre)

Geklärt am 2026-08-10.

Tabellenseiten (Artists, Labels, Genres) verwenden denselben Seiten-Container
wie die Records-Ansicht (siehe Hi-Fi-Kit `raw/design_system/ui_kits/web/`):
`max-width: 1080px`, horizontal zentriert, `padding: 24px 24px 64px`.

**Toolbar**: Gleiches Muster wie bei Records — Überschrift + Anzahl-Badge
links, Aktionen rechtsbündig in derselben Zeile.

**Filter-Leiste**: Sitzt inline in der Toolbar, rechts, in der Reihenfolge
Filterfelder → Anlegen-Button (Anlegen-Button bildet den äußersten rechten
Abschluss). Gilt für Artist (Name, Land), Label (Name, Land) und Genre
(Name) — die geringe Feldanzahl passt in eine Zeile.

**Tabelle**: Feste, ausgewogene Spaltenbreiten (nicht zu schmal, nicht zu
breit) statt voller Containerbreite; die Tabelle ist horizontal innerhalb
des Containers zentriert.

**Paginierung**: Unterhalb der Tabelle, rechtsbündig, mit nummerierten
Seiten.

---

## Filter-Leiste Records (Ergänzung)

Geklärt am 2026-08-10.

Die volle Filter-Leiste bei Records (Name, Artist, Label, Jahr, Land — siehe
[[angular-projektstruktur]]) sitzt abweichend vom Tabellen-Muster **nicht**
inline in der Toolbar, sondern in einer eigenen Zeile unterhalb der Toolbar
— fünf Felder wären in der Toolbar-Zeile zu eng. Das im Hi-Fi-Kit gezeigte
Toolbar-Layout (nur Format-Umschalter + „Platte hinzufügen") bleibt davon
unberührt, ergänzt um die eigene Filterzeile darunter.

---

## Verwandte Seiten

- [[navigation-konzept]]
- [[angular-projektstruktur]]
- [[keycloak]]
- [[discogs-api]]
- [[zustandsbewertung]]
- [[fehler-und-ausnahmekonzept]]
