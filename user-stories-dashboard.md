# User Stories: Dashboard

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für die Dashboard-Statistikseite — vier Kennzahlen-Kacheln (Records/Artists/Labels/Genres gesamt), Verteilung nach Format, Top 10 Artists, Top 10 Labels und Verteilung nach Erscheinungsjahr.
**Quellen**: [[ziele]], [[api-endpunkte]], [[angular-projektstruktur]], [[ui-ux-konzept]], [[tabellenschema]], [[sicherheitskonzept]], [[glossar]], `01 Repos/MyMusic/TASK.md` Abschnitt 9, Klärung mit dem Projektinhaber am 2026-08-24 (anhand eines bereitgestellten Mockups)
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

- **Layout**: Vier gleich gestaltete Kennzahlen-Kacheln oben (nur Zahl + Label), darunter ein 2×2-Grid mit den vier Detail-Kacheln (Format, Top Artists, Top Labels, Jahresverteilung).
- **Records nach Format**: horizontale Balkenliste, absteigend nach Anzahl sortiert, gleicher visueller Stil wie Top Artists/Labels (Name, Balken, Zahl) — kein Kreisdiagramm.
- **Top Artists/Top Labels**: Rangnummer (1–10), Name, Balken, Anzahl Records.
- **Jahresverteilung**: Balkendiagramm, ein Balken pro einzelnem Erscheinungsjahr — ausdrücklich keine Gruppierung nach Jahrzehnt.
- **Kein künstliches Auffüllen ohne Datenbasis**: Formate, Erscheinungsjahre sowie Artists/Labels ohne einen einzigen Record des Benutzers erzeugen keinen Eintrag/Balken — kein „0"-Platzhalter, kein Padding auf eine feste Anzahl Einträge.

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

- Die Kachel zeigt ein Balkendiagramm mit einem Balken je Erscheinungsjahr, in dem der Benutzer mindestens einen Record besitzt (siehe „Geklärt mit dem Projektinhaber" oben — keine Gruppierung nach Jahrzehnt).
- Erscheinungsjahre ohne einen einzigen Record des Benutzers erzeugen keinen Balken.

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
- [[sicherheitskonzept]]
- [[glossar]]
