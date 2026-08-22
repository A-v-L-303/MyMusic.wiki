# User Stories: Admin-Bereich

**Zusammenfassung**: Strukturierte Szenarien mit beobachtbaren Akzeptanzkriterien für den Inhalt des Admin-Bereichs — Userliste anzeigen, Zugriffsschutz auf Admin-Endpunkte, Benutzer inklusive App-Daten löschen. Voraussetzung (AdminGuard, Admin-Button, Platzhalter-Route `/admin`) ist bereits umgesetzt, siehe [[navigation-konzept]] und `01 Repos/MyMusic/TASK.md` Abschnitt 7b.
**Quellen**: [[navigation-konzept]], [[sicherheitskonzept]], [[tabellenschema]], [[fehler-und-ausnahmekonzept]], [[ui-ux-konzept]], [[glossar]], `01 Repos/MyMusic/TASK.md` Abschnitt 7, Klärung mit dem Projektinhaber am 2026-08-16, Klärung mit dem Projektinhaber am 2026-08-20
**Zuletzt aktualisiert**: 2026-08-20

---

## Scope-Abgrenzung

`01 Repos/MyMusic/TASK.md` Abschnitt 7 führt den Admin-Bereich (Benutzerliste/-löschung über die Keycloak Admin REST API) als offenen Punkt. Diese Seite deckt ausschließlich den fachlichen Inhalt von `/admin` ab:

- Userliste anzeigen (Backend-Endpunkt, der die Keycloak Admin REST API wrappt)
- Zugriffsschutz auf diese Endpunkte (nur Rolle Admin)
- Benutzer inklusive aller App-Daten löschen

**Nicht Teil dieser Seite** (bereits umgesetzt oder eigene, spätere Punkte in `01 Repos/MyMusic/TASK.md` Abschnitt 7):

- `AdminGuard`, Admin-Button, Platzhalter-Route `/admin` — umgesetzt in Block 7b.
- Swagger-UI-Freischaltung für die Admin-Rolle in Production.
- Rate Limiting, CORS-Production-Whitelist, Content Security Policy.

---

## Geklärt mit dem Projektinhaber (2026-08-16)

- **Backend-Authentisierung gegenüber der Keycloak Admin REST API**: eigener, dedizierter Service-Account-Client in Keycloak (Client-Credentials-Grant, minimale `realm-management`-Rollen `view-users`/`manage-users`) — nicht die bestehenden Bootstrap-Admin-Credentials des Realm-Imports.
- **Selbstlöschung**: ausgeschlossen. Der angemeldete Admin kann seinen eigenen Account nicht über den Admin-Bereich löschen.
- **Löschreihenfolge**: zuerst die App-Daten (eigene Datenbank), danach der Keycloak-Account.
- **Listeninhalt**: Benutzername, E-Mail und Rolle (User/Admin) — keine zusätzlichen Metadaten (z. B. Anzahl Records).

---

## Geklärt mit dem Projektinhaber (2026-08-20)

- **Ein gemeinsames Suchfeld**: statt getrennter Felder für Name/E-Mail und
  Benutzer-ID gibt es genau ein Suchfeld für alle drei Kriterien.
- **Auswahl eines Autocomplete-Vorschlags filtert auf genau einen Benutzer**:
  die Tabelle zeigt danach nicht mehr alle Teiltreffer, sondern ausschließlich
  den ausgewählten Benutzer.

---

## US-AD1 — Userliste anzeigen

Als Admin möchte ich alle registrierten Benutzer sehen, um einen Überblick über die Benutzer der Anwendung zu haben.

**Akzeptanzkriterien:**

