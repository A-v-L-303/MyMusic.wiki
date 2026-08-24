# User Stories: Dashboard

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für die Dashboard-Statistikseite — vier Kennzahlen-Kacheln (Records/Artists/Labels/Genres gesamt), Verteilung nach Format, Top 10 Artists, Top 10 Labels und Verteilung nach Erscheinungsjahr.
**Quellen**: [[ziele]], [[api-endpunkte]], [[angular-projektstruktur]], [[ui-ux-konzept]], [[tabellenschema]], [[sicherheitskonzept]], [[glossar]], [[artist]], [[label]], `01 Repos/MyMusic/TASK.md` Abschnitt 9, Klärung mit dem Projektinhaber am 2026-08-24 (anhand eines bereitgestellten Mockups), Korrektur nach Live-Verifikation am 2026-08-24
**Zuletzt aktualisiert**: 2026-08-24

---

## Scope-Abgrenzung

`01 Repos/MyMusic/TASK.md` Abschnitt 9 führt das Dashboard als offenen Punkt. Diese Seite deckt den vollständigen fachlichen Inhalt der Dashboard-Seite ab:

- Vier Kennzahlen-Kacheln: Records gesamt, Artists, Labels, Genres
- Records nach Format
- Top 10 Artists nach Anzahl Records
- Top 10 Labels nach Anzahl Records
- Verteilung nach Erscheinungsjahr
- Verhalten bei einer noch leeren Sammlung

**Nicht Teil dieser Seite**: Volltext-Suche (eigener, späterer Abschnitt in `01 Repos/MyMusic/TASK.md`), die konkrete Diagramm-Technik (Chart-Bibliothek vs. eigene Umsetzung — technische Frage für die Umsetzung, keine fachliche Anforderung), Zustandsbewertung nach Goldmine-Standard (eigenes, bereits umgesetztes Feature, siehe [[zustandsbewertung]]).

---

## Geklärt mit dem Projektinhaber (2026-08-24)

- **Layout**: Vier gleich gestaltete Kennzahlen-Kacheln oben (nur Zahl + Label), darunter eine Reihe mit den drei Listen-Kacheln (Format, Top Artists, Top Labels), darunter die Jahresverteilung als eigene, volle Zeile (korrigiert nach Live-Test, siehe unten — ein 2×2-Grid mit halber Kartenbreite wäre bei einer großen Zeitspanne mit vielen Balken nicht mehr lesbar gewesen).
- **Records nach Format**: horizontale Balkenliste, absteigend nach Anzahl sortiert, gleicher visueller Stil wie Top Artists/Labels (Name, Balken, Zahl) — kein Kreisdiagramm. Name sowie Balken/Zahl stehen je Eintrag in zwei Zeilen (korrigiert nach Live-Test, siehe unten).
- **Top Artists/Top Labels**: Rangnummer (1–10), Name, Balken, Anzahl Records.
- **Jahresverteilung**: Balkendiagramm mit einem Balken für **jedes** Jahr zwischen dem ersten und dem letzten Erscheinungsjahr, in dem der Benutzer mindestens einen Record besitzt — auch für Jahre ohne Records innerhalb dieser Spanne (Balken mit Anzahl 0, korrigiert nach Live-Test, siehe unten). Ausdrücklich keine Gruppierung nach Jahrzehnt. Bei einer großen Zeitspanne werden Jahres- und Anzahl-Beschriftung automatisch ausgedünnt, der Balken selbst bleibt für jedes Jahr in der Spanne vorhanden.
- **Kein künstliches Auffüllen ohne Datenbasis**: Formate sowie Artists/Labels ohne einen einzigen Record des Benutzers erzeugen keinen Eintrag/Balken — kein „0"-Platzhalter, kein Padding auf eine feste Anzahl Einträge. Für die Jahresverteilung gilt das nur noch außerhalb der Spanne aus erstem und letztem Jahr mit Records (siehe Korrektur unten).

### Korrektur nach Live-Verifikation (2026-08-24)

Bei der Live-Prüfung gegen echte Sammlungsdaten zeigten sich drei Probleme
mit den oben ursprünglich festgelegten Punkten:

- Eine Jahresverteilung, die nur Balken für tatsächlich vorhandene Jahre
  nebeneinander zeigt (wie ursprünglich in dieser Klärung festgelegt),
  verschleiert zeitliche Lücken: Records aus z. B. 1990 und 2004 wirkten
  direkt benachbart, obwohl 14 Jahre dazwischen liegen. Korrigiert auf eine
  lückenlose Balkenreihe vom ersten bis zum letzten vorhandenen Jahr, Jahre
  ohne Records innerhalb dieser Spanne als Balken mit Anzahl 0.
- Diese lückenlose Darstellung kann bei einer Sammlung mit weit
  auseinanderliegenden Erscheinungsjahren (z. B. 1950 bis heute) sehr viele
  Balken erzeugen — im ursprünglich geplanten 2×2-Grid (halbe Kartenbreite)
  wäre das nicht mehr lesbar gewesen. Die Jahresverteilung steht deshalb
  jetzt als eigene, volle Zeile unter einer Reihe mit den drei übrigen
  Detail-Kacheln; Jahres- und Anzahl-Beschriftung werden bei vielen Balken
  automatisch ausgedünnt (immer inklusive erstem und letztem Jahr).
- Lange Artist-/Label-Namen (siehe [[artist]]/[[label]] für die zulässigen
  Längen) wurden bei fester, schmaler Namensbreite in einer einzeiligen
  Darstellung abgeschnitten und dadurch unlesbar. Name sowie Balken/Zahl
  stehen deshalb jetzt in zwei Zeilen je Eintrag (Format, Top Artists, Top
  Labels).

