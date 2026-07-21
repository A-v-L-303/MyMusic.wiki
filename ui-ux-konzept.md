# UI/UX-Konzept

**Zusammenfassung**: Verbindliche UI/UX-Entscheidungen zu Interaktionsmustern, Zuständen und Flows in MyMusic.
**Quellen**: Planungsdiskussion
**Zuletzt aktualisiert**: 2026-05-28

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

## Verwandte Seiten

- [[navigation-konzept]]
- [[angular-projektstruktur]]
- [[keycloak]]
- [[discogs-api]]
- [[zustandsbewertung]]
- [[fehler-und-ausnahmekonzept]]
