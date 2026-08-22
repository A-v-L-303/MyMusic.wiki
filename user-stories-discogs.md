# User Stories: Discogs-Integration

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für die Discogs-Integration — Metadaten-Suche beim Anlegen eines Records, Übernahme eines Treffers ins RecordForm, Rückfrage bei neuen Referenzen, Verhalten bei Discogs-Fehlern. Die Umsetzung war in Block 8a (Backend-Proxy) und Block 8b (Frontend-Integration) aufgeteilt (siehe `01 Repos/MyMusic/TASK.md` Abschnitt 8, beide Blöcke abgeschlossen und live verifiziert) — diese Seite deckt den fachlichen Ablauf unabhängig von dieser technischen Aufteilung ab.
**Quellen**: [[discogs-api]], [[api-endpunkte]], [[fehler-und-ausnahmekonzept]], [[ui-ux-konzept]], [[record]], [[record-track]], [[tabellenschema]], `01 Repos/MyMusic/TASK.md` Abschnitt 8, Klärung mit dem Projektinhaber am 2026-08-21, 2026-08-22
**Zuletzt aktualisiert**: 2026-08-22

---

## Scope-Abgrenzung

Diese Seite deckt den vollständigen fachlichen Ablauf ab, wie er dem Benutzer begegnet:

- Suche nach Discogs-Metadaten beim Anlegen oder Bearbeiten eines Records
- Automatische Übernahme eines gewählten Treffers ins RecordForm und, nach dem Speichern, als Tracks
- Rückfrage bei noch nicht vorhandenen Artist-/Label-/Genre-Referenzen
- Verhalten bei nicht erreichbarem oder fehlerhaftem Discogs

**Nicht Teil dieser Seite**: Zustandsbewertung nach Goldmine-Standard (eigenes, bereits umgesetztes Feature, siehe [[zustandsbewertung]]), Volltext-Suche und Dashboard (eigene, spätere Abschnitte in TASK.md).

---

## Geklärt mit dem Projektinhaber (2026-08-21)

- **Mindestlänge Suchbegriff**: Der Suchbegriff `q` muss mindestens 2 Zeichen haben; kürzere Eingaben werden serverseitig abgelehnt.
- **Keine eigene Paginierung der Suche**: `GET /api/discogs/search` liefert Discogs' erste Ergebnisseite unpaginiert als flache Liste zurück — kein Nachladen weiterer Seiten. Begründung: Der Verwendungskontext ist ein Auswahl-Modal (Block 8b) zum Auswählen eines Treffers, kein Browsing durch viele Ergebnisse.
- **Backend/Frontend-Aufteilung**: Umsetzung in zwei Blöcken, 8a (Backend-Proxy) und 8b (Frontend-Integration), analog zu Record und Admin.
- **Teststrategie**: Kein automatisierter Integrationstest gegen die echte Discogs-API (externe, ratenlimitierte Drittanbieter-API ohne Sandbox) — stattdessen Unit-Tests mit gemocktem Client plus manuelle Live-Verifikation gegen die echte API.
- **Authentifizierung gegenüber Discogs**: Personal Access Token, ein einzelnes geteiltes Server-Secret (keine Einzelbenutzer-Integration, siehe [[discogs-api]]).

## Geklärt mit dem Projektinhaber (2026-08-22, Block 8b)

- **Kein Auswahl-Assistent für Tracks**: Nach Auswahl eines Suchtreffers werden Record und alle Tracks vollautomatisch übernommen, ohne dass der Benutzer einzelne Tracks auswählt oder bestätigt.
- **Genre ist kein RecordForm-Feld**: `Record` hat kein eigenes Genre-Feld (nur `record_track`, siehe [[record-track]]) — Discogs' Release-Genre/Style wird deshalb nicht ins RecordForm übernommen, sondern als Track-Genre verwendet (siehe US-DI2 unten).
- **Track-Artist folgt Discogs**: Siehe [[discogs-api]], Abschnitt „Track-Artist bei Various-Artists-Releases".
- **Cover wird automatisch übernommen**: Siehe [[discogs-api]], Abschnitt „Cover-Übernahme".

---

## US-DI1 — Discogs nach Metadaten durchsuchen

Als Sammler möchte ich beim Anlegen eines Records nach Metadaten auf Discogs suchen können, um die Erfassung zu beschleunigen.

**Akzeptanzkriterien:**