- Der Aufruf von `/admin` zeigt eine Liste aller in Keycloak registrierten Benutzer mit Benutzername, E-Mail und Rolle (User/Admin).
- Die Daten stammen aus der Keycloak Admin REST API, ausschließlich über einen eigenen Backend-Endpunkt abgerufen — kein Direktaufruf der Keycloak Admin REST API aus dem Frontend (siehe [[navigation-konzept]], Abschnitt „Admin-Button").
- Der eigene Account des angemeldeten Admins erscheint in der Liste, aber ohne Lösch-Möglichkeit (siehe US-AD3).

## US-AD2 — Zugriffsschutz auf Admin-Endpunkte

Als Betreiber möchte ich, dass nur Benutzer mit der Rolle Admin auf die Admin-Endpunkte zugreifen können, damit normale Benutzer keine fremden Benutzerdaten sehen oder löschen können.

**Akzeptanzkriterien:**

- Ein authentifizierter Benutzer ohne Rolle Admin erhält bei direktem Aufruf eines Admin-Endpunkts HTTP 403 — unabhängig davon, ob der Aufruf über die Angular-Oberfläche oder direkt erfolgt (siehe [[fehler-und-ausnahmekonzept]], Abschnitt „Berechtigungsfehler").
- Ein nicht authentifizierter Aufruf erhält HTTP 401.
- Der bereits bestehende `AdminGuard` (siehe [[glossar]], Block 7b) verhindert den Zugriff auf die `/admin`-Route im Frontend für Nicht-Admins ohnehin, unabhängig von dieser serverseitigen Prüfung.

## US-AD3 — Benutzer löschen

Als Admin möchte ich einen Benutzer inklusive aller seiner Daten löschen können, damit ich die Anwendung verwalten kann (z. B. inaktive oder missbräuchliche Accounts entfernen).

**Akzeptanzkriterien:**

- Ein Klick auf „Löschen" bei einem Benutzer öffnet ein Bestätigungs-Modal (siehe [[ui-ux-konzept]], Abschnitt „Delete-Bestätigung") — kein Inline-Confirm, kein Toast.
- Nach Bestätigung werden zuerst alle App-Daten des Benutzers gelöscht (alle Tabellen mit `user_id`: Record inkl. Tracks und Cover, Artist, Label, Genre — siehe [[tabellenschema]]), danach der Keycloak-Account.
- Schlägt die Keycloak-Löschung nach erfolgreicher Löschung der App-Daten fehl, erhält der Admin eine Fehlermeldung (Modal, siehe [[fehler-und-ausnahmekonzept]], Abschnitt „Serverfehler"); der betroffene Keycloak-Account bleibt in diesem Fall ohne App-Daten bestehen.
- Der Löschen-Button ist beim eigenen Account des angemeldeten Admins deaktiviert bzw. nicht vorhanden (siehe „Geklärt mit dem Projektinhaber" oben).
- Nach erfolgreichem Löschen verschwindet der Benutzer aus der Liste, ohne die Seite neu zu laden.

## US-AD4 — Kein Zugriff auf fremde Inhalte über den Admin-Bereich

Als Admin möchte ich zwar Benutzer verwalten, aber nicht automatisch Einblick in ihre Sammlungsdaten erhalten, damit die Privatsphäre der Benutzer gewahrt bleibt.

**Akzeptanzkriterien:**

- Der Admin-Bereich zeigt ausschließlich Benutzerkonto-Daten (Benutzername, E-Mail, Rolle) — keine Records, Artists, Labels oder Genres eines Benutzers (siehe [[navigation-konzept]], Abschnitt „Admin-Button": „Kein Lese-Zugriff auf Inhalte anderer User").
- Die bestehenden CRUD-Endpunkte bleiben unverändert mandantengetrennt (siehe [[sicherheitskonzept]]) — der Admin erhält über diese Endpunkte weiterhin nur eigene Daten, keine Sonderrechte auf fremde Records/Artists/Labels/Genres.

## US-AD5 — Benutzer suchen

Als Admin möchte ich in der Userliste nach Benutzername, E-Mail oder
Benutzer-ID suchen können, um bei vielen registrierten Benutzern schnell
einen bestimmten Benutzer zu finden.

**Akzeptanzkriterien:**

- Es gibt genau ein Suchfeld über der Userliste — kein getrenntes Feld für
  Name/E-Mail und Benutzer-ID (siehe „Geklärt mit dem Projektinhaber" oben).
- Wird eine vollständige, gültige Benutzer-ID (GUID) eingegeben, zeigt die
  Tabelle exakt diesen einen Benutzer, sofern er existiert — sonst keinen.
- Bei Eingabe von Text, der keine vollständige Benutzer-ID ist, erscheinen
  Autocomplete-Vorschläge für Benutzer, deren Benutzername oder E-Mail den
  eingegebenen Text als Teilstring enthält (Groß-/Kleinschreibung wird nicht
  unterschieden).
- Ohne Auswahl eines Vorschlags zeigt die Tabelle bereits alle Benutzer, auf
  die der eingegebene Text als Teiltreffer auf Benutzername oder E-Mail
  zutrifft.
- Wird ein Vorschlag aus dem Autocomplete ausgewählt, zeigt die Tabelle
  danach ausschließlich genau diesen einen Benutzer.
- Ein leeres Suchfeld zeigt wieder die vollständige, paginierte Userliste.

---

## Verwandte Seiten

- [[navigation-konzept]]
- [[sicherheitskonzept]]
- [[tabellenschema]]
- [[fehler-und-ausnahmekonzept]]
- [[ui-ux-konzept]]
- [[keycloak]]
- [[glossar]]