---

## US-DA1 — Kennzahlen-Überblick

Als Sammler möchte ich beim Öffnen des Dashboards sofort die Gesamtgröße meiner Sammlung sehen, um einen schnellen Überblick zu bekommen.

**Akzeptanzkriterien:**

- Vier Kacheln zeigen die Gesamtanzahl der eigenen Records, Artists, Labels und Genres (siehe „Geklärt mit dem Projektinhaber" oben).
- Die Zahlen umfassen ausschließlich Daten des angemeldeten Benutzers (Mandantentrennung, siehe [[sicherheitskonzept]]).
- Besitzt der Benutzer noch keine Records, zeigen alle vier Kacheln den Wert 0 — eine Zahl ist immer ein gültiger, direkt darstellbarer Wert (im Unterschied zu den Listen-/Diagramm-Kacheln aus US-DA2–DA5, siehe US-DA6).

## US-DA2 — Records nach Format

Als Sammler möchte ich sehen, wie sich meine Sammlung auf die verschiedenen Formate verteilt, um die Zusammensetzung meiner Sammlung einzuschätzen.

**Akzeptanzkriterien:**

- Die Kachel zeigt für jedes Format, in dem der Benutzer mindestens einen Record besitzt, eine Zeile mit Formatname, Balken und Anzahl (siehe [[tabellenschema]] für die 10 möglichen Werte des `record_format`-ENUM).
- Formate ohne einen einzigen Record des Benutzers erscheinen nicht in der Liste (siehe „Geklärt mit dem Projektinhaber" oben — `format` ist bei `record` ein Pflichtfeld, die Aggregation ist ein einfaches Gruppieren nach `format` ohne gesondertes Auffüllen fehlender Werte).
- Die Liste ist absteigend nach Anzahl sortiert.

## US-DA3 — Top 10 Artists

Als Sammler möchte ich sehen, welche Artists in meiner Sammlung am häufigsten vertreten sind, um meine Sammelschwerpunkte zu erkennen.

**Akzeptanzkriterien:**

- Die Kachel zeigt die bis zu 10 Artists mit den meisten Records des Benutzers, absteigend sortiert, mit Rangnummer, Name, Balken und Anzahl.
- Besitzt der Benutzer weniger als 10 verschiedene Artists, zeigt die Liste nur die tatsächlich vorhandenen Artists — kein Auffüllen auf 10 Einträge.
- Records ohne Artist (Compilations/Sampler, siehe [[record]]) fließen nicht in die Artist-Zählung ein.

## US-DA4 — Top 10 Labels

Als Sammler möchte ich sehen, welche Labels in meiner Sammlung am häufigsten vertreten sind, um meine Sammelschwerpunkte zu erkennen.

**Akzeptanzkriterien:**

- Die Kachel zeigt die bis zu 10 Labels mit den meisten Records des Benutzers, absteigend sortiert, mit Rangnummer, Name, Balken und Anzahl.
- Besitzt der Benutzer weniger als 10 verschiedene Labels, zeigt die Liste nur die tatsächlich vorhandenen Labels — kein Auffüllen auf 10 Einträge.

## US-DA5 — Verteilung nach Erscheinungsjahr

Als Sammler möchte ich sehen, aus welchen Jahren meine Sammlung stammt, um ihre zeitliche Verteilung einzuschätzen.

**Akzeptanzkriterien:**

- Die Kachel zeigt ein Balkendiagramm mit einem Balken für jedes Jahr
  zwischen dem ersten und dem letzten Erscheinungsjahr, in dem der
  Benutzer mindestens einen Record besitzt — inklusive der Jahre ohne
  Records innerhalb dieser Spanne (Balken mit Anzahl 0), damit zeitliche
  Lücken sichtbar bleiben (korrigiert nach Live-Verifikation am
  2026-08-24, siehe „Geklärt mit dem Projektinhaber" oben; keine
  Gruppierung nach Jahrzehnt).
- Erscheinungsjahre außerhalb dieser Spanne (vor dem ersten bzw. nach dem
  letzten Jahr mit Records) erzeugen keinen Balken.
- Bei einer großen Zeitspanne wird die sichtbare Jahres- und
  Anzahl-Beschriftung automatisch ausgedünnt; der Balken selbst bleibt für
  jedes Jahr innerhalb der Spanne vorhanden, die genaue Anzahl bleibt über
  einen Tooltip abrufbar.

## US-DA6 — Leere Sammlung

Als Sammler möchte ich beim Dashboard auch ohne einen einzigen erfassten Record eine sinnvolle Ansicht sehen, um zu verstehen, dass die Sammlung noch leer ist statt einen Fehler zu vermuten.

**Akzeptanzkriterien:**

- Die vier Kennzahlen-Kacheln (US-DA1) zeigen weiterhin ihre Zahlen (0 für Records/Artists/Labels/Genres, sofern auch keine Artists/Labels/Genres ohne Records angelegt wurden).
- Jede der vier Detail-Kacheln (Format, Top Artists, Top Labels, Jahresverteilung) zeigt unabhängig von den anderen ihre eigene Textmeldung anstelle von Liste/Diagramm, wenn sie keine Daten hat (siehe [[ui-ux-konzept]], Abschnitt „Empty States": „Wenn keine Datensätze vorhanden sind … wird anstelle der Cards eine Textmeldung angezeigt") — kein einzelner, das gesamte Dashboard ersetzender Empty State.

---

## Verwandte Seiten

- [[ziele]]
- [[api-endpunkte]]
- [[angular-projektstruktur]]
- [[ui-ux-konzept]]
- [[tabellenschema]]
- [[record]]
- [[artist]]
- [[label]]
- [[sicherheitskonzept]]
- [[glossar]]
