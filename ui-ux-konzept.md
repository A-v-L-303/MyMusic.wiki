# UI/UX-Konzept

**Zusammenfassung**: Verbindliche UI/UX-Entscheidungen zu Interaktionsmustern, Zuständen und Flows in MyMusic.
**Quellen**: Planungsdiskussion, Klärung 2026-08-20 und 2026-08-30
**Zuletzt aktualisiert**: 2026-08-30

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
5. Referenziert der Treffer einen noch nicht vorhandenen Artist, ein Label oder ein Genre, fragt ein Bestätigungs-Dialog vor der Übernahme nach, ob der jeweilige Datensatz neu angelegt werden soll (siehe [[discogs-api]])
6. Felder werden ins RecordForm übernommen (Cover, Erscheinungsjahr, Tracks, Artist, Label, Genre) — das Format wird nicht vorausgefüllt und bleibt vom Benutzer manuell zu wählen (siehe [[discogs-api]])
7. Discogs-Modal schließt sich, RecordForm bleibt geöffnet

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

## Nachladen bei Records und Suche (Infinite Scroll)

Geklärt am 2026-08-30.

Die Card-Ansichten von Records und Suche laden nicht mehr seitenweise über
eine Paginierung, sondern per Infinite Scroll nach: Ein unsichtbares Element
am Ende der Liste löst per Scroll automatisch das Nachladen der nächsten
Seite aus; zusätzlich steht ein sichtbarer „Mehr laden"-Button als Fallback
bereit (z. B. für Tastatur- oder Screenreader-Nutzung). Bereits geladene
Cards bleiben beim Nachladen sichtbar, ein kleiner Lade-Indikator erscheint
am Listenende statt der vollflächigen Ladeanzeige aus „Loading States" oben
(die weiterhin nur für den allerersten Ladevorgang bzw. nach einer
Filteränderung gilt).

Nach Anlegen, Bearbeiten oder Löschen eines Records wird die Liste auf die
erste Seite zurückgesetzt und neu geladen, statt nur lokal zu patchen.

Betrifft ausschließlich die Card-Ansichten (Records, Suche). Die vier
Tabellen-Slices (Artist, Label, Genre, Admin-Benutzerliste, siehe unten)
behalten ihre bestehende, nummerierte Paginierung.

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
des Containers zentriert. **Jedes Feld der Entität bekommt immer eine
eigene Spalte** — kein Feld wird aus der Tabelle weggelassen. Lange
Freitextfelder (z. B. `information` bei Label) werden per CSS gekürzt
(`truncate`) mit dem vollen Text als `title`-Tooltip, nicht aus der Tabelle
entfernt (Geklärt am 2026-08-13).

**Paginierung**: Unterhalb der Tabelle, rechtsbündig, mit nummerierten
Seiten.

---

## Tooltips

Geklärt am 2026-08-15, nach Live-Test-Rückmeldung des Projektinhabers.

Tooltips werden ausschließlich über das native HTML-`title`-Attribut
umgesetzt — keine eigene Tooltip-Komponente/Library. Icon-only-Buttons
(Bearbeiten/Löschen in Tabellen und auf der RecordCard, Paginierung,
Theme-Umschalter, Modal-Schließen) übernehmen denselben Text wie ihr
`aria-label`. Text-Buttons (Anlegen, Abbrechen, Speichern, Login/Logout,
Bestätigen/Abbrechen in Modals) bekommen ebenfalls ein `title`, das den
sichtbaren Text spiegelt bzw. beim „Anlegen"-Button in der Toolbar präzisiert
(z. B. „Neuen Artist anlegen" statt nur „Anlegen").

Auch die Badges/Pillen bekommen Tooltips: die Anzahl-Badges in den
Toolbar-Überschriften erklären, dass die Zahl die aktuell gefilterten
Treffer zählt. Bei den Goldmine-Grade-Badges (`.grade`, auf der RecordCard
und im Detail-Modal) steht der ausgeschriebene Zustandsname (z. B. „Very
Good Plus") im Tooltip, da die Abkürzungen (VG+, G+, NM, …) sonst nicht
selbsterklärend sind.

---

## Filter-Leiste Records (Ergänzung)

Geklärt am 2026-08-10, präzisiert am 2026-08-14.

Die volle Filter-Leiste bei Records (Name, Artist, Label, Jahr, Land, Format
— siehe [[angular-projektstruktur]]) sitzt abweichend vom Tabellen-Muster
**nicht** inline in der Toolbar, sondern in einer eigenen Zeile unterhalb
der Toolbar — die Felder wären in der Toolbar-Zeile zu eng. Die Toolbar
selbst bleibt schlank (Titel + Anzahl-Badge links, „Platte hinzufügen"
rechts), ergänzt um die eigene Filterzeile darunter.

**Format-Filter** (präzisiert am 2026-08-14): kein separater
Toolbar-Umschalter und keine Gruppierung nach Vinyl/CD — diese Gruppierung
existiert im Datenmodell nicht. Stattdessen ein natives Dropdown-Filterfeld
in der Filter-Zeile, gleiches Muster wie die übrigen Fremdschlüssel-Filter
(Artist/Label/Land): „Alle Formate" als Default, alle zehn
`RecordFormat`-Werte einzeln wählbar (siehe [[api-endpunkte]]).

---

## Länderauswahl im Label-Formular und -Filter

Geklärt am 2026-08-13.

Die Länderauswahl (238 Einträge aus `GET /countries`, siehe [[country]]) im
Label-Formular und im Label-Filter wird als natives HTML-`<select>`
umgesetzt, nicht als eigene Searchable-Combobox-Komponente. Nutzt die
bereits vorhandene `.select`-Klasse aus dem Design System (Chevron-Icon,
Fehlerzustand, identisches Styling zu `.input`) — kein neuer Code nötig. Im
Filter wählt der User zusätzlich die Option „Alle Länder", um den
Land-Filter zurückzusetzen; im Formular ist eine Auswahl Pflicht (keine
Vorauswahl-Option).

---

## Verwandte Seiten

- [[navigation-konzept]]
- [[angular-projektstruktur]]
- [[keycloak]]
- [[discogs-api]]
- [[zustandsbewertung]]
- [[fehler-und-ausnahmekonzept]]