- `GET /api/discogs/search?q=...` liefert zu einem Suchbegriff eine Trefferliste mit Kurzdaten (Titel, Erscheinungsjahr, Label als Text, kleines Vorschaubild) — siehe [[discogs-api]], Abschnitt „Zweistufiger Abruf".
- Der Suchbegriff muss mindestens 2 Zeichen haben; kürzere oder leere Eingaben liefern einen Validierungsfehler (HTTP 400).
- Liefert Discogs keine Treffer, zeigt die Ergebnisliste eine Leermeldung (siehe [[ui-ux-konzept]], Abschnitt „Empty States") statt eines Fehlers.
- Die Trefferliste zeigt ausschließlich Discogs' erste Ergebnisseite; es gibt kein Nachladen weiterer Seiten (siehe „Geklärt mit dem Projektinhaber" oben).

## US-DI2 — Treffer im Detail abrufen und übernehmen

Als Sammler möchte ich nach Auswahl eines Suchtreffers die vollständigen Metadaten ins RecordForm übernehmen, ohne alles manuell abzutippen.

**Akzeptanzkriterien:**

- Auswahl eines Treffers ruft `GET /api/discogs/releases/{id}` auf und liefert die vollständigen Daten: Cover, Tracklist inkl. Pro-Track-Artist, Artist(s), Label(s), Genre/Style, Format-Rohdaten (siehe [[discogs-api]]).
- Ins RecordForm übernommen werden: Albumname, Erscheinungsjahr, Artist, Label, Cover — die Werte bleiben nach der Übernahme manuell editierbar (siehe [[discogs-api]], Abschnitt „Zweck").
- Das Format wird **nicht** vorausgefüllt (siehe [[discogs-api]], Abschnitt „Format-Mapping") — der Benutzer wählt es manuell.
- Tracks werden nicht direkt im RecordForm übernommen, sondern erst nach dem ersten Speichern des Records automatisch angelegt, da das RecordForm selbst keine Tracks-Eingabe hat (siehe [[user-stories-record]] Block 6j). Jeder Track bekommt Trackname, Seite/Tracknummer, Track-Artist (siehe [[discogs-api]], Abschnitt „Track-Artist bei Various-Artists-Releases") und das eine aufgelöste Release-Genre als Track-Genre (siehe [[discogs-api]], Abschnitt „Zweck").

## US-DI3 — Rückfrage bei neuen Referenzen

Als Sammler möchte ich gefragt werden, bevor aus einem Discogs-Treffer ein neuer Artist, ein neues Label oder ein neues Genre angelegt wird, damit ich keine ungewollten Dubletten in meinen Stammdaten bekomme.

**Akzeptanzkriterien:**

- Referenziert ein übernommener Treffer einen Artist, ein Label oder ein Genre, das beim angemeldeten Benutzer noch nicht existiert, erscheint vor der Übernahme eine Bestätigungsabfrage je distinktem, betroffenem Namen (siehe [[discogs-api]], Abschnitt „Neuanlage von Artist/Label/Genre") — bei einer Compilation mit mehreren unterschiedlichen Track-Artists potenziell mehrfach hintereinander für Artist.
- Lehnt der Benutzer eine Neuanlage ab, bleibt das entsprechende Feld im RecordForm leer bzw. unverändert; bei einem abgelehnten Track-Artist wird nur der betroffene Track nicht importiert, alle anderen bereits übernommenen Felder und Tracks bleiben unangetastet.
- Existiert die Referenz bereits beim Benutzer, erfolgt keine Rückfrage — der bestehende Datensatz wird direkt referenziert.

## US-DI4 — Discogs nicht erreichbar

Als Sammler möchte ich bei einem Discogs-Ausfall trotzdem manuell einen Record anlegen können, ohne blockiert zu werden.

**Akzeptanzkriterien:**

- Ist Discogs nicht erreichbar oder liefert einen Fehler (inkl. Rate-Limit, ungültige oder unbekannte Release-ID), liefern beide Endpunkte einheitlich HTTP 502 — nicht 404, nicht 500, damit der Fehler eindeutig als Discogs-Fehler und nicht als MyMusic-eigener Fehler erkennbar ist.
- Das Frontend zeigt dafür ein Modal mit einer Discogs-spezifischen Fehlermeldung und dem Hinweis auf manuelle Eingabe (siehe [[fehler-und-ausnahmekonzept]], Abschnitt „Externe API-Fehler (Discogs)"), Bestätigung per OK-Klick.
- Nach Wegklicken der Fehlermeldung bleibt das RecordForm nutzbar; der Benutzer kann alle Felder weiterhin manuell ausfüllen und speichern.

---

## Verwandte Seiten

- [[discogs-api]]
- [[api-endpunkte]]
- [[fehler-und-ausnahmekonzept]]
- [[ui-ux-konzept]]
- [[record]]
- [[record-track]]
- [[tabellenschema]]
